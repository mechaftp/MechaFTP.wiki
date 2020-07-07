# Development Process
## Getting Started

This project uses Maven wrapper to bootstrap your dependency installs. To get started:

1. Clone the repo.

    `git clone https://github.com/Evan-Kent/MechaFTP.git`

2. Change into the repo directory

    `cd MechaFTP`

3. Use the Maven wrapper to install dependencies

    `./mvnw install`

## To add features to the project

1. Pull the current version of the project to obtain the latest changes
   - `git pull origin master`
2. Create a new dev branch with title "issue-xx" for whatever issue you are working on
   - `git checkout -b issue-xx`
3. When you have added changes and committed your work, push your branch back up to the remote repo. To connect to a new branch on the repo, use `--set-upstream`
   - `git push --set-upstream origin issue-xx`
4. Create a pull request on github.com.
5. If there are any merge conflicts, pull the current changes into your branch
   - `git pull --rebase origin master`
4. Resolve conflicts, if any, and `git push` to update the PR 

