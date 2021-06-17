## api/user/add
Route to add new product in DB. Method: POST.

### Process:
* the system checks that user is registered and his role is salesman
* user passes required information about new product (vendor_code, product_name, manufacture, category, unit, amount, price, salesman_login, deleted) and optional information (ingredients, img, createdAt, updatedAt) in body field. 
* system validates data
* if data is valid, product is added to the list of all products in DB
* salesman gets message about successfully added product

## api/user/orders
Route to get information about own orders. Method: GET.

### Process:
* the system checks that user is registered and his role is salesman
* system gets all the orders of salesman with such id (which we can take from res.locals.user)
* salesman gets message with information about orders
* if there are no orders, salesman gets message: 'You have no orders at the moment'

## api/user/orders/[:id]
Route to get information about by salesman id and particular order id. Method: GET.

### Process:
* the system checks that user is registered and his role is salesman
* system gets one order of salesman with such id (which we can take from res.locals.user)
* salesman gets message with detailed information about order
* if there are no such order, salesman gets message: 'Order is not found'

## api/user/orders/[:id]
Route to mark salesman`s order with id as "completed" or "rejected". Method: PUT.

### Process:
* the system checks that user is registered and his role is salesman
* system gets one order of salesman with such id (which we can take from res.locals.user)
* validate given new status in body
* change order status
* salesman gets message with order id, new status and own id

## api/user/products
Route to get information about own products. Method: GET.

### Process:
* the system checks that user is registered and his role is salesman
* system gets all the orders of salesman with such id (which we can take from res.locals.user)
* salesman gets message with information about products
* if there are no products, salesman gets message: 'You have no products at the moment'
