# Create User
Attempt to create an account, if successful send email confirmation. Will check if email is in use, will not validate for matching passwords or email formatting.

## Authentication
Requires session cookie.

## URL
`POST /users`

## Request Form Data
Parameter | Type | Description | Requirement Type
---|---|---|---
email | string | Email address of the user. | Required
password | string | Password of the user. | Required
confirmedPassword | string | Password of the user for validation. | Required
firstName | string | User's first name. | Required
lastName | string | User's last name. | Required

## Example Request
```
fetch(`http://localhost:3001/users`, {
  method: 'POST',
  body: new URLSearchParams({
    'email': 'jdoe@example.com',
    'password': 'YourSecurePassword',
    'confirmedPassword': 'YourSecurePassword',
    'firstName': 'John',
    'lastName': 'Doe'
  })
}).then(response => response.json())
  .then(data => ...);
```

## Response Parameters
Parameter | Type | Description
---|---|---
token | string | The user token generated upon successful account creation. (Only for successful requests)
error | string | Error message detailing why the request failed. (Only for failed requests)

## Status Codes
Status Code | Description
---|---
201 | Account created successfully.
400 | Bad request, required information missing or invalid.
500 | Internal server error.

## Example Response
```
{
  'token': '6d167d57abd239ff77f67fd402d510b1f3b1286b10d03e7c48b30e200f529a8e'
}
```

# Update Password
Request password reset by sending an OTP reset code to the user's email if the email is attached to an account.

## Authentication
None required, but utilizes user's email for identification.

## URL
`PUT /users/password?email={email}`

## Request Form Data
N/A - URL Query Parameters used.

## Example Request
```
fetch(`http://localhost:3001/users/password?email=jdoe@example.com`, {
  method: 'PUT'
}).then(response => response.json())
  .then(data => ...);
```

## Response Parameters
N/A

## Status Codes
Status Code | Description
---|---
200 | Email sent or account not found (for privacy).
500 | Server error.

## Example Response
```
{
  // Response is indicated through HTTP status code
}
```

# Authenticate
Authenticate the user with credentials provided or use the token to authenticate.

## Authentication
Optional initial authentication via email and password, or via session token.

## URL
`POST /users/authenticate`

## Request Form Data
Parameter | Type | Description | Requirement Type
---|---|---|---
email | string | Email address of the user | Optional
password | string | Password of the user | Optional

## Example Request
```
fetch(`http://localhost:3001/users/authenticate`, {
  method: 'POST',
  body: JSON.stringify({
    'email': 'jdoe@example.com',
    'password': 'YourSecurePassword'
  }),
  headers: {
    'Content-Type': 'application/json'
  }
}).then(response => response.json())
  .then(data => ...);
```

## Response Parameters
Parameter | Type | Description
---|---|---
token | string | The user token generated upon successful authentication.

## Status Codes
Status Code | Description
---|---
200 | Authentication successful.
401 | Unauthenticated, wrong credentials provided.
500 | Internal server error.

## Example Response
```
{
  'token': '6d167d57abd239ff77f67fd402d510b1f3b1286b10d03e7c48b30e200f529a8e'
}
```

# Get User Information
Retrieve user information by user ID after authenticating token.

## Authentication
Requires valid user token.

## URL
`GET /users/:user_id`

## Request Form Data
N/A - URL Parameters used.

## Example Request
```
fetch(`http://localhost:3001/users/12345`, {
  method: 'GET',
  headers: {
    'Authorization': 'Bearer 6d167d57abd239ff77f67fd402d510b1f3b1286b10d03e7c48b30e200f529a8e'
  }
}).then(response => response.json())
  .then(data => ...);
