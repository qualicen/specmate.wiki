# Check if .jar is already bundled 
By dragging the .jar file to the 'Local' Repository in Eclipse, you can check if the .jar is already bundled (i.e. includes a Manifest) and can be directly used.

# How to add non bundled jars to the project
In order to add a jar which is not a bundled .jar, follow the following steps: 

1. Create a new OSGi project
2. Add a new folder within the created project named 'jar' and create a .gitignore file in the jar folder containing "!*.jar"
3. Copy the .jar file into the jar folder
4. Go to the bnd.bnd file in the created project and select the 'Source' tab 
4.1 Add the .jar file to the build path: -buildpath: jar/NameOfCharYouWantToAdd.jar;version=file
4.2 Depending on your jar and which part of the jar you want to use specify what you want to export:
 Export-Package: org.json 
4.3 Import everything bei specifying: Import-Package: *
5. Add the project to the build path of the project where you want to use the jar, by adding the name of the created project in the bnd.bnd file of the project where you want to use the jar
6. Go to the dev-specmate-all.bndrun file and click on 'Resolve' after a certain time a dialog appears, where possible issues are presented. Click on Finish.

# Adding .jar files with dependencies