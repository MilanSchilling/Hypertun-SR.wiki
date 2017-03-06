## Simple rules for using [git](https://git-scm.com/documentation) successfully

1. check the [network graph](https://github.com/Milaneseirokese/Hypertun-SR/network) on the remote repo to see what has happended
2. **pull** all the changes to your local copy and resolve possible merge conflicts
3. implement new feature:
   * create new branch from master with proper name
   * **Branches are proprietary, the owner of the branch is the only one to modify. Rest of the team should only comment!**
   * implement your stuff ...
4. commit local changes to remote
5. push commits to remote
6. **before** opening a pull request be sure to merge the master branch into your feature branche and test if everything still works
7. open pull request (PR) as soon as branch should be reviewed
8. merge PR into master once successfully reviewed by teammate