```

## Response Parameters
Parameter | Type | Description
---|---|---
email | string | Email address of the user.
firstName | string | First name of the user.
lastName | string | Last name of the user.

## Status Codes
Status Code | Description
---|---
200 | User information successfully retrieved.
404 | User not found.
401 | Unauthorized access attempt.

## Example Response
```
{
  'email': 'jdoe@example.com',
  'firstName': 'John',
  'lastName': 'Doe'
}
```

# Edit User Information
Edit account information after authenticating with the old password or password reset token.

## Authentication
Requires valid user token and either old password validation or password reset token.

## URL
`PUT /users/:user_id`

## Request Form Data
Parameter | Type | Description | Requirement Type
---|---|---|---
email | string | New email address of the user. | Optional
oldPassword | string | Old password of the user. | Optional
newPassword | string | New password of the user. | Optional
confirmedPassword | string | New password of the user for validation. | Optional
firstName | string | New first name of the user. | Optional
lastName | string | New last name of the user. | Optional
emailConfirmation | string | Confirmation code sent to the new email. | Optional

## Example Request
```
fetch(`http://localhost:3001/users/12345`, {
  method: 'PUT',
  body: JSON.stringify({
    'email': 'newjdoe@example.com',
    'oldPassword': 'YourSecurePassword',
    'newPassword': 'YourNewSecurePassword',
    'confirmedPassword': 'YourNewSecurePassword',
    'firstName': 'Johnathan',
    'lastName': 'Doe'
  }),
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer 6d167d57abd239ff77f67fd402d510b1f3b1286b10d03e7c48b30e200f529a8e'
  }
}).then(response => response.json())
  .then(data => ...);
```

## Response Parameters
Parameter | Type | Description
---|---|---
email | string | Updated email address of the user.
firstName | string | Updated first name of the user.
lastName | string | Updated last name of the user.

## Status Codes
Status Code | Description
---|---
200 | User information updated successfully.
400 | Bad request, validation errors.
401 | Unauthorized, wrong old password or token.
500 | Internal server error.

## Example Response
```
{
  'email': 'newjdoe@example.com',
  'firstName': 'Johnathan',
  'lastName': 'Doe'
}
```

# Delete User
Delete a user account and associated data after authenticating token.

## Authentication
Requires valid user token.

## URL
`DELETE /users/:user_id`

## Request Form Data
N/A - URL Parameters used.

## Example Request
```
fetch(`http://localhost:3001/users/12345`, {
  method: 'DELETE',
  headers: {
    'Authorization': 'Bearer 6d167d57abd239ff77f67fd402d510b1f3b1286b10d03e7c48b30e200f529a8e'
  }
}).then(response => response.json())
  .then(data => ...);
```

## Response Parameters
N/A

## Status Codes
Status Code | Description
---|---
200 | Account successfully deleted.
404 | Account not found or not authorized to delete.
500 | Server error.

## Example Response
```
{
  // Response is indicated through HTTP status code
}
```

# List Courses
List all courses a user is enrolled in, with differences between teacher and student roles.

## Authentication
Requires valid user token.

## URL
`GET /courses`

## Request Form Data
N/A

## Example Request
```
fetch(`http://localhost:3001/courses`, {
  method: 'GET',
  headers: {
    'Authorization': 'Bearer 6d167d57abd239ff77f67fd402d510b1f3b1286b10d03e7c48b30e200f529a8e'
  }
}).then(response => response.json())
  .then(data => ...);
```

## Response Parameters
Parameter | Type | Description
---|---|---
courses | Array | List of courses the user is enrolled in, with role-specific data.

## Status Codes
Status Code | Description
---|---
200 | Successfully retrieved list of courses.
401 | Unauthorized, token invalid.
500 | Internal server error.

## Example Response
```
{
  'courses': [...]
}
```

# Create Course
Create a course and enroll the creator as a teacher.

## Authentication
Requires valid user token.

## URL
`POST /courses`

## Request Form Data
Parameter | Type | Description | Requirement Type
---|---|---|---
name | string | Name of the course. | Required
description | string | Description of the course. | Required

## Example Request
```
fetch(`http://localhost:3001/courses`, {
  method: 'POST',
  body: JSON.stringify({
    'name': 'Advanced Mathematics',
    'description': 'A course on advanced mathematics topics.'
  }),
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer 6d167d57abd239ff77f67fd402d510b1f3b1286b10d03e7c48b30e200f529a8e'
  }
}).then(response => response.json())
  .then(data => ...);
