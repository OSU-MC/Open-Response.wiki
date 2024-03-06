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