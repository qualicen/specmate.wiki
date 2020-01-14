# Creating a pull request
1. Assign Trellocard to Person
2. Move Trellocard to column ‘In Progress’
3. Create branch 
4. Work on feature
5. Check Travis at every commit (last build before creating pull request should run without errors)
6. Merge the newest version of develop into your branch
7. Create pull request, add a reviewer and insert the link to the trello-card
8. Add Trellocard to column ‘Review’ and add Reviewer, add date if necessary
9. If necessary, incorporate changes and have them reviewed 
10. Developer merges branch, if the changes are approved
11. Delete Branch
12. Move Trellocard to column ‘To Deploy’ (Remove persons from Card)

# Reviewing a pull request
1. Check if related Travis build passed ("All checks have passed")
2. Check if there a major merge conflicts 
3. Checkout branch 
4. Test functionality on local machine
5. Check if added code complies to style guide 