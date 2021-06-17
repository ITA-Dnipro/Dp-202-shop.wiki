### Process

Every user who wants to enter the system, first of all, should sign up by entering Login, Email address, Password, Name, Phone Number. 
Name and Phone Number are optional.

If all fields are valid: 
1. The system checks if the user with such login or email already exists. 
2. Then it changes the password user entered to hash.
3. Successfully registered user will be added to the list of users with client role by default.

## Salesman registration 
###  Process

If client wants to be a salesman (to get salesman`s rights), should submit a request to the admin. It is possible only if user has status "client".

If user is client and request has been sent, status will change to "pending". Then admin can confirm or reject registration.