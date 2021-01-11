# Creating a pull request
1. Pick a issue on Github
2. Move issue to column ‘In Progress’
3. Create branch 
4. Work on feature
5. Check Travis at every commit (last build before creating pull request should run without errors)
6. Merge the newest version of develop into your branch
7. Create pull request, add the issue via 'close #Nr' and add a reviewer 
9. If necessary, incorporate changes and have them reviewed 
10. Developer merges branch, if the changes are approved
11. Delete Branch

# Reviewing a pull request
1. Check if related Travis build passed ("All checks have passed")
2. Check if there a major merge conflicts 
3. Checkout branch 
4. Test functionality on local machine
5. Check if added code complies to style guide 