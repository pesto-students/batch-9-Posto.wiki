# Git Workflow for team Posto

## **Steps to follow**

1. Pick up an issue or create an issue from the issues section
2. On your system go to master by `git checkout master`
3. Pull the latest data by `git pull origin master`
4. Check out your branch by `git checkout -b username/type#issue-number`
5. Make changes to your branch
6. Make sure you have added tests for your code
7. Make sure you have tested your functionality
8. Make sure all the tests pass
9. Check out master by `git checkout master`
10. Pull the latest data by `git pull origin master`
11. Check out your branch by `git checkout -`
12. Rebase master by `git rebase master`
13. In the case of conflicts, solve them and do `git add .` then `git rebase --continue`
14. Push your code by `git push origin username/type#issue-number`