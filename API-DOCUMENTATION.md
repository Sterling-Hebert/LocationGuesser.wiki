## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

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
### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "email": "john.smith@gmail.com",
        "username": "JohnSmith",
        "profile_picture" : "profilepic.url",
        "country_banner" : United States,
        "group_id": 1
      }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "username": "johnSmit",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "country_banner": "United States"
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "country_banner": "United States"
      "token": ""
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "country_banner": "Country Banner is required"
      }
    }
    ```

### View Game modes
- Require Authentication: True
- Request

  - Method: GET
  - URL: /api/modes
  - Headers:
    - Content-Type: application/json
  - Body:
```json
{
[{
"mode": "World",
},
{
"mode": "Famous Places",
},
{
"mode": "United States",
}]
}
```
### Create World Game

User can create game based on the modes.

- Require Authentication: True
- Request

  - Method: POST
  - URL: /api/modes/world
  - Headers:
    - Content-Type: application/json
  -Body: 
```json 
{
"game_mode": "World"
}
```

  - Successful response Body:
```json
{
"id": 200,
"user_id": 2,
"game_mode": "World",
"created_at": "2023-10-11",
"updated_at": "2023-10-11",
}
```

### Create Famous Places Game

User can create game based on the modes.

- Require Authentication: True
- Request

  - Method: POST
  - URL: /api/modes/famous-places
  - Headers:
    - Content-Type: application/json
  -Body: 
```json 
{
"game_mode": "Famous Places"
}
```

  - Successful response Body:
```json
{
"id": 200,
"user_id": 2,
"game_mode": "Famous Places",
"created_at": "2023-10-11",
"updated_at": "2023-10-11",
}
```

### Create United States Game

User can create game based on the modes.

- Require Authentication: True
- Request

  - Method: POST
  - URL: /api/modes/united-states
  - Headers:
    - Content-Type: application/json
  -Body: 
```json 
{
"game_mode": "United States"
}
```

  - Successful response Body:
```json
{
"id": 200,
"user_id": 2,
"game_mode": "United States",
"created_at": "2023-10-11",
"updated_at": "2023-10-11",
}
```

### Create Social Group

User can create groups.

- Require Authentication: True
- Request

  - Method: POST
  - URL: /api/social/create
  - Headers:
    - Content-Type: application/json
  -Body: 
```json 
{
 "group_banner": "img.url",
 "group_name": "Sterls Group"
}
```
  - Successful response Body:
```json
{
"id": 200,
"group_owner_id": 4
"group_banner": "image url",
"group_name": "Sterls Group",
"created_at": "2023-10-11",
"updated_at": "2023-10-11",
}
```
 - Unsuccessful response Body:
```json
{
"group_banner": "image must be an url",
"group_name": "group name taken",
}
```

### View Groups

User can other groups.

- Require Authentication: True
- Request

  - Method: GET
  - URL: /api/social/explore
  - Headers:
    - Content-Type: application/json
  -Body: 

Successful Response:
``` json 
groups: {
[
{
 "group_banner": "img.url",
 "group_name": "Sterls Group"
},
{
 "group_banner": "img.url",
 "group_name": "Windy's Group"
},
{
 "group_banner": "img.url",
 "group_name": "Bob's Group"
} 
]
}
```

Unsuccessful Response:

```json
{
"message": "No groups available"
}

### View Your Group

User can view their group.

- Require Authentication: True
- Request

  - Method: GET
  - URL: /api/social/my-group
  - Headers:
    - Content-Type: application/json
  -Body: 

Successful Response:
``` json 
groups:
 {
[
{
 "group_banner": "img.url",
 "group_name": "Sterls Group"
 "group_memebers_count": 34,
 "group_ranking":{
{
  "1": "SterlingHeb",
  "highScore": 2456,
  "AverageScore": 2100
},
 {
  "2": "Joe",
  "highScore": 2436,
  "AverageScore": 2000
},
]
}
```

Unsuccessful Response:

```json
{
"message": "No groups available"
}

