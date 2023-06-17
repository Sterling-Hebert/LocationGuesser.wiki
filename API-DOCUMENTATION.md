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
        "profilePicture" : "profilePicUrl",
        "countryBanner" : "United States",
        "groupId": 1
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
        "countryBanner": "Country Banner is required"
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
"gameMode": "World"
}
```

  - Successful response Body:
```json
"game":
{
"id": 200,
"userId": 2,
"gameMode": "World",
"createdAt": "2023-10-11",
"updatedAt": "2023-10-11",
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
"game":
{
"gameMode": "Famous Places"
}
```

  - Successful response Body:
```json
{
"id": 200,
"userId": 2,
"gameMode": "Famous Places",
"createdAt": "2023-10-11",
"updatedAt": "2023-10-11",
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
"game":
{
"gameMode": "United States"
}
```

  - Successful response Body:
```json
{
"id": 200,
"userId": 2,
"gameMode": "United States",
"createdAt": "2023-10-11",
"updatedAt": "2023-10-11",
}
```

### Finished game post

- Post to the backend after a game is complete.

- Require Authentication: True
- Request

  - Method: POST
  - URL: /api/modes/united-states || /world || /famous-places
  - Headers:
    - Content-Type: application/json
  -Body: 

```json
"game": 
{
 "gameMode": "World",
 "finalScore": 1013
 "roundScores":
  [
   {
    1:{
        "score": 300,
      },
    2:{
         "score": 310,
      },
    3:{
         "score": 100,
       },
    4:{
         "score": 200,
       },
    5:{
         "score": 103,
       },

   }
 ]
}

```
### Game place Guess

User can edit their guess at any moment in a round.

- Method: PUT
  - URL: /api/modes/united-states
  - Headers:
    - Content-Type: application/json
  - Body: none

### Game cancel

User can cancel game in any round.

- require Authentication: True
- Request:

  - Method: Delete
  - URL: /api/modes/united-states
  - Headers:
    - Content-Type: application/json
  - Body: none

- Successful response Body:

```json 
"message": "Game canceled. No scores sent to backend"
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
 "groupBanner": "img.url",
 "groupName": "Sterls Group"
}
```
  - Successful response Body:
```json
{
"id": 200,
"groupOwnerId": 4
"groupBanner": "image url",
"groupName": "Sterls Group",
"createdAt": "2023-10-11",
"updatedAt": "2023-10-11",
}
```
 - Unsuccessful response Body:
```json
{
"groupBanner": "image must be an url",
"groupName": "group name taken",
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
"groups" : {
[
{
 "groupBanner": "img.url",
 "groupName": "Sterls Group"
},
{
 "groupBanner": "img.url",
 "groupName": "Windy's Group"
},
{
 "groupBanner": "img.url",
 "groupName": "Bob's Group"
} 
]
}
```

Unsuccessful Response:

```json
{
"message": "No groups available"
}
```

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

"group":
 {
  [
   {
 "groupBanner": "img.url",
 "groupName": "Sterls Group"
 "memeberCount": 34,
 "groupRanking":{
  {
  "1": "SterlingHeb",
  "highScore": 2456,
  "AverageScore": 2100
   },
   {
  "2": "Joe",
  "highScore": 2436,
  "AverageScore": 2000
    }
                 }
   }
  ]
}
```

-Unsuccessful Response:
``` json 
{
"group":
 {
"message": "Group doesn't exist"
}
```

-Unsuccessful Response:
``` json 
{
"group":
 {
[
{
 "groupBanner": "img.url",
 "groupName": "Sterls Group"
 "memebersCount": 0,
 "groupRanking":{
 "message": "No memebers available"
}
}
]
}
```

### Edit Social Group

User can create groups.

- Require Authentication: True
- Must be Owner
- Request

  - Method: PUT
  - URL: /api/social/my-group/edit
  - Headers:
    - Content-Type: application/json
  -Body: 
```json 
{
 "groupBanner": "img.url",
 "groupName": "Edited Sterls Group"
}
```
  - Successful response Body:
```json
{
"id": 200,
"groupOwnerId": 4
"groupBanner": "image url",
"groupName": "Edited Sterls Group",
"createdAt": "2023-9-11",
"updatedAt": "2023-10-11",
}
```
 - Unsuccessful response Body:
```json
{
"groupBanner": "image must be an url",
"groupName": "group name taken",
}
```

### Delete Social Group

User can create groups.

- Require Authentication: True
- Must be Owner
- Request

  - Method: PUT
  - URL: /api/social/my-group/edit
  - Headers:
    - Content-Type: application/json
  -Body: 
  - Successful response Body:
```json
{
"message": "Group has been deleted."
}
```
 - Send twice to confirm successful response Body:
```json
{
"message": "Group was not found"
}
```

### Personal Stats

- User can view their own stats on every game mode

- Require Authentication: True
- Request

  - Method: GET
  - URL: /api/stats
  - Headers:
    - Content-Type: application/json
  - Successful Body: 
```json
"stats":
[
"World":{
"GamesPlayed": 23,
"AvgScore": 1940,
"HighestScore": 2100
},
"Famous Places":{
"GamesPlayed": 13,
"AvgScore": 2140,
"HighestScore": 2200
},
"United States":{
"GamesPlayed": 12,
"AvgScore": 1930,
"HighestScore": 2000
},
]
```

Unsuccessful response:

```json 
"message": "User needs to play every game-mode at least once."
```

### Global Stats

- Users can view leaderboard rankings

- Require Authentication: True
- Request
  - Method: GET
  - URL: /api/global-board
  - Headers:
    - Content-Type: application/json
  - Successful Body: 
```json
"globalStats":
{
[
"1":{
"Username": "Joes"
"totalGamesPlayed": 213,
"AvgScore": 2450,
"HighestScore": 2500
},
"2":{
"Username": "Bobby"
"totalGamesPlayed": 203,
"AvgScore": 2350,
"HighestScore": 2500
},
"3":{
"Username": "JoesMama"
"totalGamesPlayed": 113,
"AvgScore": 2150,
"HighestScore": 2300
},
]
}
```

Unsuccessful response:

```json 
"message": "More users need to compete."
```


