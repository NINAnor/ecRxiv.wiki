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
docker build -t ecrxiv:latest -t mittimage:$(git rev-parse --short HEAD) .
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
docker run -d -p <xxxx>:3838 --name ecrxiv-test ecrxiv:latest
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

Here is a simple overview of the different branches and how they are names and how they interact:

```mermaid
gitGraph
    branch template order: 4
    commit id: "Template files"

    checkout template 
    branch submission order: 5
    commit id: " "
    
    checkout main
    commit id: "Existing code"
    branch production order: 2
    commit id: "Previous release"

    checkout template
    branch author-fork order: 8
    commit id: "Develop workflow"   
    commit id: "Submit PR to 'submission"
    commit id: "Revise after review"
 
    checkout submission
    branch submission_INDICATOR_ID order: 7
    
    checkout submission_INDICATOR_ID
    merge "author-fork" id: "Accept PR"

    branch typeset_INDICATOR_ID order: 6
    commit id: "Typesetting"

    checkout submission_INDICATOR_ID
    merge "typeset_INDICATOR_ID" id: "Approve proof"

    checkout main
    branch upload_INDICATOR_ID order: 3
    commit id: "Add approved files"
    commit id: "Prepare publication"

    checkout main
    merge upload_INDICATOR_ID id: "Publish indicator" type: HIGHLIGHT
    
    checkout production
    merge main id: "Deploy" type: HIGHLIGHT

    checkout template
    commit id: "Update template"
   
```

### Push ecRxiv to production

- The dev branch contains future changes; merge it into main before promoting to production.
- Domain / DNS / config for ecrxiv.com is already set correctly.
- For Miljødata: The service with metadata needs to be added into the Miljodata Infrastructure repo


## PR review checklist

All new PRs must go through a standardised general reproducibility check. It may or may not include a more thorough code review. The PR reviewer opens a new issue for each PR, using the `PR review checklist (for admin)` form. This wiki page gives some extra guidance for how to use this form. 

### Add a title
Titles should for example look like `[New PR]: NO_BIRD_005_006` or `[New PR]: NO_CONN_002`.

### PR number
You can find this number in the PR, right after the title.

### Change PR branch
PRs should be made to the `submission `branch, but in order to keep that branch clean, we edit the PR so that it goes to a new branch. Start by creating a new branch from template (or submission; they should be the same). Name it submission-INDICATORID, where you replace INDICATORID with the actual ID. Then open the PR and click edit. This is the little pencil symbol directly after the PR title. It looks like it there just to change the title, but it also allows you to change the base branch from a dropdown menu. Change the base branch to submission-INDICATORID.

### Indicator ID
You can read about the naming convention on the wiki page. If unsure that the ID is correct, check _Issues_ for discussion about indicator ID. The authors may have used the application form. Make sure you label the OR with the indicator ID(s). Create a new label if needed. This makes it easy to collate the review and publication history for the indicator. 

### Modified files
Check that there are no unreasonably big files or too many files (e.g. html_files, old drafts or cashed files folders). Are any non-relevant files included? This is a common mistake that authors make.

### Metadata
Check each term carefully in the top YAML. If you find a problem, first make the author aware in the PR by starting a review and adding a comment to the specific line of code. For unresolved issues, you can add a comment in the issue to explain why it is unresolved. 

### Data permission
We will not publish workflows that do not show they have the correct data permissions or which don't disclose their data sources to some degree. This is not saying the data needs to be open, but the authors should describe what the data is, and if or how it can be accessed. 

### File structure
Look at the quarto file and check that the document structure (headers etc.) is more or less according to the template.

### Bibliography
Check that in-text citations included in a reference list, alternatively as hyperlinks. 

### HTML
The HTML is included and looks good. To view it, open the html from the PR and view it by pasting this string to the start of the URL: http://htmlpreview.github.io/?. You can also open the html from your IDE after you have cloned the PR (see next step). 

### Render
ecRxiv needs to be able to render the .qmd locally for typesetting purposes. This is required, even if we don't have access to all the data that the full workflow uses. Parts of the workflow that use external data therefore needs to be bypassed, or cached, so that the .qmd can still render. 
Start by cloning the PR with this command: `git fetch origin pull/ID/head:BRANCH_NAME`, where ID is the ID for the PR which you can see in the PR's title following a hash tag. It's usually a three or four digit number. BRANCH_NAME you can make up yourself. A suggestion is to use the indicator ID followed by code-review. Then switch to that branch: `git switch BRANCH_NAME`. Now try to render the .qmd file. 

### Check existing issues
Search within open and closed issues for the indicator ID and verify that they have been addressed, i.e. that the authors have replied with a comment to the issues.

### Code review (optional)
A more comprehensive code review can be done at this stage, depending on the project and the requests from the authors. **With code review we mean a review of the text and code, besides that which pertains to meta data and technical requirement for rendering the HTML.** Instead we are talking about the analysis part of the workflow, including code added as code chunks, as well as the textual part of the documentation. Go to the PR to start a review. You can make general comments, or specific comments referring to specific lines of code. 

You may need to start a similar review of the PR for addressing deficiencies retaining to some of the earier points in the checklist, but you should not check this box unless you have done a code review, defined as we have here.  

When a code review (as defined above) has been done, the reviewers name should be added to the start of the HTML. Do this by adding the following part to the top YAML during typesetting: 

```
codeReviewers:
  - name: Jane Smith
    email: jane.smith@example.no
    affiliations:
      - id: reviewerInst
        name: Example Institute
    reviewType: code review
    github: janesmith
  - name: John Doe
    affiliations:
      - ref: myID
    reviewType: reproducibility check
    github: johndoe
```

If only a general reproducibility check has been performed, instead add this:

```
codeReviewers:
  - name: Code review not performed
```

### After acceptance - typesetting
After the PR is accepted you can merge the PR into the submission-INDICATORID branch. Start a new branch called `typesetting-INDICATORID` where you make the necessary adjustments to the .qmd file. Render the HTML, them make a pull request to the original `submission-INDICATORID`. A link to this PR can then be sent to the author as a proof version o be approved (this may not be needed, depending on the project). After the proof has been approved, you may merge the PR. Then open a new branch from main and call it `upload-INDICATORID`. Here you may upload just the files you need, into a folder called `indicators/INDICATORID`. The easiest way to to this is often to use the _add files by upload_ feature in the GitHub web application. Make sure you label the PR with the indicator ID. When you now merge the PR into main, the indicator is officially published.

#### Stable HTML
Each version of the indicator should have a stable HTML located in the same
folder as the most recent HTML. HTML's on ecRxiv are self-contained, so if there is a myHTML_files/ folder in the PR, it can be deleted and it should not affect the HTML. This means you can simply make a copy of the HTML and rename it to make a stable HTML. Name it like this: INDICATORID_XXX_version_x_y_z; where XXX is the indicator ID number, and x.y.z is the version number.


