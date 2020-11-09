_** IN PROGRESS**_
This page lists all services, which are provided by the backend via the REST-interface.

## CRUD

| Service name | REST-Call | HTTP-Method | Description
| ------------- |-------------| -----| ---- |
| CopyService | duplicate | POST | Duplicate the given element |
| DeleteService | delete | DELETE | Delete an element |
| DetailsService | details | GET | Return an element |
| DetailsService | details | PUT | Update the element|
| ListRecursiveService | listRecursive | GET | Return all descendents (children and children of children... |
| ListService | list | GET | Return all direct children |
| ListService | list | POST | Create a new direct child |
| ModelImageService | listModelImage | GET | Return an png-image of a model |
| RecycleService | recycle | POST | Recycle an element and all descendents |
| RestoreService | restore | POST | Restore an element and all descendents |