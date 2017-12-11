## Checklist

## Setup

### Web service prereqs

For web services, our system expects the following 2 behaviors:

 - It listens for TLS on its `$PORT`
 - It responds with a 200 to requests for `/admin/ok`

### Repo files

In the repo, copy-and-paste these files from a recent, similar service.

 - deploy/setup.yml
 - deploy/deploy.sh
 - .dockerignore
 - .travis.yml
 - Dockerfile
 - entrypoint.sh

Mark entrypoint.sh and deploy/deploy.sh executable.

Edit deploy/setup.yml to change its description and the description in its dashboard Markdown to reflect the new service.

Update .travis.yml for Slack by running: `travis encrypt "cityofboston-doit:EUIp*************" --add notifications.slack.rooms` (get the rest of the API key from the Slack UI)

Check the `deploy` section of .travis.yml to make sure that the branches and destinations are suitable for the current stage of development.

Run `docker build .` to test that the container can build.

**Hack:** it’s a good idea to add `deploy` to the list of branches that Travis will deploy from in the .travis.yml file, and to name your branch “deploy”. This will let you more easily iterate on deployment problems rather than PRing to the `production` branch all the time.