```

## Response Parameters
Parameter | Type | Description
---|---|---
id | string | ID of the newly created course.
name | string | Name of the newly created course.
description | string | Description of the newly created course.

## Status Codes
Status Code | Description
---|---
201 | Course created successfully.
400 | Bad request, required information missing or invalid.
401 | Unauthorized, token invalid.
500 | Internal server error.

## Example Response
```
{
  'id': 'course123',
  'name': 'Advanced Mathematics',
  'description': 'A course on advanced mathematics topics.'
}
```

# Join Course
Enroll a user in a course section using a join code.

## Authentication
Requires valid user token.

## URL
`POST /courses/join`

## Request Form Data
Parameter | Type | Description | Requirement Type
---|---|---|---
joinCode | string | Join code for the course section. | Required

## Example Request
```
fetch(`http://localhost:3001/courses/join`, {
  method: 'POST',
  body: JSON.stringify({
    'joinCode': 'ABC123'
  }),
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer 6d167d57abd239ff77f67fd402d510b1f3b1286b10d03e7c48b30e200f529a8e'
  }
}).then(response => response.json())
  .then(data => ...);
```

## Response Parameters
Parameter | Type | Description
---|---|---
section | string | The section the user was enrolled

## Status Codes
Status Code | Description
---|---
200 | Successfully joined the course.
400 | Bad request, join code invalid.
401 | Unauthorized, token invalid.
404 | Course or section not found.
500 | Internal server error.

## Example Response
```
```

# Unformatted Endpoint Doc:
```
/:course_id
GET /courses/:course_id
User Action: click on a course
Backend action: authenticate token & check user is enrolled in the course (teacher and student logic different here. Teacher role gets course information & all the sections, whereas student just gets course information)
Backend response:
● If authenticated, return 200 & the data
● Else, return 403 Routing:
● If 200, render the page for that course
● Else, send to home page unauthenticated
PUT /courses/:course_id
Body: { “name”: “”, “description”: “”, “published”: true/false } User Action: teacher is updating their course
Backend action: authenticate token & update the information Backend response:
● If authenticated, return 200 & the data
● Else, return 403 Routing:
● If 200, render the page for that course
● Else, send to home page unauthenticated
DELETE /courses/:course_id
User Action: teacher is deleting a course
Backend Action: authenticate token & delete the course & all its data Backend response:
● If authenticated, delete the course, all associations to it, and return 200
● Else, return 403
 Routing:
● If 200, redirect to the /courses page
● Else, send to home page unauthenticated
/sections (teacher only)
POST /courses/:course_id/sections
Body: { “number”: “” } (optional)
User Action: teacher is adding a section to this course
Backend Action: authenticate token & create the section & associate any existing course lectures to the section
Backend Response:
● If authenticated & all creating goes well, return section information and 200 status
● If authenticated but number is taken, return 404 with error for bad section number
● Else return 403
Routing:
● If 200, show the courses page for the teacher
● If 404, indicate the error
● Else send to home page unauthenticated
GET /courses/:course_id/sections
User Action: teacher is getting all sections for a course
Backend Action: authenticate token & get all sections for course Backend Response:
● If
● If
● If
● If
/:section_id
PUT /courses/:course_id/sections/:section_id
Body: { “number”: “” } (optional)
User Action: teacher is updating the section number Backend Action: authenticate token & update the section Backend Response:
● If authenticated & all updating goes well, return section information and 200 status
● If authenticated but number is taken, return 404 with error for bad section number
no sections under this course, 204
user is not a teacher, 403
database validation error, 400
everything is correct, 200 with all section information
200, show the sections to the teacher
204, indicate that there’s no sections available to view ● Else send to home page unauthenticated
Routing:
● If
● If

 ● If student return 403
● Else return 401 Routing:
● If 200, show the courses page for the teacher
● If 404, indicate the error
● Else send to home page unauthenticated
GET /courses/:course_id/sections/:section_id
User Action: teacher wants to enter a section in one of their courses Backend Action: authenticate token & find the section & it’s lectures Backend Response:
● If authenticated & session found, return the section, namely the number and joinCode with 200
● If not found, return 404
● If student, return 403
● Else return 401
Routing:
● If 200, render the section page
● Else if 404, stay on courses page
● Else send to home page unauthenticated
/lectures/:lecture_id
GET /courses/:course_id/sections/:section_id/lectures/:lecture_id
User Action: teacher wants to view the lecture, published or not - will determine what shows up Backend Action: authenticate token, find the lecture, find the questions
Backend Response:
● If authenticated as teacher, returns the lectures with 200
● If student, return 403
● Else return 401
Routing:
● If 200, render the lectures for the section
● Else send to home page unauthorized
PUT /courses/:course_id/sections/:section_id/lectures/:lecture_id
User Action: teacher wants to publish or unpublish a lecture
Backend Action: authenticate token, update the lecture to either published or unpublished. If unpublished, unpublish all of the questions for the lecture and trigger enrollment rollups and question rollups for any that were still published
Backend Response:
● If auth and successfully updated, return 200
● If not found, return 404
● If internal error return 500
● If student 403

 ● Else 401 Routing:
