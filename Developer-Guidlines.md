# Development Process
To add features to the project: 

1. Pull the current version of the project
2. Create a new dev branch with title "issue-xx" for whatever issue you are working on
   - git checkout -b issue-xx
3. After the issue is complete pull the current project into your branch
   - git pull --rebase origin master
4. Resolve conflicts, if any 
5. Push your branch 
   - git push issue-xx
6. Create a pull request
