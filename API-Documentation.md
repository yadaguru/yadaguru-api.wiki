## Reminders
### GET

`GET /api/reminders/`

Gets all generated reminders for a specific user.

Request:
`Bearer: jwt-token-for-a-standard-user` 

Response:
```json
[{
  "dueDate": "2017-02-01",
  "reminders": [{
    "id": "1",
    "name": "Name of reminder",
    "message": "Short reminder message",
    "detail": "Detailed reminder message",
    "lateMessage": "Short late reminder message",
    "lateDetail": "Detailed late reminder message",
    "category": "Category",
    "timeframe": "14 Days",
    "createdAt": "2016-01-01 00:00:00.000+00",
    "updatedAt": "2016-01-01 00:00:00.000+00"
  }, {...}, ...]
}, {...}, ...]
```

`GET /api/reminders/school/{id}/`

Gets all reminders for a user, for a specific school.

Request:
`Bearer: jwt-token-for-a-standard-user` 

Response:
```json
[{
  "dueDate": "2017-02-01",
  "reminders": [{
    "id": "1",
    "name": "Name of reminder",
    "message": "Short reminder message",
    "detail": "Detailed reminder message",
    "lateMessage": "Short late reminder message",
    "lateDetail": "Detailed late reminder message",
    "category": "Category",
    "timeframe": "14 Days",
    "createdAt": "2016-01-01 00:00:00.000+00",
    "updatedAt": "2016-01-01 00:00:00.000+00"
  }, {...}, ...]
}, {...}, ...]
```

`GET /api/reminders/{id}/`

Gets a single reminder for a user.

Request:
`Bearer: jwt-token-for-a-standard-user` 

Response:
```json
[{
  "id": "1",
  "dueDate": "2017-02-01",
  "timeframe": "14 Days",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short late reminder message",
  "lateDetail": "Detailed late reminder message",
  "category": "Category",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

## Schools
### GET

`GET /api/schools/`

Gets all of the logged in user's schools.

Request:
`Bearer: jwt-token-for-a-standard-user` 

Response - an array of all school objects:
```json
[{
  "id": "1",
  "userId": "1",
  "name": "Name of School",
  "dueDate": "2017-02-01",
  "isActive": "true",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}, {...}, ...]