● If 200 simply update the toggle appropriately and stay on the lectures page
● If 404, re-request lectures
● If 500 display error to try to publish again
● Else send to home page unauthenticated
.../questions/:question_id
PUT /courses/:course_id/lectures/:lecture_id/questions/:question_id
User Action: teacher want to (un)publish a question in the lecture
Backend Action: authenticate token, update the question in lecture. If the question is being unpublished, trigger a question rollup on the queue
Backend Response:
● If auth and successfully updated, return 200
● If not found return 404
● If internal error return 500
● If student 403
● Else 401 Routing:
● If 200, just stay on the page for the lecture
● If 404, re-request the lecture
● If 500, display error and say try again
● Else send to home page unauthorized
GET /courses/:course_id/lectures/:lecture_id/questions/:question_id
User Action: teacher wants to view a question inside a lecture
Backend Action: authenticate, find the question, and get the rollup information Backend Response:
● If authenticated and everything can be found, return the info with 200
● If something can’t be found, return 404
● If student return 403
● Else return 401
Routing:
● If 200, render the question and scoring information
● If 404, re-request the questions and go to questions page
● Else send to home page unauthorized
.../responses
GET /courses/:course_id/sections/:section_id/lectures/:lecture_id/responses
User Action: a teacher wants to view all the student’s scores (accuracy and participation) for the lecture

 GET /courses/:course_id/sections/:section_id/lectures/:lecture_id/responses/:enrollment_id
User Action: a teacher wants to view a student’s responses to the questions in the lecture
/enrollments (teacher only)
GET /courses/:course_id/enrollments
User Action: teacher is requesting roster for a given course
Backend Action: authenticate token & fetch all enrollments, teachers and students excluding self Backend Response:
● If authenticated, return the enrollments with 200
● Else, return 403 Routing:
● If 200, stay put and render all the enrollments in a list
● Else, send to home page unauthorized
DELETE /courses/:course_id/enrollments/:enrollment_id
User Action: teacher is manually removing a student or teacher from a given course Backend Action: authenticate token & delete the enrollment & associated data Backend Response:
● If authenticated, return a 200
● Else, return 403 Routing:
● If 200, stay on page & remove the element that was deleted from the list
● Else, send to home page unauthorized
PUT /courses/:course_id/enrollments/:enrollment_id
User Action: teacher is changing a student’s section
Backend Action: authenticate the token & update the section if authenticated Backend response:
● If authenticated, send enrollment data with 200 status
● Else return 403 Routing:
● If 200, update that enrollment element with the correct section in the display
● Else, send to home page unauthorized
/lectures
GET /courses/:course_id/lectures
User Action: user clicked on the lectures for the course they’re in
Backend Action: authenticate the token and find the lectures (For teachers, all of them. For students only the published lectures - should be all past ones and any live ones. Live ones should have an indication in the response for students to know to enter)
Backend Response:

 ● If authenticated, return all of the lectures with 200 status
● Else return 403 Routing:
● If 200, render all the lectures on the lectures page
○ For students, any live lectures should be indicated as such
● Else, send to home page unauthorized
POST /courses/:course_id/lectures
Body: { “title”: “”, “description”: “”, “order”: “” }
User Action: teacher is creating a lecture for this course
Backend Action: authenticate the token, create the lecture, and associate the lecture to each section
Backend Response:
● If authenticated & lecture creation valid, return 200 with lecture information
● If lecture creation isn’t valid, return 404 with errors from validation
● Else return 403
Routing:
● If 200, go to the lecture page
● Else if 404, stay on page and display error
● Else send to home page unauthorized
/:lecture_id
PUT /courses/:course_id/lectures/:lecture_id
Body: { “title”: “”, “order”: “”, “description”: “” }
User Action: teacher submits lecture form
Backend Action: authenticate the token, then update the lecture Backend Response:
● If authenticated & successful update, send 200 with the new lecture information
● If authenticated but validation issue, send 400 with errors
● Else return 403
Routing:
● If 200, go to the lecture page
● If 400, display errors on page
● Else return 403
GET /courses/:course_id/lectures/:lecture_id
User Action: user clicked on a lecture item from the lecture page
Backend Action: authenticate the token, then find the lecture and check if it’s published (only for students), then also get all the questions for that lecture (students only get published questions for published lectures)
Backend response:
● If authenticated as a teacher, return the lecture information with 200
● If authenticated as student & the lecture is published, return the lecture info with 200

 ● If authenticated as student & the lecture is not published, check if the lecture has been previously open and if so, return summary information with 200
