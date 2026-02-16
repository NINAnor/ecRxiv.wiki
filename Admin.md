## ecRxiv deployment workflow

When updating the app, you should test the dockerized app on a test server before making a PR to main.
There are two ways of testing. 

A. External deployment and testing 

B. Internal deployment and testing

### A. External deployment
A PR to `dev` will initiate a GitHub actions (`-.github/workflows/docker-build.yml`) 
to build the docker image, which you then can get Miljødata to put on the external server (e.g. for external/client review). 
Or, you can test the app on a test server using rootless docker. Rootless docker is recommended always. The external server route is only needed occasionally.

Do the update on any branch, then replace `dev` (e.g. clean and PR into `dev`), which will initiate a GitHub actions (`-.github/workflows/docker-build.yml`) 
to build the docker image.
This then puts the docker image on [github](https://github.com/NINAnor/ecRxiv/pkgs/container/ecrxiv).
Don't work all the time in `dev` because every push will initiate a build (takes about 12 minutes to build).
To deploy the app externally, Miljødata needs to get notified and involved and deploy the app on the test server. 

If the app looks good, you can merge `dev` to `main`, then another PR from `main` to `production`. This will initiate the same GitHub actions. 
Then Miljødata needs to get notified and involved again to deploy the docker image in the external server.

### B. Internal deployment (Rootless docker)
Rootless Docker is an alternative way to test the app yourself, without initiating the github actions build workflow.
This workflow require no help from Miljødata, so it's an easy way for you to test the app yourself.
You follow the same steps as above, just that you don't need to initiate the github actions by pushing to `dev`. When you are ok with the testing, you can merge you updates to main, and make a PR to production. Then notify Miljødata to deploy the image to the external production server.

Start by ssh into the test server. Open power shell and type:

```
ssh t2litdocker02.nina.no
```

Use `ls` to check if you have a clone. If so, then you can pull.
If not, take a new clone: 

```
git clone https://github.com/NINAnor/ecRxiv.git
```

cd into the folder `cd ecRxiv/` and switch to the correct branch `git switch dev`.

Then we build the docker image:

```
docker build -t ecRxiv:latest -t mittimage:$(git rev-parse --short HEAD) .
```

If you are in the same directory as the Dockerfile, use "." as the build context.
Otherwise replace "." with the path to the directory containing the Dockerfile.
Second tag includes the short commit hash for traceability.

Helpful flags:
- --no-cache Build from scratch ignoring layer cache.
- --pull Re-pull the base image even if present locally.
- -f <file> Use an alternate Dockerfile name/path.

First build can take up to ~10 minutes (all layers). Subsequent builds only rebuild changed layers.

Then we run the docker image:

```
docker run -d -p <xxxx>:3838 --name ecRxiv-test ecRxiv:latest
```

... where xxx is your port (read about ports below).


To view the app in your web browser:

`http://t2litdocker02.nina.no:xxxx`


- -d Run container in detached mode.
- -p HOST:CONTAINER Map host port to container port (Shiny defaults to 3838 internally).
- --name Set a human-readable container name (otherwise a random one is generated).

The last token is the image tag you built above.

Optional flags:
- --env-file <file> Load environment variables / secrets from a file.
- --rm Automatically remove container when it stops.

Example output from listing containers:
If you run `docker ps -a` I can see the running continers:

```
CONTAINER ID IMAGE COMMAND CREATED STATUS PORTS NAMES
634e28a8341c ecrxiv-app:latest "/init" 38 seconds ago Up 28 seconds (healthy) 0.0.0.0:3831->3838/tcp, [::]:3831->3838/tcp ecRxiv
a5a63b73f1ff ecrxiv-app:latest "/init" 2 days ago Up 2 days (healthy) 
```

We have gotten this error before:

```
ERROR: failed to build: failed to solve: ResourceExhausted: failed to copy files: userspace copy failed: write /srv/shiny-server/indicators/NO_BUMB_001_002/R/NO_BUMB_001_002_version_000_003.html: no space left on device
```

meaning the server ran out of harddrive space. Ask Miljødata for more space and re-run.


#### Ports
- Rootless Docker cannot directly publish privileged ( < 1024 ) host ports;
choose a high, unused port (e.g. 3839, 3840, etc.).
- Each container must map to a unique host port. The default internal Shiny
port is 3838, so you can run multiple containers by mapping different host
ports: e.g. 3840:3838, 3841:3838.





### Git branching strategy

- Branches in use: template (default), submission, dev, main, and production.
- main and production branches are protected.
- main should contain the latest merged, tested code.
- production reflects what is currently deployed.
- production can intentionally lag behind main (e.g. workflow / infrastructure changes that don't need immediate deployment)

### Push ecRxiv to production

- The dev branch contains future changes; merge it into main before promoting to production.
- Domain / DNS / config for ecrxiv.com is already set correctly.
- For Miljødata: The service with metadata needs to be added into the Miljodata Infrastructure repo





