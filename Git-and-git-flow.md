This project does not have only programming part, but also a bit of bureaucracy.

## Issues

For any new changes to the code, there are gonna be created an issue first, which describes in details what need to be done concretely.

An issue must have at least one label, which is used to categorize the issue.
Here are applicable the same logic of choosing the issue label as it is for [branches here](https://github.com/Alt-Org/Altzone-Server/wiki/dev-Branches#possible-branchesissues-types).
Also issue must have at least one assignee, who is gonna to solve the issue.

## Branches

After an issue is written, a new branch from `dev` branch must be created. So that for one issue there must be (and usually is) one branch. 
You can read here more about branches and their naming [here](https://github.com/Alt-Org/Altzone-Server/wiki/dev-Branches).

## Pull request

When the issue is done, that is the required changes in branch are done, a pull request to `dev` branch need to be created. 
The pull request must contain a title, shortly describing what changes were done as well as a description about the added feature.

Make sure to put me (@MikhailDeriabin) as the _Reviewers_, as well as me and you as _Assignees_. Also put the PR as well as the label of the issue.

### Pull request title

Title of the PR is a short description of what has been added or changed. Notice that this title will go to the release notes for the next build, so it should be clear what the PR is about exactly without a context.

### Pull request body

PR must have a overall description of what has been added, as well as a change list with each small feature added or changed.

### Pull request example

_Title:_

Added functionality for creating a new clan

_Body:_

Brief description

Now it is possible to add a new clan to the DB by using /clan POST endpoint.

Change list

  - Added /clan POST endpoint that creates a new clan
  - The /clan POST endpoint also creates a soul home for it
  - The logged-in user becomes an admin of the clan


## Code review

The code review is meant to be an additional check of the new code. Usually the review is done within one day.

## Typical workflow step-by-step

Please follow this workflow:

- Find an issue to do in [Status board](https://github.com/orgs/Alt-Org/projects/1/views/2) or [My tasks](https://github.com/orgs/Alt-Org/projects/1/views/6) view
- Open the issue by clicking on its name
- Read and understand a task from the issue
- Notice that the issue has a title, description, label (type of task), assignee (who is resolving the issue) and issue number (on top with a #-prefix, unique)
- Drag-and-drop the issue to the "In progress" column in [Status board](https://github.com/orgs/Alt-Org/projects/1/views/2) or change the issue status to "In progress" in [My tasks](https://github.com/orgs/Alt-Org/projects/1/views/6) list
- Create a new branch from the dev branch **(NOT main)** in your IDE or [here on GitHub](https://github.com/Alt-Org/Altzone-Server/branches). The branch name must have a unified form containing ([more about branches](https://github.com/Alt-Org/Altzone-Server/wiki/dev-Branches#branches-naming)):
 - _label_  same as the issue label, tells what kind of task the branch is resolving
 - _name_ 2-5 words name of choice, which should describe the task to be resolve. Name is used for identifying the branches between each other
 - _issue number_ same as the issue number
 - Example: feature/ProfileService-read-method-45 (adds new read method to ProfileService class)
- Checkout to the created branch in your IDE
- Write required code for the issue
- When code is written and the task is done, create a new pull request to the `dev` branch. You can do it [here on GitHub](https://github.com/Alt-Org/Altzone-Server/compare) as follows:
 - Choose the dev branch as _base:_ (on the left hand side) and this branch as _compare:_ (on the right hand side)
 - Click the "Create pull request" button and the pull request view will be open
 - Write a title of the pull request. It should describe in general what has been done in this branch
 - Write a description in case you have some questions related to the issue, or you was not able to make some of the requested tasks, or anything else you want to share
 - On the right hand side you can add additional information regarding the pull request.
 - Press the _Reviewers_ and choose me MikhailDeriabin as a reviewer from the list
 - Press the _Assignees_ and choose your account from the list as well as mine MikhailDeriabin
 - Press the _Label_ and choose the same label as your Issue has
 - If the Issue has a Milestone, press the _Milestone_ and choose the same milestone as the Issue has
 - Finally press the "Create pull request" button to publish your request
- Wait for the code review from me. In case everything is ok, I will approve your pull request and the branch will be removed automatically and you can remove the branch from your local machine. Notice however, that if there will be any changes required, I will write a comment below the pull request about them. You should be able to see the notification of incoming message in the Notifications tab (very top of the GitHub page on the right hand side next to your profile photo). If any changes are required, just checkout the branch in your IDE, make changes and push them to the branch and changes will be added automatically to the pull request. 