● If authenticated as student & the lecture is not published & never has been, return 404
● Else return 403 Routing:
● If 200, render the proper lecture view depending on the role & publication status & questions publication status
● If 404, send the student or teacher back to the lectures page
● Else send to home page unauthorized
DELETE /courses/:course_id/lectures/:lecture_id
User Action: teacher is trying to delete a lecture
Backend Action: authenticate the token, then delete the lecture & all associations related Backend Response:
● If authenticated and successful deletion, send 200
● If auth but deletion failure, send 500
● Else, return 403
Routing:
● If 200, send teachers to lectures page
● If 500, display error and try again
● Else send to home page unauthorized
/questions
PUT /courses/:course_id/lectures/:lecture_id/questions
Body: { “questions”: [“question_id”, “question_id”] }
User Action: teacher is updating the order of questions in a lecture or adding a question to a lecture
Backend Action: authenticate the token, then either change the order of at least 2 of the questions or just add the question that’s not already in the lecture. Or, perform a combination of the two
Backend Response:
● If authenticated and there weren’t any issues with updating the questions, return 200
● If authenticated but there was an error, return informative errors with 404 or perhaps 500
depending on what happened
● Else return 403
Routes:
● If 200, render the lecture page
● If 404, stay on the page and render the errors
● If 500, stay on the page and give notice to try again
● Else send to home page unauthorized
POST question/:question_id/responses
User Action: student is submitting his or her response to a question

 Backend action: authenticate the token, then create a response Backend Response:
● If authenticated and created, send 200
● If authenticated but the question is closed, send a 400
● If authenticated but something failed, send 500
● Else send 401
Routing:
● If 200, stay on question
● If 400, display question closed notice and send back to lecture page
● If 500, say something went wrong and to try again
● Else send to home unauthorized
PUT question/:question_id/responses/:response_id
User Action: student is resubmitting his or her response to a question Backend action: authenticate the token, then find the response & update it Backend Response:
● If authenticated and updated, send 200
● If authenticated but the question is closed, send a 400
● If authenticated but the question is not found, send a 404
● If authenticated but something failed, send 500
● Else send 401
Routing:
● If 200, stay on question
● If 400, display question closed notice and send back to lecture page
● If 404, display a not found, send to lecture page
● If 500, say something went wrong and to try again
● Else send to home unauthorized
/questions (teacher only)
GET /courses/:course_id/questions?search=””&page=””&perPage=””
Params
● Search: query string
● Page: page number
● perPage: questions per page
User Action: teacher wants to manage the question set for their course or browse questions to add to a lecture
Backend Action: authenticate the token, then fetch all questions for the course and search the stem field if search is passed in query parameter
Backend Response:
● If authenticated as a teacher, return the questions with 200
● Else return 403
Routing:

● If 200, stay on the page and render the questions
● Else send to home page unauthorized
POST /courses/:course_id/questions
Body: { “type”: “”, “stem”: “”, “content”: {}, “answers”: {} }
User Action: teacher has filled out new question and submits form Backend Action: authenticate token, validate params and create a question Backend Response:
● If authenticated as teacher & question creates successfully, return question content with 200
● If authenticated as teacher but question validation fails, return 400 with errors
● Else return 403 Routing:
● If 200, send user back to courses
● If 400, render validation errors and keep form
● Else send to home page unauthorized
/:question_id
PUT /courses/:course_id/questions/:question_id
Body: { “stem”: “”, “content”: {}, “answers”: {} }
User Action: teacher has edited question form Backend Action: authenticate token & update question Backend response:
● If authenticated as teacher & question updates successfully, return question content with 200
● If authenticated as teacher but question validation fails, return 400 with errors
● Else return 403 Routing:
● If 200, send user back to courses
● If 400, render validation errors and keep form
● Else send to home page unauthorized
```