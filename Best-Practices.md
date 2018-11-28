## Essentials

* Use Yarn instead of NPM, because we are using [workspaces](https://yarnpkg.com/lang/en/docs/workspaces/) with Lerna.
* Set up and use Storybook to provide documentation as well as visual regression testing with Percy.
* Use TSLint and Prettier in every project.


## Testing

### Travis <br>
[![travis logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/TravisCI-Mascot%20small.png)](https://travis-ci.org/)
* Unless a repo is static content or an app with a very limited lifespan (_e.g._ private Amazon bid site) it must have some tests, which must be easily runnable by Travis.
* Test failures on the default branch must be addressed immediately.
* In general, tests must pass before merging a PR, though if the change will not affect the tests (such as a documentation or script change) it’s okay to override that requirement so you can move on.
* Travis should handle all packaging for deployment for maximum repeatability. For security reasons, it’s generally best to have a second process for actually executing the deploy, however.
* Flaky tests are not tolerated.

### Percy.io <br>
[![percy logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/percy%20small.png)](https://percy.io/)

* All apps with UI should be set up to submit to Percy.io as part of every PR.
* For React-based apps, this typically means using Storybook and is a good reason to make state-lite UI components that are fully exercised by Storybook.
* The Percy.io configuration should be set for a mobile width, the smallest desktop width, and a large desktop width. (See “Testing Breakpoints” above.)
* Percy.io changes must be approved before merge. Make sure there are no surprises.
* Non-deterministic UI, such as Mapbox or a random icon, should be either made deterministic or removed when run by Percy. Flaky UI is not tolerated.

### BrowserStack <br>
[![browserstack logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/browserstack%20small.png)](https://browserstack.com/)

We use BrowserStack to live test our website and mobile apps across mobile devices and platforms. BrowserStack’s device cloud carries an exhaustive list of devices that lets us easily/speedily switch between multiple breakpoints to test our site’s responsiveness.

We are currently experimenting with [TestCafe](https://testcafe.devexpress.com/) to run browser integration tests on top of BrowserStack. 



## Documentation



## Suggested tools

### [Cyberduck](https://cyberduck.io/)

Cloud storage browser.

### [SQLPro](https://www.macsqlclient.com/)

SQL Server client for OSX.


### [VS Code](https://code.visualstudio.com/)

Open source IDE.

In order to use VS Code for Drupal development, [use this guide](https://www.drupal.org/docs/develop/development-tools/configuring-visual-studio-code) as a starting point. The editor is highly configurable with many extensions available. You will likely want to customize it further based on your needs.

#### Helpful extensions
