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




