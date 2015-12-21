This code base is intend to demonstrate some of the REST API standards, technology usage and the development practice. We have considered the the library as a sample system to come up with the APIs. 

Following are the entities of library management system

1. Student
2. Teacher
3. Librarian 
4. Book
5. cd
6. Shelf
7. Rack
8. Address

### Student
* id
* roleNo
* firstName
* lastName
* address
* books
* cds

### Teacher
* id
* roleNo
* firstName
* lastName
* address
* books
* cds

### Librarian
* id
* roleNo
* firstName
* lastName
* address
* books
* cds

### Book
* id
* name
* author
* publication
* year
* owner

### Cd
* id
* name
* author
* publication
* year
* owner

### Shelf
* id
* location
* racks

### Rack
* id
* no
* books
* shelf

### Address
* id
* addressLine1
* addressLine2
* addressLine3
* state
* country
* zip

## Relational Table

* USER (Teacher, Student, Librarian)
* USER_TYPE
* RESOURCE (Book, CD)
* RESOURCE_TYPE
* SHELF
* RACK
* SHELF_RACK_MAP
* USER_RESOURCE_MAP
* RACK_RESOURCE_MAP
* ADDRESS
