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