```

`GET /api/schools/{id}/`

Gets one of the logged in user's schools.

Request:
`Bearer: jwt-token-for-a-standard-user` 

Response - an array containing the school object:
```json
[{
  "id": "1",
  "userId": "1",
  "name": "Name of School",
  "dueDate": "2017-02-01",
  "isActive": "true",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### POST

`POST /api/schools`

Request:
`Bearer: jwt-token-for-a-standard-user` 

data:
```json
{
  "name": "Name of School",
  "dueDate": "2017-02-01",
  "isActive": "true"
}
```

Response data - an array containing the new school object:
```json
[{
  "id" : "1",
  "userId" : "1",
  "name": "Name of School",
  "dueDate": "2017-02-01",
  "isActive": "true",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### PUT

`PUT /api/schools/{school_id}`

Updates a school for the logged in user.

Request:
`Bearer: jwt-token-for-a-standard-user` 

data:
```json
{
  "name": "Name of School",
  "dueDate": "2017-02-01",
  "isActive": "false"
}
```

Response data - an array containing the updated school object:
```json
[{
  "id" : "1",
  "userId" : "1",
  "name": "Name of School",
  "dueDate": "2017-02-01",
  "isActive": "false",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### DELETE

`DELETE /api/schools/{id}/`

Deletes a school for the logged in user.

Request:
`Bearer: jwt-token-for-a-standard-user` 

Response data - an array containing an object with the deleted school ID:
```json
[{"deletedId": "1"}]
```

## Users

### POST

`POST /api/users/`

Begins the login process for a user. Will create a new user if the supplied phone number does not exist.

This will also generate a confirmation code for the next step of the login process. In development, this code
will be logged to the server's console. In production, this will sent to the user's phone via SMS.

Request data:
```json
{
  "phoneNumber": "1234567890"
}
```

Response data (the new user ID):
```json
{
  "userId" : "1",
}
```

### PUT

`PUT /api/users/{id}/`

There are two modes for `PUT` requests on the users resource. If sending with a `confirmCode`, all other fileds will be
ignored, and this will be considered step 2 in the login process. If `confirmCode` is not included, it is considered to 
be an update of user data. For the latter mode, a valid JWT for the user is required.

_Login Process Mode_

Submits confirmation code.

Request data:
```json
{
  "confirmCode": "123456",
}
```

Response data - a valid JWT if the confirm code matches and has not expired (confirm codes expire after 1 minute).
```json
{
 "token": "a-jwt-containing-users-id-and-role"
}

_User Update Mode_

Updates user information.

Request:
`Bearer: jwt-token-for-a-standard-user` 

data:
```json
{
  "sponsorCode": "123456"
}
```

Response data - the updated user object
```json
{
    "userId": "1",
    "phoneNumber": "1234567890",
    "sponsorCode": "123456",
    "createdAt": "2016-01-01 00:00:00.000+00",
    "updatedAt": "2016-01-01 00:00:00.000+00"
}
```

### DELETE

`DELETE /api/users/{id}/`

Deletes a user.

Request:
`Bearer: jwt-token-for-a-standard-user` 

Response data - an array containing an object with the deleted school ID:
```json
[{"deletedId": "1"}]
```

##Content Items

### Get
`/api/content_items/{item_name}/`

Gets a specific content item.

(note: no access token required for this route)

Response data:
```json
[{
  "id": "1",
  "name": "content-item-name",
  "content": "Content item content",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

`/api/content_items/`

Gets all content items.

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data:
```json
[{
  "id": "1",
  "name": "content-item-name",
  "content": "Content item content",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}, {...}, ...]
```


### POST

`/api/content_items/`

Creates a new content item.

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
    "name": "content-item-name",
    "content": "Content item content"
}
```

Response data - the new content item.
```json
[{
  "id": "1",
  "name": "content-item-name",
  "content": "Content item content",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### PUT

`/api/content_items/{id}`

Updates a content item.

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
    "name": "content-item-name",
    "content": "Content item content"
}
```

Response data - the updated content item.
```json
[{
  "id": "1",
  "name": "content-item-name",
  "content": "Content item content",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### DELETE

`/api/content_items/{id}`

Deletes a content item.

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - the deleted content item id.
```json
[{
  "deletedId": "1"
}]
```

## Base Reminders

### GET

`GET /api/base_reminders/`

Gets all base reminders

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - an array of all base reminders:
```json
[{
  "id": "1",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframeIds": ["1", "2"],
  "categoryId": "1",  
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}, {...}, ...]
```

`GET /api/base_reminders/{id}`

Gets one base reminder

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - an array of a single base reminder:
```json
[{
  "id": "1",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframeIds": ["1", "2"],
  "categoryId": "1",  
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### POST

`POST /api/base_reminders/`

Creates a new base reminder.

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframeIds": ["1", "2"],
  "categoryId": "1"
}
```

Response data - the new base reminder:
```json
[{
  "id": "1",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframeIds": ["1", "2"],
  "categoryId": "1",  
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### PUT

`PUT /api/base_reminders/{id}`

Updates a single base reminder

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframeIds": ["1", "2"],
  "categoryId": "1"
}
```

Response data - the updated base reminder:
```json
[{
  "id": "1",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframeIds": ["1", "2"],
  "categoryId": "1",  
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### DELETE

`DELETE /api/base_reminders/{id}/`

Deletes a single base reminder

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - the deleted base reminder id.
```json
[{
  "deletedId": "1"
}]
```

## Categories

### GET

`GET /api/categories/`

Gets all categories

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - an array of all categories:
```json
[{
  "id": "1",
  "name": "Name of category",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}, {...}, ...]
```

`GET /api/categories/{id}`

Gets one category

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - an array of a single category:
```json
[{
  "id": "1",
  "name": "Name of category",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### POST

`POST /api/categories/`

Creates a new category.

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
  "name": "Name of category",
}
```

Response data - the new category:
```json
[{
  "id": "1",
  "name": "Name of category",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### PUT

`PUT /api/categories/{id}`

Updates a single category

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
  "name": "Name of category",
}
```

Response data - the updated category:
```json
[{
  "id": "1",
  "name": "Name of category",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### DELETE

`DELETE /api/categories/{id}/`

Deletes a single category

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - the deleted category id.
```json
[{
  "deletedId": "1"
}]
```

## Timeframes

### GET

`GET /api/timeframes/`

Gets all timeframes

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - an array of all timeframes:
```json
[{
  "id": "1",
  "name": "Name",
  "type": "(will be 'now', 'absolute', or 'relative')",
  "formula": "A date (2017-01-01), a number (30), or an empty string"
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}, {...}, ...]
```

`GET /api/timeframes/{id}`

Gets one timeframe

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - an array of a single timeframe:
```json
[{
  "id": "1",
  "name": "Name",
  "type": "(will be 'now', 'absolute', or 'relative')",
  "formula": "A date (2017-01-01), a number (30), or an empty string"
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### POST

`POST /api/timeframes/`

Creates a new timeframe.

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
  "name": "Name",
  "type": "(will be 'now', 'absolute', or 'relative')",
  "formula": "A date (2017-01-01), a number (30), or an empty string"
}
```

Response data - the new timeframe:
```json
[{
  "id": "1",
  "name": "Name",
  "type": "(will be 'now', 'absolute', or 'relative')",
  "formula": "A date (2017-01-01), a number (30), or an empty string"
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### PUT

`PUT /api/timeframes/{id}`

Updates a single timeframe

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
  "name": "Name",
  "type": "(will be 'now', 'absolute', or 'relative')",
  "formula": "A date (2017-01-01), a number (30), or an empty string"
}
```

Response data - the updated timeframe:
```json
[{
  "id": "1",
  "name": "Name",
  "type": "(will be 'now', 'absolute', or 'relative')",
  "formula": "A date (2017-01-01), a number (30), or an empty string"
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### DELETE

`DELETE /api/timeframes/{id}/`

Deletes a single timeframe

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - the deleted timeframe id.
```json
[{
  "deletedId": "1"
}]
```

## Tests

### GET

`GET /api/tests/`

Gets all tests

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - an array of all tests:
```json
[{
  "id": "1",
  "type": "SAT",
  "message": "A message",
  "detail": "Some details"
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}, {...}, ...]
```

`GET /api/tests/{id}`

Gets one test

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - an array of a single test:
```json
[{
  "id": "1",
  "type": "SAT",
  "message": "A message",
  "detail": "Some details"
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### POST

`POST /api/tests/`

Creates a new test.

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
  "type": "SAT",
  "message": "A message",
  "detail": "Some details"
}
```

Response data - the new test:
```json
[{
  "id": "1",
  "type": "SAT",
  "message": "A message",
  "detail": "Some details"
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### PUT

`PUT /api/tests/{id}`

Updates a single test

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
  "type": "SAT",
  "message": "A message",
  "detail": "Some details"
}
```

Response data - the updated test:
```json
[{
  "id": "1",
  "type": "SAT",
  "message": "A message",
  "detail": "Some details"
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### DELETE

`DELETE /api/tests/{id}/`

Deletes a single test

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - the deleted test id.
```json
[{
  "deletedId": "1"
}]
```

## Test Dates

### GET

`GET /api/test dates_dates/`

Gets all test dates

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - an array of all test dates:
```json
[{
  "id": "1",
  "testId": "1",
  "registrationDate": "2017-01-01",
  "adminDate": "2017-01-01",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}, {...}, ...]
```

`GET /api/test dates_dates/{id}`

Gets one test dates

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - an array of a single test dates:
```json
[{
  "id": "1",
  "testId": "1",
  "registrationDate": "2017-01-01",
  "adminDate": "2017-01-01",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### POST

`POST /api/test dates_dates/`

Creates a new test dates.

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
  "testId": "1",
  "registrationDate": "2017-01-01",
  "adminDate": "2017-01-01",
}
```

Response data - the new test dates:
```json
[{
  "id": "1",
  "testId": "1",
  "registrationDate": "2017-01-01",
  "adminDate": "2017-01-01",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### PUT

`PUT /api/test dates_dates/{id}`

Updates a single test dates

Request:
`Bearer: jwt-token-for-an-admin-user` 

data:
```json
{
  "testId": "1",
  "registrationDate": "2017-01-01",
  "adminDate": "2017-01-01",
}
```

Response data - the updated test dates:
```json
[{
  "id": "1",
  "testId": "1",
  "registrationDate": "2017-01-01",
  "adminDate": "2017-01-01",
  "createdAt": "2016-01-01 00:00:00.000+00",
  "updatedAt": "2016-01-01 00:00:00.000+00"
}]
```

### DELETE

`DELETE /api/test dates_dates/{id}/`

Deletes a single test dates

Request:
`Bearer: jwt-token-for-an-admin-user` 

Response data - the deleted test dates id.
```json
[{
  "deletedId": "1"
}]
```

