This code base is intend to demonstrate some of the REST API standards, technology usage and the development practice. We have considered the the library as a sample system to come up with the APIs. 

Following are the entities of library management system

1. Student
2. Teacher
3. Librarian 
4. Book
5. cd
6. Self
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

### Self
* id
* location
* racks

### Rack
* id
* no
* books
* self