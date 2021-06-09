### If you update something in the UI and it does not show up follow these steps: 

- Refresh folder webcontent in specmate-ui-core bundle:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * In Eclipse: Project → Clean

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Open Developer Tools in your browser
- If you get an database related error (e.g. schema_locked): 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * Delete the entries of the database folder in the specmate-std-env bundle

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; * In Eclipse: Project → Clean

### Problems with the bundles:
- In Eclipse: Project → Clean
- Delete all generated files with the following command (GitBash on Windows): `find . -name generated -exec rm -rf {} \;`

### Reindex the lucene search results:
call` localhost:8080/services/rest/reindex`

