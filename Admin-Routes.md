## api/admin/products
Route to get all produtcs. Method: GET

### Process:
* the system checks that user is registered and his role is admin
* admin get all inforamtion about all products

## api/admin/products/:id
Route to get one product by id: GET

### Procces:
* the system checks that user is registered and his role is admin
* system validate req parameters (id)
* if parameters(id) is valid admin get information about this product else he got error message

## api/admin/all-salesman. Method: GET

### Procces
* the system checks that user is registered and his role is admin
* admin gets a list of all sellers

## api/admin/pending-req/. Method: GET

## Procces
* the system checks that user is registered and his role is admin
* admin gets a list of all clients which wait approve to salesman role

## api/admin/pending-req/. Method: PUT

### Procces
* the system checks that user is registered and his role is admin
* system validate data of body req (id, status)
* if status in body req is 'approve' then usere role change to 'salesman' and status to 'approve'. If status is 'rejected' then 'status' change to 'rejected' and 'role' don`t change

## api/admin/products/:id. Method: DELETE

### Procces
* the system checks that user is registered and his role is admin
* system validate req parameters (id)
* system checks if this product has been deleted
* if product deleted admin gets error message else product delete