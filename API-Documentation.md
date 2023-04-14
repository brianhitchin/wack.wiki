**Smack** API documentation for the backend is as follows:

# Users

### USER AUTHORIZATION

All endpoints that require authorization

All endpoints that require a current user to be logged in with appropriate credentials.

* Request: endpoints that require authorization
* Error Response: Require authorization
    * Status Code: 401
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": ["Unauthorized"],
          }
          ```

### Log In a User

Logs in a current user with valid credentials and returns the current user’s information.

* Require Authentication: False
* Request: 
    * Method: POST
    * URL: /api/auth/login
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "email": "example_email@aa.io",
            "password": "example_password"
          }
          ```
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![login](https://user-images.githubusercontent.com/63670745/232119940-c9b04b68-d33c-4679-a568-d8bd1b77338f.png)
* Error Response: invalid credentials
    * Status Code: 401
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![loginbadcre](https://user-images.githubusercontent.com/63670745/232120180-3a453104-ec40-49e1-b36c-ea598fe6d1e0.png)
* Error Response: body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![loginbv](https://user-images.githubusercontent.com/63670745/232120491-bb6685ac-e925-4af5-af86-f129cad959a7.png)

### Log Out

Logs out the currently authenticated user.

* Request: 
    * URL: /api/auth/logout
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "message": "User logged out"
          }
          ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current user’s information..

* Require Authentication: False
* Request: 
    * Method: POST
    * URL: /api/auth/signup
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "username": "example_username",
            "first_name": "example_first_name"
            "last_name": "example_last_name",
            "email": "example_email@aa.io",
            "password": "example_password"
          }
          ```
* Successful Response:
    * Status Code: 200
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![signup](https://user-images.githubusercontent.com/63670745/232123683-02087f5e-bee6-4752-9dfd-17e7e26b67fc.png)
* Error Response: Email already exists
    * Status Code: 401
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![signupemail](https://user-images.githubusercontent.com/63670745/232123771-a3e8d1e6-0eb9-494a-9e8f-6d6ea8d8fc7f.png)
* Error Response: body validation errors
    * Status Code: 400
    * Headers:
        * Content-Type: application/json
    * Body:
        * ![signupbv](https://user-images.githubusercontent.com/63670745/232123793-3552162f-c9b5-49d2-9414-ae932942a601.png)


