All routes are prefaced with `/api/`

# Errors

## Endpoint requires authentication
Endpoints that require the current user to be logged in.
- Request: endpoints that require authentication
- Error Response: Require authentication
  - Status Code: `401`
  - Headers:
    - Content-Type: `application/json`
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

  - Status Code: `403`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

# Session

## Get the Current User

Returns information about the current user that is logged in.

- Require Authentication: `true`
- Request

  - Method: `GET`
  - URL: `/session`
  - Body: `none`

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    "id": 1,
    "first_name": "John",
    "last_name": "Doe",
    "email": "john.doe@aol.net",
    "location": {
      "city": "Dallas",
      "state": "Texas",
      "timezone": "GMT-5",
    ```  

## Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: `false`
- Request

  - Method: `POST`
  - URL: `/session`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "email": "john.doe@aol.net",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Doe",
      "email": "john.doe@aol.net",
      "token": ""
    }
    ```

- Error Response: Invalid credentials

  - Status Code: `401`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "status_code": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: `400`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Validation error",
      "status_code": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: `false`
- Request

  - Method: `POST`
  - URL: `/users`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "id": 1,
      "first_name": "John",
      "last_name": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: `403`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "User already exists",
      "status_code": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: `400`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Validation error",
      "status_code": 400,
      "errors": {
        "email": "Invalid email",
        "first_name": "First Name is required",
        "last_name": "Last Name is required"
      }
    }
    ```

# Users

## Get Details of a User by Id

Returns the details of a user specified by its id.

- Require authentication: `false`
- Request
  - Method: `GET`
  - URL: `/users/:userId`
  - Body: `none`

- Successful Response
  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:
  ```json
  {
    "id": 1,
    "first_name": "John",
    "last_name": "Doe",
    "location": {
      "city": "Dallas",
      "state": "Texas",
      "timezone": "GMT-5"
    }
  }
  ```

- Errors Response: Couldn't find a User with the specified id
  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:
    ```json
    {
      "message": "User couldn't be found",
      "status_code": 404
    }
    ```

# Restaurants

## Get all Restaurants

- Require authentication: `false`
- Request
  - Method: `GET`
  - URL: `/restaurants`
  - Body: `none`

- Successful Response
  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:
  ```json
  {
    "restaurants": [
    {
      "id": 1,
      "name": "Amelia's Bakery",
      "url": "amelias-bakery-dallas",
      "cuisine_type": "Baked Goods"
      "location": {
        "city": "Dallas",
        "state": "Texas",
        "timezone": "GMT-5"
      },
      "opening_time": "11am",
      "closing_time": "8pm",
      "price": 2,
      "capacity": 40,
      "address_line_1": "123 Main Street",
      "address_line_2": "",
      "location": {
        "city": "Pittsburgh",
        "state": "Pennsylvania",
        "timezone": "GMT-4"
      },
      "zip_code": 15237,
      "reservation_notes": "If you require special seating please let us know when you place your reservation.",
      "preview_image_url": "/images/j29a920ldnd0.png",
      "rating": 4.4
    }
    ]
  }
  ```

## Get details of a Restaurant from its unique url

Returns the details of a restaurant specified by its id.

- Require Authentication: `false`
- Request

  - Method: `GET`
  - URL: `/restaurants/:restaurantUrl`
  - Body: `none`

- Successful Response

  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "id": 1,
      "name": "Amelia's Bakery",
      "url": "amelias-bakery-dallas",
      "cuisine_type": "Baked Goods"
      "location": {
        "city": "Dallas",
        "state": "Texas",
        "timezone": "GMT-5"
      },
      "opening_time": "11am",
      "closing_time": "8pm",
      "price": 2,
      "capacity": 40,
      "address_line_1": "123 Main Street",
      "address_line_2": "",
      "location": {
        "city": "Pittsburgh",
        "state": "Pennsylvania",
        "timezone": "GMT-4"
      },
      "zip_code": 15237,
      "reservation_notes": "If you require special seating please let us know when you place your reservation.",
      "preview_image_url": "/images/j29a920ldnd0.png",
      "rating": 4.4,
      "images": [ "/images/j29a920ldnd0.png", "/images/jjoaiw29.jpg", "/images/jsaowoo929.png" ]
    }
    ```

