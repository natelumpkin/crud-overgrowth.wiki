## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": ["Unauthorized"],
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Current user does not have <action> rights",
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /auth
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith"
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /auth/login
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
          "email": "Email provided not found.",
          "password": "Password was incorrect.",
          "password": "No such user exists."
      }
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "demo@aa.io",
      "id": 1,
      "username": "Demo"
    }
    ```

* Error response: Body validation errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
          "email": "This field is required.",
          "password": "This field is required."
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /auth/signup
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "username": "max_capacity",
      "email": "max@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "max@gmail.com",
      "id": 6,
      "username": "max_capacity"
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
          "email": "Email address is already in use."
      }
	}
    ```

* Error response: User already exists with the specified username
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "errors": {
          "username": "Username address is already in use."
      }
	}
    ```

* Error response: Body validation errors
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
	  "errors": {
          "username": "This field is required.",
          "email": "This field is required.",
          "password": "This field is required."
	  }
	}
    ```

## QUESTIONS

### Get all Questions

Returns all the questions.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /questions
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Questions": [
        {
          "id": 1,
          "userId": 1,
          "title": "How do I render an array?",
          "text": "I don't understand this at all. Can someone help me?",
          "numAnswers": 12,
          "createdAt": "Nov 22 2022 11:22",
          "User": {
             "id": 1,
             "username": "demo-user",
          }
        }
      ]
    }
    ```

## Get Single Question

Returns all necessary data for a single question.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /questions/:questionId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
          "id": 1,
          "userId": 1,
          "title": "How do I render an array?",
          "text": "I don't understand this at all. Can someone help me?",
          "numAnswers": 12,
          "createdAt": "Nov 22 2022 11:22",
          "User": {
             "id": 1,
             "username": "demo-user",
    }
    ```
