This is a description of the steps that must be taken to change the data model in Specmate, e.g. to add a new attribute.

1. **Change the ecore model**: Add your changes to the _specmate.ecore_ and/or _user.ecore_ in the _specmate-model-ecore_ bundle.
2. **Change the model version**: Change the version number of the model in the _specmate.ecore_ and _user.ecore_ (in textmode). The version number corresponds to the current date according to the format: _YYYYMMDD_
3. **Change the tests**: So that all tests are still working, the version must also be adapted there. Update the following tests: _specmate-integration-test_ > _AuthenticationTest.java_
4. **Write a migrator**: Write a migrator for the new version in the _specmate-migration_ bundle  (in the pattern of the other migrators). 
5. **Generate Java-classes**: Open the _specmate.genmodel_ file in the _specmate-model-ecore_ bundle, click right on _Specmate_ and click _Generate Model Code_. Repeat it with the _user.genmodel_.
6. **Optional: Delete plugin files**: If errors occur, delete the _build.properties_, _plugin.properties_ and _plugin.xml_ files in the _specmate-model-gen_ bundle. 
7. **Generate TypeScript-files**: In the _specmate-model-generators-typescript_ bundle click right on the _Generate Typescript_Specmate.launch_ > _Run as_ > _Generate Typescript_Specmate_. Repeat it for the _Generate Typescript_User.launch_ file.
8. **Optional: Adapt the factory**: Add the changes to the factory in the _web\src\app\factory_ folder in the frontend.
9. **Build the UI**: Rebuild the UI (maybe twice).
10. **Optional: Clean projects**: It could be helpful to clean the project.
11. **Optional: Adapt the field-meta**: Maybe you have to change the _field-meta_ in the _web\src\app\model\meta_ folder in the frontend.