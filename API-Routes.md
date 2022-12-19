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


* Error response: Couldn't find a Question with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Question couldn't be found",
    }
    ```

## Create Question

Creates and returns a new question.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /questions/
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "How do I render an array?",
      "body": "I don't understand this at all. Can someone help me?"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "title": "How do I render an array?",
      "body": "I don't understand this at all. Can someone help me?"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
              "text": "This field is required",
	      "title": "This field is required"
       } 
    }
    ```

### Edit a Question

Updates and returns an existing question.

* Require Authentication: true
* Require proper authorization: Question must belong to the current user
* Request
  * Method: PUT
  * URL: /questions/:questionId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "title": "Updated Title",
      "body": "Updated Title"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "title": "Updated Title",
      "body": "Updated Title"
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:40:36"
    }
    ```

* Error response: Couldn't find a question with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "question couldn't be found",
    }
    ```

### Delete a Question

Deletes an existing question.

* Require Authentication: true
* Require proper authorization: Question must belong to the current user
* Request
  * Method: DELETE
  * URL: /questions/:questionId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
    }
    ```

* Error response: Couldn't find a question with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Question couldn't be found",
    }
    ```

## Answers

### Get all Answers for a Question

Returns all the answers for a question.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /questions/:questionId/answers
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Answers": [
        {
          "id": 1,
          "userId": 1,
          "questionId": 1,
          "answer": "It's simple! All you need to do is add the component.",
          "createdAt": "Nov 22 2022 11:22",
          "User": {
             "id": 1,
             "username": "demo-user",
          }
        }
      ]
    }
    ```

### Add Answer to Question

Creates and returns a new answer to an associated question

* Require Authentication: true
* Request
  * Method: POST
  * URL: /questions/:questionId/answers
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "answer": "It's simple! All you need to do is add the component."
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "questionId": 1,
      "answer": "It's simple! All you need to do is add the component."
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation error
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation Error",
      "statusCode": 400,
      "errors": {
              "answer": "This field is required",
       } 
    }
    ```

### Edit an Answer

Updates and returns an existing question.

* Require Authentication: true
* Require proper authorization: Answer must belong to the current user
* Request
  * Method: PUT
  * URL: /answers/:answerId
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "answer": "Updated Answer"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "questionId": 1,
      "answer": "Updated Answer",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:40:36"
    }
    ```

* Error response: Couldn't find an answer with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "answer couldn't be found",
    }
    ```

### Delete an Answer

Deletes an existing question.

* Require Authentication: true
* Require proper authorization: Question must belong to the current user
* Request
  * Method: DELETE
  * URL: /answers/:answerId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
    }
    ```

* Error response: Couldn't find an answer with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Answer couldn't be found",
    }
    ```

## TAGS - IN PROGRESS

### Questions

AllQuestions and SingleQuestion should include the key Tags:

Question: {
  ...questionData,
  Tags: [ 
    {
    tagId,
    tag,
    description
    }
   ]
  }

### POST /questions/:questionId/tags

  {
   "tagId": 1
  }

 With errors for "tag not found"

### DELETE /questions/:questionId/tags/:tagId 

- to remove a tag from a question

 With errors for "question not found" and "question does not have this tag"
 {
 "message": "Tag <tagId> successfully removed from question <questionId>"
 }

### GET 

/tags/:tagId should return the information about a single tag

{ 
  "tagId": 1,
  "tag": "Python",
  "description": "A cool declarative language named after the ever-famous Ball Python, not as is commonly believed, Monty Python"
  } 

### GET /tags/:tagId/questions 

should post all the questions that include this tag

 In the same format as AllQuestions and SingleQuestion
 with errors for No Tag Found

### POST /tags 

- to add a tag

  { 
  "tag": "Python",
  "description": "A cool declarative language named after the ever-famous Ball Python, not as is commonly believed, Monty Python"
  }

  should return the newly created tag 

  
{ 
  "tagId": 1,
  "tag": "Python",
  "description": "A cool declarative language named after the ever-famous Ball Python, not as is commonly believed, Monty Python"
  } 

  With errors for "tag": "This field is required", "tag": "Length must be between 1 and 30 characters" and "description": "Length must be between 10 and 500 characters"

## VOTES

### GET ALL QUESTIONS

```
[
  {
  ...questionData,
  totalScore: 0
  }
]
```

### GET SINGLE QUESTION

```
{
  ...questionData,
  totalScore: 0
}
```

### GET ALL ANSWERS

```
[
  {
    ...answerData,
    totalScore: 0
  }
]
```


### GET ALL VOTES FOR A QUESTION AND ANSWER

/api/questions/:questionId/votes
/api/answers/:answerId/votes

```
[
  {
  id: 1,
  userId: 1,
  questionId: 1,
  vote: 1
  }
]
```

### ADD VOTE TO QUESTION

POST /api/questions/:questionId/votes

Body: 
```
{
  vote: 1
}
```

Response:
201
```
{
   id: 1,
   questionId: 1,
   vote: 1
}
```


### ADD VOTE TO ANSWER

POST/api/questions/:questionId/votes

Body: 
```
{
  vote: 1
}
```

Response:
201
```
{
   id: 1,
   answerId: 1,
   vote: 1
}
```

### UPDATE VOTE

PUT /questionVotes/:voteId
PUT /answerVotes/:voteId

Body: 
```
{
  vote: 0
}
```

Response:
```
{
   id: 1,
   questionId: 1,
   vote: 0
}
```

### DELETE VOTE

DELETE /questionVotes/:voteId
DELETE /answerVotes/:voteId

No Body

Response
200
{
"message": "successfully deleted"
}

