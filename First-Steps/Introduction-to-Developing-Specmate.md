Specmate is an Angluar based Web Application with a (OSGi-based) Java backend. 
Currently Angular 8 and Java 11 is used. 

# OSGi
The backend is an OSGi-based application which enforces a modular architecture for developing and deploying  applications and libraries. If you have not heard about OSGi yet, see the related references.
## Useful links
* https://enroute.osgi.org/

* https://osgi.org/specification/osgi.core/7.0.0/framework.service.html

* https://www.vogella.com/tutorials/OSGi/article.html

* http://blog.vogella.com/category/osgi/


# Configuration properties
Create dummy library folder:

`project.projects = file`


`## Config for project file`
`project.file.connector.pid = com.specmate.FileConnector`
`project.file.connector.fileConnector.folder = ./requirements`
`project.file.connector.fileConnector.user = user`
`project.file.connector.fileConnector.password = password`
`project.file.connector.connectorID = file`


`## Libraries for project jira`
`project.file.library = libraryjira`
`project.file.library.libraryjira.name = Library`
`project.file.library.libraryjira.description = LibraryJira Description`
