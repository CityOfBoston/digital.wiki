## Conduct

Engineers on the Digital team will treat each other with kindness and respect. We will support each other in learning new things, honing our craft, and building great software for the people of Boston. We do not look down on each other for any reason, including background, area of expertise, or identity.

## Values

We value iterative development and continuous deployment. We recognize that delivering changes in small batches means that we go faster with a lower risk of breaking something.

We value communication and shared knowledge. While we may work on separate areas of Digital’s portfolio, we develop and document so that others can step into our shoes as needed. We visualize work to better communicate and hold ourselves accountable. We celebrate each other’s wins.

We value transparency. We are part of a public institution working for the people of Boston, and we are accountable to that. We make our roadmap, work in progress, and results public to all.

We value continuous improvement. We hold retrospectives and experiment with our process in order to learn and work together more effectively.

We value consistency in user experience and in code.

We value automation and defaults. Out-of-the-box solutions are easier to maintain and teach than custom ones.

We value security and privacy. We are stewards of the public’s data and take that responsibility seriously. We will not build software that can be used for abuse or harassment.

We value maintainability. Because projects move in and out of active development, we need good test coverage to guard against accidental breakages and easy development setup so that others can work on the code.

We value monitoring. We use services to report on exceptions and add alerts so that we know when our services are down. We record analytics for insight into how constituents use our products.

We value diversity of background, experience, and identity. Bringing people with different perspectives together to solve a problem leads to a stronger, more inclusive solution.

## Process

We run fairly process-lite, not because we reject process in general, we just only want to adopt what’s useful for doing the best work.

### Prioritization

The overall prioritization of projects is the responsibility of the Chief Digital Officer, and should be the overall guide for deciding which new work to “pull.” (Glossary: [What is a Pull System?](https://kanbanize.com/lean-management/pull/what-is-pull-system/)) Engineers have some leeway in this area to try and minimize switching cost between projects.

Prioritization of a project’s features is the responsibility of the product manager for that project. Work for a project should generally be pulled in priority order. Use good judgement to pull other work in exceptional cases (for example, someone you need to work with has free cycles).

It is the responsibility of engineering to provide honest information and be a good collaborator in the prioritization process. “Responsibility” for the CDO and PM is not “sole responsibility.” Engineering is expected to be a participant in the prioritization process.

See below about using a Kanban board to track prioritization within a project.

### Meetings

**Standups:** _Daily_

Participants: devs, PMs

Optional: design, content, CDO - they can be pulled in anytime, join anytime they wish 

1st 15 minutes:
* Accomplishments or discoveries from the previous day
* Priorities for the day
* Any roadblocks, questions, or hang-ups?

2nd 15 minutes (optional): Bonus round! Discussions that came up out of the status updates.

**Digital staff meeting:** _Tuesdays_

Participants: All digital team members plus invited guests as appropriate

Format: Each team member describes a “learn,” a “brag,” and any “flags” that the team needs to be aware of.

**Dev/PM sync:** _Mondays_

Participants: devs, PMs, CDO

Optional: design, content

Format:

Look over the [project prioritization](Home) and adjust as necessary.

Each person describes:
1) What is my focus for the week? 
1) What value am I shipping to constituents this week?

Team discussion:
1) What's slowing us down / how can we go faster? [identify any pain points]
1) Are there any experiments we want to run with our process?

**Project team meetings:** _Weekly_

Used when a project has more than one engineer.

Participants: Product manager and engineering for a particular project.

Format: Go right to left through the project’s Kanban board.

1) Remove “Shipped” items from the board
1) Review “Inventory.” What do we need to do to ship it?
1) Ask what is needed to move any “In Progress” cards forward.
1) Update “Next” to reflect what we expect to do for the week.
1) Ensure that the “Backlog” is still in priority order.

**Dev Guild:** _Bi-Weekly_

Participants: Engineers

Format: Go over any issues that affect engineering. Share knowledge and wins.

**#virtualdemo:** Every Friday, each member of the team should give a virtual “demo” of something that they shipped or is otherwise worth celebrating.

## Browsers We Support

These are browsers we support for development and quality assurance testing. Note: These are based on the City's top browser versions tracked via City's analytics traffic. These will be revisited quarterly by the product development team and quality assurance lead.

* Google Chrome 61 and higher  
* Safari 9 and higher
* Internet Explorer 11 and higher 
* Firefox 50 and higher
* Edge 13 and higher

#### Testing Breakpoints
* 320
* 840
* 1280

## Tools