- Error response: Couldn't find a Restaurant with the specified url

  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:

    ```json
    {
      "message": "Restaurant couldn't be found",
      "statusCode": 404
    }
    ```

## Get all Restaurants by Cuisine id
Get all restaurants who's cuisine id matches the specified cuisineId.

- Require authentication: `false`
- Request
  - Method: `GET`
  - URL: `/restaurants`
  - Headers:
    - Content-Type: `application/json`
  - Body:
    ```json
    {
      "cuisine_id": 1
    }
    ```

- Successful Response
  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:
  ```json
  {
    "restaurants": [
    {
      "id": 1,
      "name": "Amelia's Bakery",
      "url": "amelias-bakery-dallas",
      "cuisine_type": "Baked Goods"
      "location": {
        "city": "Dallas",
        "state": "Texas",
        "timezone": "GMT-5"
      },
      "opening_time": "11am",
      "closing_time": "8pm",
      "price": 2,
      "capacity": 40,
      "address_line_1": "123 Main Street",
      "address_line_2": "",
      "location": {
        "city": "Pittsburgh",
        "state": "Pennsylvania",
        "timezone": "GMT-4"
      },
      "zip_code": 15237,
      "reservation_notes": "If you require special seating please let us know when you place your reservation.",
      "preview_image_url": "/images/j29a920ldnd0.png",
      "rating": 4.4
    }
    ]
  }
  ```

# Cuisine Types

## Get all Cuisine Types

Returns all cuisine types and their ids.

- Require authentication: `false`
- Request
  - Method: `GET`
  - URL: `/cuisines`
  - Body: `none`

- Successful Response
  - Status Code: `200`
  - Headers:
    - Content-Type: `application/json`
  - Body:
  ```json
  {
    "cuisines": [
      {
        "id": 1,
        "type": "Mexican"
      },
      {
        "id": 2,
        "type": "American"
      },
      {
        "id": 3,
        "type": "Chinese"
      }]
  }
  ```

# Occasions

## Get all Occasions
Get a list of all the possible occasions

- Require Authentication: `false`
- Request
  - Method: `GET`
  - URL: `/occasions`
  - Body: `none`

- Successful Response
  - Status Code: `200`
  - Headers: 
    - Content-Type: `application/json`
  - Body:
    ```json
    {
      "occasions": [
        "Birthday",
        "Anniversary",
        "Date night",
        "Business meal",
        "Celebration"
       ]
    }
    ```

# Reservations

## Create a Reservation
Creates and returns a new reservation.

- Require Authentication: `false`
- Request
  - Method: `POST`
  - URL: `/restaurants/:restaurantId/reservations`
  - Headers:
    - Content-Type: `application/json`
  - Body:
    ```json
    {
      "party_size": 2,
      "timeslot_id": 25,
      "day": "31-May-2006",
      "special_request": "Please give the lobster a helicopter tour of the city prior to it being cooked.",
      "occasion_id": 3
    }
    ```

- Successful Response
  - Status Code: `201`
  - Headers:
    - Content-Type: `application/json`
  - Body:
    ```json
    {
      "id": 1,
      "user_id": 3,
      "restaurant_id": 1,
      "timeslot_id": 25,
      "day": "31-may-2006",
      "special_request": "Please give the lobster a helicopter tour of the city prior to it being cooked.",
      "": ""
    }
    ```

- Error Response: Couldn't find a restaurant with the specified id
  - Status Code: `404`
  - Headers:
    - Content-Type: `application/json`
  - Body:
    ```json
    {
      "message": "Restaurant couldn't be found",
      "status_code": 404
    }
    ```

- Error Response: Body validation error
  - Status Code: `400`
  - Headers:
    - Content-Type: `application/json`
  - Body:
    ```json
    {
      "message": "Validation Error",
      "status_code": 400,
      "errors": {
        "party_size": "Party size must be 1 or greater",
        "day": "Day must be a valid date",
        "timeslot_id": "Timeslot id must be valid",
        "occasion_id": "Occasion id must be valid"
      }
    }
    ```

- Error Response: Restaurant cannot accommodate reservation
  - Status Code: `400`
  - Headers:
    - Content-Type: `application/json`
  - Body:
    ```json
    {
      "message": "Restaurant cannot accommodate this party size at the specified time",
      "status_code": 400
    }
    ```
