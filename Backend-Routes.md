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
      "message": "Authentication required",
      "statusCode": 401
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
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/session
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
      "username": "JohnSmith",
      "profilepic_url": "imgUrl",
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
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
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "token": ""
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * URL: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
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
      "id": 1,
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "profilepic_url": "imgUrl",
      "token": ""
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

* Error response: User already exists with the specified username
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```


* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "username": "Invalid Username",
      }
    }
    ```
## ASK QUESTIONS

### Get all Questions

Returns all the Questions.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/questions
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
          "ownerId": 1,
          "profilepic_url": "imgUrl",
          "title": "How to ask a new question?",
          "body": "I want to ask a new qustion.",
          "category": "python",
          "votesNum": "10",
          "answersNum": "10",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get all Questions of current user

Returns all the Channels.

* Require Authentication: Yes
* Request
  * Method: GET
  * URL: /api/questions/current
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
          "ownerId": 1,
          "profilepic_url": "imgUrl",
          "title": "How to ask a new question?",
          "body": "I want to ask a new qustion.",
          "category": "python",
          "attachment": "img",
          "votesNum": "10",
          "answersNum": "10",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```

### Get details of a single Question from an id

Returns the details of a channel specified by its id.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/questions/:question_id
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
          "ownerId": 1,
          "profilepic_url": "imgUrl",
          "title": "How to ask a new question?",
          "body": "I want to ask a new qustion.",
          "category": "python",
          "attachment": "img",
          "votesNum": "10",
          "answersNum": "10",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "Answers": [
             {
               "id": 1,
               "question_id": 1,
               "owner_id": 1,
               "profilepic_url": "imgUrl",
               "content": "This is my first answer!"
               "attachment": "img",
               "codeSnippet": "code",
               "votesNum": "10",
               "createdAt": "2021-11-19 20:39:36",
               "updatedAt": "2021-11-19 20:39:36",
             }
        
           ]
         }
       ]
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
      "statusCode": 404
    }
    ```

### Create a Question

Creates and returns a new question.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/questions
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "title": "How to ask a new question?",
       "body": "I want to ask a new qustion.",
       "category": "python",
       "attachment": "img",
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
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
       "owner_id": 1,
       "title": "How to ask a new question?",
       "body": "I want to ask a new qustion.",
       "category": "python",
       "attachment": "img",
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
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
          "title": "Title is required",
          "description": "Description is required",
      }
    }
    ```

### Edit a Question

Updates and returns an existing question.

* Require Authentication: true
* Require proper authorization: Question must belong to the current user
* Request
  * Method: PUT
  * URL: /api/questions/:question_id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "title": "How to ask a new question?",
       "body": "I want to ask a new qustion.",
       "category": "python",
       "attachment": "img",
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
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
       "owner_id": 1,
       "title": "How to ask a new question?",
       "body": "I want to ask a new qustion.",
       "category": "python",
       "attachment": "img",
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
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
          "title": "Title is required",
          "description": "Description is required",
      }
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
      "statusCode": 404
    }
    ```

* Error response: Current user is not the ownner of this question
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "You are not the owner of this question",
      "statusCode": 403
    }
    ```
### Delete a Question

Deletes an existing question.

* Require Authentication: true
* Require proper authorization: Question must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/questions/:question_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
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
      "statusCode": 404
    }
    ```
## ANSWER QUESTIONS

### Get all answers of the Current User

Returns all the answers written by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/answers/current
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
          "ownerId": 1,
          "questionId": 1,
          "content": "This is my first answer!",
          "votesNum": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "profilepic_url": "imgUrl",
            "userName": "Smith"
          },
          "Question": {
            "id": 1,
            "ownerId": 1,
            "title": "How to ask a new question?",
          },
        }
      ]
    }
    ```

### Get all Answers by a Question's id

Returns all the answers that belong to a question specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/questions/:question_id/answers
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
          "ownerId": 1,
          "questionId": 1,
          "content": "This is my first answer!",
          "attachment": "img",
          "codeSnippet": "code",
          "votesNum": 5,
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "User": {
            "id": 1,
            "profilepic_url": "imgUrl",
            "userName": "Smith"
          },
        }
      ]
    }
    ```

* Error response: Couldn't find Answers with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Question couldn't be found",
      "statusCode": 404
    }
    ```

### Post an Answer for a Question based on the Question's id

Create and return a new answer for a Question specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * URL: /api/questions/:question_id/answers
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "content": "This is my first answer!",
       "attachment": "img",
       "codeSnippet": "code",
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
       "ownerId": 1,
       "questionId": 1,
       "content": "This is my first answer!",
       "attachment": "img",
       "codeSnippet": "code",
       "votesNum": 0,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "content": "Content is required",
      }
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
      "statusCode": 404
    }
    ```

### Edit an Answer

Update and return an existing answer.

* Require Authentication: true
* Require proper authorization: Answer must belong to the current user
* Request
  * Method: PUT
  * URL: /api/answers/:answer_id
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
       "content": "This is my first answer!",
       "attachment": "img",
       "codeSnippet": "code",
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
       "ownerId": 1,
       "questionId": 1,
       "content": "This is my first answer!",
       "attachment": "img",
       "codeSnippet": "code",
       "votesNum": 0,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "content": "Content is required",
      }
    }
    ```

* Error response: Couldn't find an Answer with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Answer couldn't be found",
      "statusCode": 404
    }
    ```

### Delete an Answer

Delete an existing answer.

* Require Authentication: true
* Require proper authorization: Answer must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/answers/:answer_id
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted",
      "statusCode": 200
    }
    ```

* Error response: Couldn't find an Answer with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Answer couldn't be found",
      "statusCode": 404
    }
    ```
## SEARCH for QUSETIONS

Return questions filtered by query parameters.

* Require Authentication: false
* Request
  * Method: GET
  * URL: /api/questions
  * Query Parameters
    * keyword: string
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
          "ownerId": 1,
          "profilepic_url": "imgUrl",
          "title": "How to ask a new question?",
          "body": "I want to ask a new qustion.",
          "category": "python",
          "votesNum": "10",
          "answersNum": "10",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
        }
      ]
    }
    ```
## UPVOTE / DOWNVOTE ANSWER
### Edit a Upvote for an Answer based on the Answer's id

Edit and return a new vote for an Answer specified by id.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/answers/:answer_id/votes
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
       "isVote": true,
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
       "answerId": 1,
       "isVote": true,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
    }
    ```

### Edit a Downvote for an Answer based on the Answer's id

Create and return a new vote for an Answer specified by id.

* Require Authentication: true
* Request
  * Method: PUT
  * URL: /api/answers/:answer_id/votes
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
       "isVote": false,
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
       "answerId": 1,
       "isVote": false,
       "createdAt": "2021-11-19 20:39:36",
       "updatedAt": "2021-11-19 20:39:36",
    }
    ```