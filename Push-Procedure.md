## What are the steps in order to push successfully? 
### Make sure to follow them!

1. First of all before doing anything - **pull**: enter the line 'git pull'

2. Insert the desired updates to the code. 
   _Talk to the team and tell them which files you plan on changing for the best coordination_

3. _Sanity Check_ make sure the code compiles successfully without errors **or warnings**. 

4. Run spartanizer on the code.

5. Add the new changed files if relevant changes were made (i.e. moving, deleting or adding files).
   **Enter the line**: 'git add -A'

6. Commit the updates and changes of the code. Make sure to write an informative message with it, referencing the relevant issues (if such exist), with #issue_num. If this commit closes the issue - add closes before the #issue_num.
   **Enter the line**: 'git commit -m "....message.... [closes?] #issue_num" '

7. **Pull again** (just to make sure there are no conflicts in place) like in step 1. 
   _Merge if necessary._

8. Push your updates to the project! **Enter the line**: 'git push origin master'

9. Check Travis for errors in the updated code.