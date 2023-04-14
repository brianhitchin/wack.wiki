**Smack** API documentation for the backend is as follows:

# Users

### USER AUTHENTICATION/AUTHORIZATION

All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
    * Status Code: 401
    * Headers:
        * Content-Type: application/json
    * Body:
        * ```
          {
            "errors": ["Unauthorized"],
          }
          ```




