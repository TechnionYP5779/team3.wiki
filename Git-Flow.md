## What are the steps in order to push successfully? 
### Make sure to follow them!

### Pull
1. git checkout master
2. git pull

### Push
1. git checkout -b feature-branch
2. git status
3. git add .
4. git commit -m "relevant comment"
5. git push

### Approve Pull Requests
1. Go to tab Pull Requests in github
2. Find the request
3. Review it
4. Accept or Reject it appropriately

### Important Notes

1. _git status_ is not just for show! Make sure that all the modified/created/deleted files are relevant to the work you did. If it is not, change the _git add ._ with _git add <files you worked on>_. After you commited the changes use _git stash_ to revert the files you did not commit.

2. Insert the desired updates to the code. 
   _Talk to the team and tell them which files you plan on changing for the best coordination_

3. _Sanity Check_ make sure the code compiles successfully without errors **or warnings**. 

4. Run spartanizer on the code.

5. Commit the updates and changes of the code. Make sure to write an informative message with it, referencing the relevant issues (if such exist), with #issue_num. If this commit closes the issue - add closes before the #issue_num.
   **Enter the line**: 'git commit -m "....message.... [closes?] #issue_num" '

6. Check Travis for errors in the updated code.


*Note: This file was modified after change to the workflow was introduced.*