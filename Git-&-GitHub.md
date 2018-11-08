# Git & GitHub best practices <br>
[![github logo](https://github.com/CityOfBoston/digital/blob/master/Wiki%20Tool%20Logos/github%20small.png)](https://github.com/)

:warning: Enable [two-factor authentication](https://help.github.com/articles/about-two-factor-authentication/) for your GitHub account. :warning:

## Repository

* All new software is checked in to GitHub.
* Legacy software that needs maintenance gets moved to GitHub.
<!-- * We are currently using one repo per project. This may change if we adopt a monorepo. See the [Accelerating Web Development](https://docs.google.com/document/d/1Hu9OTgQ8X9kta7rEreT25PZDi4kg6zxpIiphQSvQ7F8/edit) plan for details. -->
* Absent a _very_ compelling reason, repos are public from day one and source code is released under the [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/) public domain license.
* Webapps are being moved to a monorepo structure in [https://github.com/CityOfBoston/digital/](https://github.com/CityOfBoston/digital/).
* Main branch for repository is **develop**.
* Changes are made on feature branches and merged through PRs, regardless of whether those PRs are reviewed.
* Preferred naming convention for a branch is `service-name/feature`.
* Rebase to a single commit before making PR.
* Commit messages should be written in present tense.

## Pull Requests

* PRs should be merged by the assignee, who is typically the person who made the PR.
* Assignee should delete the branch once it has been merged into `develop`.
* Code reviews are required if more than one engineer has interest in the repo, regardless of the relative experience between the engineers.
* Code reviews take priority over feature work, and must be responded to quickly.
* Reviewer is responsible for approving changes detected by Percy.

_A note on code reviewing:_ We are still establishing team norms around effective code reviews and when they’re necessary. Nevertheless, several of us have found [How to Do Code Reviews Like a Human Part 1](https://mtlynch.io/human-code-reviews-1/) and [How to Do Code Reviews Like a Human Part 2](https://mtlynch.io/human-code-reviews-2/) quite valuable.

### Projects

* All development work must be in service of an issue or ticket. Product managers should own management of the projects.
* We use Github Projects to layer a Kanban board over GitHub issues.
* Our current Kanban columns are:
  * _Backlog:_ Priority-order ranking of work we’ve committed to doing. Do not let this grow indefinitely. Backlog tickets should not be assigned to anyone, on the basis that any engineer on the product could reasonably pick up the next-highest priority item. Other feature enhancements should be added to project wikis and reviewed quarterly.
  * _Next:_ Work we expect to do this week. These should be assigned.
  * _Current:_ In-progress work. Be mindful of a work in progress limit.
  * _Inventory:_ Work that is either out for code review or merged and not yet shipped. Can also include things that are out for approval or completed designs that are not implemented.
  * _Closed:_ Shipped stuff! Yay!
* We use automation to help manage our Kanban process. Documentation on the presets we use on every Kanban board can be found [online](https://github.com/CityOfBoston/digital/wiki/Information-on-Individual-Kanban-Column-Set-Up).
* Repos should have a red “blocked” tag that is added to cards that cannot be worked on. There should be an issue comment that explains the blockage.