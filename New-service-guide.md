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

Edit deploy/setup.yml to change its description and the description in its dashboard Markdown to reflect the new service. Also change the default short name.

Update .travis.yml for Slack by running: `travis encrypt "cityofboston-doit:EUIp*************" --add notifications.slack.rooms` (get the rest of the API key from the Slack UI)

Check the `deploy` section of .travis.yml to make sure that the branches and destinations are suitable for the current stage of development.

Run `docker build .` to test that the container can build.

**Hack:** it’s a good idea to edit .travis.yml to add `deploy` to the list of branches that Travis will run on, and switch the deployment branch to `deploy` as well. Name your branch “deploy”. This will let you more easily iterate on deployment problems rather than PRing to the `production` branch all the time.

### AWS

#### Shared load balancer
Under EC2 Dashboard > Load Balancing > Load Balancers pick the load balancer you’ll be binding to and make a note of how many rules are currently in its listener. You’ll need to specify the index of your rule and it will need to be one more than the highest number currently there.

#### Deploy user
Under IAM > Users click “Add user” to make a user for Travis deploys. (Don’t do this if you’re adding production to a service that’s already deployed to staging; they’ll share a user.) Give it the name travis-ci.org+<GitHub repo>. Enable “Programmatic access” and don’t give it any permissions.

**Note down the Access ID and Secret Access Key.** You’ll need them for configuring the Travis build environment.

#### CloudFormation

In one window, go to CloudFormation and click "Create Stack" and load up the deploy/setup.yml file you just created. Here’s how to fill out the values:

_Worker services will not have all of these parameters._

**Stack name:** Apps<Environment>-<ShortName> (_e.g._ AppsStaging-ContactForm) If you will have more than one service in the environment, use another dash to differentiate. (_e.g._ AppsStaging-311Indexer-Devint2)

**CloudFormationTemplatesBucket:** Copy this from the parameters of another stack.

**ClusterStack:** Should be AppsStaging or AppsProd

**ContainerPort:** What port your service listens on, either by default or through your `$PORT` configuration in .env. Usually 3000 for webapps.

**DeployUserName:** Either the user you created just above, or the current staging Travis user, if you’re adding a production build.


Make sure to set the Notification SNS to “Apps-Deploy”