### GitHub <br>
[![github logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/github%20small.png)](https://github.com/)

* All new software is checked in to GitHub.
* Legacy software that needs maintenance gets moved to GitHub.
* We are currently using one repo per project. This may change if we adopt a monorepo. See the [Accelerating Web Development](https://docs.google.com/document/d/1Hu9OTgQ8X9kta7rEreT25PZDi4kg6zxpIiphQSvQ7F8/edit) plan for details.
* Absent a _very_ compelling reason, repos are public from day one and source code is released under the [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) public domain license.
* Changes are made on feature branches and merged through PRs, regardless of whether those PRs are reviewed.
* PRs should be merged by the assignee, who is typically the person who made the PR.
* Code reviews are required if more than one engineer has interest in the repo, regardless of the relative experience between the engineers.
* Code reviews take priority over feature work, and must be responded to quickly.

_A note on code reviewing:_ We are still establishing team norms around effective code reviews and when they’re necessary. Nevertheless, several of us have found [How to Do Code Reviews Like a Human Part 1](https://mtlynch.io/human-code-reviews-1/) and [How to Do Code Reviews Like a Human Part 2](https://mtlynch.io/human-code-reviews-2/) quite valuable.

#### Continuous deployment apps

_For our S3 and Node-based apps, which can be pushed to production any time_

* The repo’s default branch is `production`, and PRs should be merged to it and deployed presently. It must be made “protected” in GitHub.
* Repos have a `staging` branch that can be force-pushed to for deployment to a staging environment, for changes that need production-like validation before being available publically.

#### Fixed-schedule deployments

_Boston.gov and the Hub are deployed on a fixed schedule rather than continuously, owing to the disruption of pushing new Drupal changes._

* Changes are made against a `develop` branch rather than `production`
* `develop` branch is pushed to a staging environment on a weekly schedule
* Issues in “Inventory” Kanban column get moved to “Staging” column
* Issue creator / feature owner validates fixes on staging
* Code gets merged to `production` branch and pushed to production the following week
* Issues move from “Staging” column to “Closed” after pushing to Production

_Possible change:_ Adding a “Staging” lane to differentiate with “Inventory” (not yet pushed to staging).

### Github Projects

* All development work must be in service of an issue or ticket. Product managers should own management of the projects.
* We use Github Projects to layer a Kanban board over GitHub issues.
* Our current Kanban columns are:
  * _Backlog:_ Priority-order ranking of work we’ve committed to doing. Do not let this grow indefinitely. Backlog tickets should not be assigned to anyone, on the basis that any engineer on the product could reasonably pick up the next-highest priority item. Other feature enhancements should be added to project wikis and reviewed quarterly.
  * _Next:_ Work we expect to do this week. These should be assigned.
  * _Current:_ In-progress work. Be mindful of a work in progress limit.
  * _Inventory:_ Work that is either out for code review or merged and not yet shipped. Can also include things that are out for approval or completed designs that are not implemented.
  * _Closed:_ Shipped stuff! Yay!
* We use automation to help manage our Kanban process. Documentation on the presets we use on every Kanban board can be found [online](https://github.com/CityOfBoston/digital/wiki/Information-on-Individual-Kanban-Column-Set-Up).
* Repos should have a red “blocked” tag that is added to cards that cannot be worked on. There should be an issue comment that explains the blockage.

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
* The Percy.io configuration should be set for a mobile width, the smallest desktop width, and a large desktop width. (See “Testing Breakpoints” above.)
* Percy.io changes must be approved before merge. Make sure there are no surprises.
* Non-deterministic UI, such as Mapbox or a random icon, should be either made deterministic or removed when run by Percy. Flaky UI is not tolerated.

### BrowserStack <br>
[![browserstack logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/browserstack%20small.png)](https://browserstack.com/)

We use BrowserStack to live test our website and mobile apps across mobile devices and platforms. BrowserStack’s device cloud carries an exhaustive list of devices that lets us easily/speedily switch between multiple breakpoints to test our site’s responsiveness.

We are currently experimenting with [TestCafe](https://testcafe.devexpress.com/) to run browser integration tests on top of BrowserStack. 

### Amazon Web Services <br>
[![aws logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/aws%20small.png)](https://aws.amazon.com/)
* All AWS setup should be done through CloudFormation templates. No one-off changes allowed.
* We may be moving to [Terraform](https://www.terraform.io/) in the near future for new services and deploys.
* Generic CloudFormation templates are checked in to the [devops](https://github.com/CityOfBoston/devops) repo. Services will also typically have a setup.yml template for service-specific customizations.
* We should never be surprised by an outage. CloudWatch should be monitoring our apps and the services they depend on.
* If an alarm goes off regularly, either its root cause should be fixed or the alarm should be adjusted or removed.

### Opbeat
[![opbeat logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/opbeat_small.png)](https://opbeat.com/)

* We use Opbeat to track server-side and client-side exceptions.
* Exceptions we cannot eliminate should be silenced on the Opbeat side or prevented from throwing in the first place. If necessary, they should be converted to logs that can be monitored.
* Opbeat is going away, we do not yet have a replacement.

### Updown.io <br>
[![updown logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/updownio%20small.png)](https://updown.io/)
* We use Updown.io for blackbox monitoring of our sites’ availability.
* Yes, parking tickets goes down every night and it’s annoying.

### Heroku
[![heroku logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/Heroku%202%20small.png)](https://www.heroku.com/home)

* Heroku is appropriate for very one-off apps (such as the 311 crowdsource app) where we don’t mind not being on a boston.gov URL or waiting for the dyno to spin up after inactivity.
* We only want to use free tier dynos going forward.

### Slack <br>
[![slack logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/Slack_Small.png)](https://slack.com/)

* We chat with each other in the `#swe-pals` channel to pass along interesting engineering things or to co-ordinate shared things.
* The `#digital_builds` channel reports build and deployment status.
* The `#digital_monitoring` channel reports alerts and exceptions.

### Listservs 
The team communicates via Google Group listservs:

* digital@boston.gov
* digital-dev@boston.gov
* webmaster@cityofboston.gov
 
 
_Last updated on 5/7/2018_