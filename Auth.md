### Process

* Every user who wants to enter the system should log in by entering Login and Password
* The system checks if the user is already registered by login and compare user's password with password from DB
* If not, system returns an error
* If user is registered, then user gets unique token.
* Each user has own role: client, salesman, admin. To check the role and to get access to admin's and salesman's routes there are middlewares: salesmanMiddleware, adminMiddleware.