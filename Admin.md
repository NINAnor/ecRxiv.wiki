## ecRxiv deployment workflow

When updating the app, you should test the dockerized app on a test server before making a PR to main.
Do the update on any branch, then replace `dev`, which will initiate a GitHub actions (`-.github/workflows/docker-build.yml`) 
to build the docker image.
When running the github actions for docker-build-yml this puts the docker image in [github](https://github.com/NINAnor/ecRxiv/pkgs/container/ecrxiv)(NINAnor, packages, ecRxiv).
Don't work all the time in `dev` because every push will initiate a build (takes about 12 minutes to build).
The GitHub actions `docker-build.yml` puts the docker image on [github](https://github.com/NINAnor/ecRxiv/pkgs/container/ecrxiv). 
Then Miljødata needs to get notified and involved and deploy the app on the test server. 
If the app looks good, you can merge `dev` to `main`, then another PR from `main` to `production`. This will initiate the same GitHub actions. 
Then Miljødata needs to get notified and involved again to deploy the docker image in the external server.

The server t2litdocker02.nina.no is a test server for developing Docker-based apps:

- Provides rootless Docker for regular users (after a one‑time setup).
- Can build Docker images locally.
- Lets you connect with the VS Code “Remote Explorer” extension to develop directly on the server.




### Git branching strategy

- Branches in use: template (default), submission, dev, main, and production.
- main and production branches are protected.
- main should contain the latest merged, tested code.
- production reflects what is currently deployed.
- production can intentionally lag behind main (e.g. workflow / infrastructure changes that don't need immediate deployment)

### Push ecRxiv to production

- The dev branch contains future changes; merge it into main before promoting to production.
- Domain / DNS / config for ecrxiv.com is already set correctly.
- For Miljødata: The service with metadata needs to be added into the Miljodata Infrastructure repo


### Rootless docker
Rootless Docker is an alternative way to test the app yourself, without initiating the github actions build workflow.
This workflow require no help from Miljødata, so it's an easy way for you to test the app yourself.

Start by ssh into the test server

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
# If you are in the same directory as the Dockerfile, use "." as the build context.
# Otherwise replace "." with the path to the directory containing the Dockerfile.
docker build -t ecRxiv:latest -t mittimage:$(git rev-parse --short HEAD) .
# Second tag includes the short commit hash for traceability.
# Helpful flags:
# --no-cache Build from scratch ignoring layer cache.
# --pull Re-pull the base image even if present locally.
# -f <file> Use an alternate Dockerfile name/path.
```

First build can take up to ~10 minutes (all layers). Subsequent builds only rebuild changed layers.

Then we run the docker image:

```
docker run -d -p <xxxx>:3838 --name ecRxiv-test ecRxiv:latest

```

... where xxx is your port (read about ports below).


To view the app in your web broser:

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


#### Ports
- Rootless Docker cannot directly publish privileged ( < 1024 ) host ports;
choose a high, unused port (e.g. 3839, 3840, etc.).
- Each container must map to a unique host port. The default internal Shiny
port is 3838, so you can run multiple containers by mapping different host
ports: e.g. 3840:3838, 3841:3838.



