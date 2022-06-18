# Errors

## Endpoint requires authentication
Endpoints that require the current user to be logged in.
- Request: endpoints that require authentication
- Error Response: Require authentication
  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:
    ```json
    {
      "message": "Authentication required",
      "status": 401
    }
    ```

## All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```