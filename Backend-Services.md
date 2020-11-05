_** IN PROGRESS**_
This page lists all services, which are provided by the backend via the REST-interface.

## CRUD

| Service name | REST-Call | HTTP-Method | Description
| ------------- |-------------| -----| ---- |
| ListService | list | GET | Return all direct children |
| ListService | list | POST | Create a new direct child |
| CopyService | duplicate | POST | Duplicate the given element |
| DeleteService | delete | DELETE | Delete an element |
| DetailsService | details | GET | Return an element |
| DetailsService | details | PUT | Update the element|
|  |  | GET |  |
|  |  | GET |  |
|  |  | GET |  |



* **[Service-Name]: [REST-Call] ([HTTP-Call)]**: [Description]

* **ListService: list (GET)**: Return all child-elements which are in the content-container of an element
* **CopyService: duplicate**: Duplicate the given element
* **DeleteService: delete**: Delete a element
* **DetailsService: details**: Return an element
* **ListRecursiveService: listRecursive**: Return all descendents (children and children of children...)
* **ListService: list**: Return all direct children
* **ModelImageService: listModelImage**: Return an png-image of a model
* **RecycleService: recycle (POST)**: Recycle an element and all descendents
* **RestoreService: restore (POST)**: Restore an element and all descendents