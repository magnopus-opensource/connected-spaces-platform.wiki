
The Connected Spaces Platform team uses a branching strategy initially inspired by the [GitFlow](#gitflow) branching methodology to streamline the development process and ensure a structured workflow. There have been iterations made to this original strategy to support the process as the team wish for it to work. As such, it cannot be directly compared with GitFlow.
This document outlines the branching strategy as defined by the team.

## Branches

### [develop](https://github.com/magnopus-opensource/connected-spaces-platform/tree/develop)

The develop branch serves as the main branch for ongoing development. It is locked to direct commits, and all new features and fixes will land in this branch after undergoing the Pull Request (PR) approval process. PR's at this level undergo build checks and tests, and require 2 review approvals to pass. PR's into `develop`should use the `Squash and Merge` merge option in GitHub when the PR contains more than 1 commit, to compact commit history. When doing so, please leave the commit description in its auto-generated form, as this helps generate correct readme notes.

### staging/*

We use the above naming convention to stage versions ready for release. Branches must follow the above pattern, where * indicates a wildcard. Our standards for names of these branches follow our version numbering guidelines and as such, are expected to look like so: `staging/v1.23.4`
Creation, modification and deletion of these branches are restricted to CSP members. `main` can only accept PR's from branches following this convention, any other names will be rejected in the PR Checks process.

To create a branch for staging purposes, base the new branch on `develop`, which should already contain merged PR's for the expected upcoming release. It is not expected that the staging branch be a long term branch, it should be created when a release is required and deleted following a PR merge to `main`.

### [main](https://github.com/magnopus-opensource/connected-spaces-platform/tree/main)

The main branch is used almost exclusively for hosting release versions of the Connected Spaces Platform Library. It contains the code for the latest stable release, and tags are created against this branch to mark release builds. The main branch is considered the primary dependency for support requests and bug reports from third parties. PR build/test checks do not run on this branch, but a check for source branch of the PR does occur, which will only allow a PR that comes from a branch of the `staging/*`naming convention.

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

Developers create branches off the `develop` branch for implementing changes. Once complete, they initiate a PR to merge the branch. While not currently enforced by rule, we advise and expect that branches have a singular focus. 
This means that fixes should not appear in a feature branch, and instead fixes should exist in a purpose made branch and merged separately. The same expectation applies to documentation changes or refactors that are unrelated to a feature being developed. It is acceptable and expected to have tests included in branches where features or fixes require them.

*Note that it is possible to work with multiple branches locally if there is a non-merged fix required for an in-development feature.* 

**Merges to `develop` should use Squash and Merge.**
If there is only 1 commit in the PR, it is acceptable to use `Create a merge commit`.

### Release Preparation

When the `develop` branch reaches a stable state with the desired set of features and fixes, a release candidate is prepared by creating a branch based off of `devlop`, in the naming convention `staging/*`. Further changes can be pushed from `develop` via PR to the new staging branch to iterate on the release candidate.

**Merges to `staging` should use `Create a merge commit` merge type. NOT `Squash` or `Rebase`!**


### Release Deployment

Once the `staging/*` branch has been deemed to be stable and fulfill its goals (stability, feature requirements, etc) it is merged into `main` via PR. A new tag is created on `main` to mark the release version, a new GitHub release is generated, and new `npm` packages are produced.

**Merges to `main` should use `Create a merge commit` merge type. NOT `Squash` or `Rebase`!**

### Maintenance and Hotfixes

If any critical issues arise in a release version, a hotfix must be created as a fix branch and merged to `devlop` and go through `staging/*`as per any other release, with a relevant version number increment.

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

1. Create a branch based on `develop` named using the convention `staging/*`
2. If there are later changes in `develop` that are needed for the release, more PRs can be iteratively submitted to the same branch
3. Once validated as a stable and complete release candidate, a PR is made to move `staging/*` into `main`.
4. Once merged into `main`, a tag is applied to mark the version, and builds are made of the associated packages.

## GitFlow 

GitFlow is a well established workflow with Git. Here are some links and information you can use to have a better understanding of where the idea came from, and how the process works.

* https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow
* http://datasift.github.io/gitflow/IntroducingGitFlow.html
* https://nvie.com/posts/a-successful-git-branching-model/

Below is a visual representation of the GitFlow strategy, though note that since we take the workflow as inspiration rather than dogma, our branch names differ and some of the use cases depicted may be handled differently.
<p align="center">
<img src="https://nvie.com/img/git-model@2x.png" alt="An image of the GitFlow model" width="50%" margin="auto"/>
</p>
