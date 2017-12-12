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
Look at the [shared resource list](Shared-resource-list) and add a new priority entry for your service in the ALB you’re going to use (or claim an “unused” number).

(See below for picking the stack name and ALB you’ll put in here.)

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

**Environment:** Either “staging” or “production”. Currently passed to the common / webapp resources templates but not used by anyone.

**LoadBalancerListenerPriority:** The claimed priority from the [shared resource list](Shared-resource-list) document.

**LoadBalancerStack:** If you’re on staging, “AppsStagingAlb”. If you’re in production but don’t need Incapsula in front of your service, “AppsPublicAlb”. If you want an ALB that only allows City / Incapsula traffic, “AppsProdAlb”.

**PublicDnsName:** Fully-qualified domain name your app will be accessible at. Likely something like `short-name.digital-staging.boston.gov`

**ServiceDesiredCount:** Number of instances you intend to run. **Used only for monitoring.** The deploy script is where the actual number of running services is set. (It’s up to you to keep these consistent.)

**ShortName:** kebab-case name for your service. Used in making log streams, ECS registries, _&c._ Should be close to the GitHub repository name, and the kebab-case translation of the ShortName from the “Stack name” field. Shouldn’t be too long.

Click **Next**. Under **Advanced** set the “Notification options” to the “Existing Amazon SNS topic” of “AppsSns-Deploy”. This will send deploy / rollback notices to Slack via the Shippy-Toe service.

Click **Next** again, acknowledge that IAM resources will be created, and click **Create**.

Make sure to set the Notification SNS to “Apps-Deploy”
