## Setup
To setup Clue-Less on your local machine, go to the main page of the Repository, click on Code, and copy the HTTPS URL:
![image](https://github.com/procro04/clue-less/assets/35151483/7350c231-1849-43b1-a555-e88bbe70be7f)

- Using your favorite GUI or CLI, clone the URL. Then, in Visual Studio, open the Clue_Less.sln
- In the Solution Explorer on the right hand side of your screen, right click 'Solution Clue_Less', go to Configure Startup Projects...
- In the modal that pops up, select 'Multiple Startup Projects'. For Clue-Less and Clue-Less-Server, select 'Start' under 'Action' and hit Apply, then OK.

![image](https://github.com/procro04/clue-less/assets/35151483/4da8b43a-9c9d-44a8-8b46-d9abb8850888)

- Double check that your top toolbar says Multiple Startup Projects and you see the word Start with a green arrow:
![image](https://github.com/procro04/clue-less/assets/35151483/a0eafb0a-5dac-45b0-a2b3-6d9845fe095c)

You should now be able to startup and run Clue-Less!

## Feature Branching
- A good overview of the feature branching workflow [Feature Branch](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow)
- A good article on git rebase [Git Rebase](https://www.atlassian.com/git/tutorials/rewriting-history/git-rebase)
- [Git Cheat Sheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)

## Branches
- Will have a "main" branch and feature/bugfix/test, etc branches.
- Generally will want to create these branches off of main but there may be exceptions here.
- "main" will be the working branch for release level code. Will most likely use tags or create separate "release-" branches when a submission is due.
- Create an issue for every branch even if that branch is a feature. This allows an easy way to track all things that happen in the repo and allows for thread discussions for features and issues.
- Append each branch name with a simple description such as "feature-", "bugfix-", "test-", etc.

## Commits
- Commit often and with a detailed message of what the commit consists of.
- Squashing commits is most likely a good idea. This essentially takes all individual commits from the branch and creates a single commit and new message for the change. Maintains a clear and concise git history.

## Merging 
- Before starting a merge/pull request, be sure that your branch is rebased to the latest master.
- Rebasing allows the repo to maintain a linear history and makes it easy to see when exactly a feature was implemented, and makes it easy to revert to a working commit if the latest feature is found to have a bug. 
- There will most likely be times when several of us are working on different features and our branch may get out of sync with what is in master
- Create a pull request for your branch so that the team can review and approve or make suggestions.
  - Note that once a merge request is created and marked as final, DO NOT make any more edits to that branch.
- Our repo will be pretty small overall so I would say to not delete branches unless things are getting very cluttered.

## Code Review
- Not exactly sure how formal this needs to be right now, we can discuss it at the Tuesday meeting
- Right now my idea is to have everyone create a merge request, wait a day or 2, and if no one makes any suggestions go ahead and merge (assuming all features have been fully tested)
  - An exception to this is any major architectural change or a change that effects a large number of files. Then we may want to wait until the Tuesday meeting to have a more formal review.
