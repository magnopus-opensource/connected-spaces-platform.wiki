The Connected Spaces Platform team uses a branching strategy inspired by the [GitFlow](#gitflow) branching methodology to streamline the development process and ensure a structured workflow. This document outlines the branching strategy as defined by the team.

## Branches

### [develop](https://github.com/magnopus-opensource/connected-spaces-platform/tree/develop)

The develop branch serves as the main branch for ongoing development. It is locked to direct commits, and all new features and fixes will land in this branch after undergoing the Pull Request (PR) approval process.

### [staging](https://github.com/magnopus-opensource/connected-spaces-platform/tree/staging)

The staging branch is used for preparing release candidates. Features and fixes from the develop branch are cherry-picked and merged into the staging branch using the standard PR approval process. The staging branch can also serve as a testing platform for Quality Assurance (QA) purposes. Additionally, client teams can build new features against the proposed upcoming release code in this branch.

### [main](https://github.com/magnopus-opensource/connected-spaces-platform/tree/main)

The main branch is used almost exclusively for hosting release versions of the Connected Spaces Platform Library. It contains the code for the latest stable release, and tags are created against this branch to mark release builds. The main branch is considered the primary dependency for support requests and bug reports from third parties.

### Development Branches

Akin to _Feature Branches_ in strict GitFlow, these cover any change needed to the codebase. They they all follow the same conventions and standards.

These branches are to be made as and when they are needed, though they must follow specific naming patterns.

If the work being done is based on a Jira ticket, you will need the ticket ID to name the branch. If there is no ticket for the work, you may put NT-0.

> `Ticket-ID_Title_Example`
> * Ticket-ID - Either a Jira ticket ID (such as TIC-267, or TC-3012), or NT-0 otherwise.
> * Title - The title should summarise the work being done in the branch, it should not be overly long or too technical, but it should give the general reader an idea of the branches purpose. Any spaces that would be in the branch title, should be replaced with underscores (_).

Example branch names:

* `NT-0_hotfixing_token_refresh_expiry_failure`
* `TIC-456_Adding_Geolocation_System`
* `TIC-5398_Creating_new_doxygen_pages`

## Branching Workflow

The workflow provides a structured approach to managing the development process.

Here is a high-level overview of how a change moves from development through to release.

### Development

Developers create branches off the `develop` branch for implementing changes. Once complete, they initiate a PR to merge the branch.

**Merges to `develop` should use Squash and Merge.**

### Release Preparation

When the `develop` branch reaches a stable state with the desired set of features and fixes, a release candidate is prepared by pushing the `develop` branch up to `staging`. Further changes can be pushed from `develop` via PR to `staging` to iterate on the release candidate.

**Merges to `staging` should use `Create a merge commit` merge type. NOT `Squash` or `Rebase`!**

### Testing

The `staging` branch is used as a testing platform. Users can validate the release candidate and provide feedback.

### Release Deployment

Once the `staging` branch, has been deemed to be stable and fulfil its goals (stability, feature requirements, etc) it is merged into `main` via PR. A new tag is created on `main` to mark the release version, a new GitHub release is generated, and new `npm` packages are produced.

**Merges to `main` should use `Create a merge commit` merge type. NOT `Squash` or `Rebase`!**

### Maintenance and Hotfixes

If any critical issues arise in a release version, a hotfix branch is created from `main` to address the issue. Once the hotfix is complete, it is merged back into `main` and `develop`/`staging` based on circumstances at the time. A new tag is created on `main` to mark the updated hotfix release version.

## Examples

Below are some example scenarios illustrating how the process and workflow works in practice.

### Working on a new feature

1. Clone `develop` branch.
2. Create a new branch for your feature (Use the naming convention for branches as above).
3. Submit a PR to the `develop` branch once work is complete.
4. Await for PR build checks to validate the change is stable
5. Gain approval from two members of the Connected Spaces platform team
6. Merge to `develop`

### Making a new release version

1. `staging` should always begin at the same state as `main`.
2. Once changes start to land in `develop`, a PR can be made to merge to `staging` if this is seen as a release candidate
3. If there are more changes in `develop` that are needed for the release, more `staging` PRs can be iteratively submitted
4. Once validated as a stable and complete release candidate, a PR is made to move `staging` into `main`.
5. Once merged into `main`, a tag is applied to mark the version, and builds are made of the associated packages.

## GitFlow 

GitFlow is a well established workflow with Git. Here are some links and information you can use to have a better understanding of where the idea came from, and how the process works.

* https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
* http://datasift.github.io/gitflow/IntroducingGitFlow.html
* https://nvie.com/posts/a-successful-git-branching-model/

Below is a visual representation of the GitFlow strategy, though note that since we take the workflow as inspiration rather than dogma, our branch names differ and some of the use cases depicted may be handled differently.
<p align="center">
<img src="https://nvie.com/img/git-model@2x.png" alt="An image of the GitFlow model" width="50%" margin="auto"/>
</p>