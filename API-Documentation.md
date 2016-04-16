## Reminders
### GET

`GET /api/reminders`

Gets all generated reminders for a specific user.

The user is identified based on the security token.

_Role access: user_

Response:
```json
[{
  "timeframe": "Named timeframe (e.g. 'To Do Immediately', 'By 2/1/2017'",
  "due_date": "2017-02-01 (a hard date, needed for sorting)",
  "reminders": [{
    "id": "1",
    "name": "Name of reminder",
    "message": "Short reminder message",
    "detail": "Detailed reminder message",
    "lateMessage": "Short late reminder message",
    "lateDetail": "Detailed late reminder message"
  }]
}]
```

`GET /api/reminders/schools/{school_id}/`

Gets all reminders for a user, for a specific school.

_Role access: user_

Response:
```json
[{"school": "School name",
  "due_date": "2017-02-01",
  "reminder_groups": [{
    "timeframe": "Named timeframe (e.g. 'To Do Immediately', 'By 2/1/2017'",
    "due_date": "2017-02-01 (a hard date, needed for sorting)",
    "reminders": [{
      "id": "1",
      "name": "Name of reminder",
      "message": "Short reminder message",
      "detail": "Detailed reminder message",
      "lateMessage": "Short late reminder message",
      "lateDetail": "Detailed late reminder message"
    }]
  }]
}]
```

`GET /api/reminders/{reminder_id}/`

Gets a single reminder for a user.

_Role access: user_

Response:
```json
[{
  "id": "1",
  "timeframe": "Named timeframe (e.g. 'To Do Immediately', 'By 2/1/2017'",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short late reminder message",
  "lateDetail": "Detailed late reminder message"
}]
```

## Schools
### GET

`GET /api/schools`

Gets all of the logged in user's schools.

_Role access: user_

Response - an array of all school objects:
```json
[{
  "id": "1",
  "userId": "1",
  "name": "Name of School",
  "dueDate": "2017-02-01",
  "isActive": "true"
}]
```
### POST

`POST /api/schools`

_Role access: user_

Adds a school for the logged in user.

Request data:
```json
{
  "name": "Name of School",
  "dueDate": "2017-02-01",
  "isActive": "true"
}
```

Response data - an array of school objects:
```json
[{
  "id" : "1",
  "userId" : "1",
  "name": "Name of School",
  "dueDate": "2017-02-01",
  "isActive": "true"
}]
```

### PUT

`PUT /api/schools/{school_id}`

Updates a school for the logged in user.

_Role access: user_

Request data:
```json
{
  "name": "Name of School",
  "dueDate": "2017-02-01",
  "isActive": "false"
}
```

`PUT /api/schools/`

Updates all schools for the logged in user.

Request data:
```json
{
  "schools" : [{
      "id" : "1",
      "name": "Name of School",
      "dueDate": "2017-02-01",
      "isActive": "false"
    },
    {
      "..."
    }]
}
```

### DELETE

`DELETE /api/schools/{school_id}`

Deletes a school for the logged in user.

_Role access: user_

## Users

### POST

`POST /api/users/`

_Role access: user_

Creates a new user. Returns the new user's ID. Only the phone number is needed for this request. This will generate a confirm code which is sent to the user's phone number.

Request data:
```json
{
  "phone_number": "1234567890"
}
```

Response data (the new user ID):
```json
{
  "id" : "1",
  "phone_number" : "1234567890"
}
```

### PUT

_Role access: user_

`PUT /api/users/{user_id}`

Updates a user.

Request data:
```json
{
  "phone_number": "1234567890",
  "confirm_code": "123456",
  "personal_code": "123456",
  "sponsor_code": "123456"
}
```

*NOTE:* submitting this request with no data will generate a new confirm code, which is sent to the user's phone number.

### DELETE

`DELETE /api/users/{user_id}`

_Role access: user_

Deletes a user.

##Content Items

### Get
`/api/content-items/{item_name}/`

Gets a specific content item.

Response data:
```json
{
  "id": "1",
  "name": "content-item-name",
  "content": "Content item content"
}
```

## Base Reminders

### GET

`GET /api/base_reminders/`

Gets all base reminders

_Role access: admin_

Response data - an array of all base reminders:
```json
[{
  "id": "1",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframes": ["30", "60 (an array of timeframe ids"],
  "category": "The category id for the reminder",  
}]
```

`GET /api/base_reminders/{id}`

Gets one base reminder

_Role access: admin_

Response data - an array of a single base reminder:
```json
[{
  "id": "1",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframes": ["30", "60 (an array of timeframe ids"],
  "category": "The category id for the reminder",  
}]
```

### POST

`POST /api/base_reminders`

Creates a new base reminder.

_Role access: admin_

Request data:
```json
{
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframes": ["30", "60 (an array of timeframe ids"],
  "category": "The category id for the reminder",  
}
```

Response data - an array of all base reminders:
```json
[{
  "id": "1",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframes": ["30", "60 (an array of timeframe ids"],
  "category": "The category id for the reminder",  
}]
```

### PUT

`PUT /api/base_reminders/{id}`

Updates a single base reminder

_Role access: admin_

Request data:
```json
{
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframes": ["30", "60 (an array of timeframe ids"],
  "category": "The category id for the reminder",  
}
```

Response data - an array of all base reminders:
```json
[{
  "id": "1",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframes": ["30", "60 (an array of timeframe ids"],
  "category": "The category id for the reminder",  
}]
```

### DELETE

`DELETE /api/base_reminders/{id}`

Deletes a single base reminder

Response data - an array of all base reminders:

Response data - an array of all base reminders:
```json
[{
  "id": "1",
  "name": "Name of reminder",
  "message": "Short reminder message",
  "detail": "Detailed reminder message",
  "lateMessage": "Short overdue reminder message",
  "lateDetail": "Short overdue reminder detail",
  "timeframes": ["30", "60 (an array of timeframe ids"],
  "category": "The category id for the reminder",  
}]
```

## Categories

### GET

`GET /api/categories/`

Gets all categories

_Role access: admin_

Response data - an array of all categories:
```json
[{
  "id": "1",
  "name": "Category"
}]
```

`GET /api/categories/{id}`

Gets one category

_Role access: admin_

Response data - an array of a single category:
```json
[{
  "id": "1",
  "name": "Category"
}]
```

### POST

`POST /api/categories`

Creates a new category.

_Role access: admin_

Request data:
```json
{
  "name": "Category"
}
```

Response data - an array of all categories:
```json
[{
  "id": "1",
  "name": "Category"
}]
```

### PUT

`PUT /api/categories/{id}`

Updates a single category

_Role access: admin_

Request data:
```json
{
  "name": "Category"
}
```

Response data - an array of all categories:
```json
[{
  "id": "1",
  "name": "Category"
}]
```

### DELETE

`DELETE /api/categories/{id}`

Deletes a single category

Response data - an array of all categories:
```json
[{
  "id": "1",
  "name": "Category"
}]
```

## Timeframes

### GET

`GET /api/timeframes/`

Gets all timeframes

_Role access: admin_

Response data - an array of all timeframes:
```json
[{
  "id": "1",
  "name": "30 Days Before",
  "type": "relative",
  "formula": "30"
}]
```

`GET /api/timeframes/{id}`

Gets one timeframe

_Role access: admin_

Response data - an array of a single timeframe:
```json
[{
  "id": "1",
  "name": "30 Days Before",
  "type": "relative",
  "formula": "30"
}]
```

### POST

`POST /api/timeframes`

Creates a new timeframe.

_Role access: admin_

Request data:
```json
{
  "name": "30 Days Before",
  "type": "relative",
  "formula": "30"
}
```

Response data - an array of all timeframes:
```json
[{
  "id": "1",
  "name": "30 Days Before",
  "type": "relative",
  "formula": "30"
}]
```

### PUT

`PUT /api/timeframes/{id}`

Updates a single timeframe

_Role access: admin_

Request data:
```json
{
  "name": "30 Days Before",
  "type": "relative",
  "formula": "30"
}
```

Response data - an array of all timeframes:
```json
[{
  "id": "1",
  "name": "30 Days Before",
  "type": "relative",
  "formula": "30"
}]
```

### DELETE

`DELETE /api/timeframes/{id}`

Deletes a single timeframe

Response data - an array of all timeframes:
```json
[{
  "id": "1",
  "name": "30 Days Before",
  "type": "relative",
  "formula": "30"
}]
```

## Tests

### GET

`GET /api/tests/`

Gets all tests

_Role access: admin_

Response data - an array of all tests:
```json
[{
  "id": "1",
  "type": "SAT",
  "message": "Test message",
  "detail": "Test detail"
}]
```

`GET /api/tests/{id}`

Gets one test

_Role access: admin_

Response data - an array of a single test:
```json
[{
  "id": "1",
  "type": "SAT",
  "message": "Test message",
  "detail": "Test detail"
}]
```

### POST

`POST /api/tests/`

Creates a new test.

_Role access: admin_

Request data:
```json
{
  "type": "SAT",
  "message": "Test message",
  "detail": "Test detail"
}
```

Response data - an array of all tests:
```json
[{
  "id": "1",
  "type": "SAT",
  "message": "Test message",
  "detail": "Test detail"
}]
```

### PUT

`PUT /api/tests/{id}`

Updates a single test

_Role access: admin_

Request data:
```json
{
  "test": "testID",
  "message": "Test message",
  "detail": "Test detail"
}
```

Response data - an array of all tests:
```json
[{
  "id": "1",
  "type": "SAT",
  "message": "Test message",
  "test_date": "2016-01-01"
}]
```

### DELETE

`DELETE /api/tests/{id}`

Deletes a single test

Response data - an array of all tests:
```json
[{
  "id": "1",
  "type": "SAT",
  "message": "Test message",
  "detail": "Test detail"
}]
```

## Test Dates

### GET

`GET /api/test-dates/`

Gets all test dates

_Role access: admin_

Response data - an array of all test dates:
```json
[{
  "id": "1",
  "test": "test ID",
  "registrationDate": "2016-01-01",
  "adminDate": "2016-01-01"
}]
```

`GET /api/test-dates/{id}`

Gets one test

_Role access: admin_

Response data - an array of a single test:
```json
[{
  "id": "1",
  "test": "test ID",
  "registrationDate": "2016-01-01",
  "adminDate": "2016-01-01"
}]
```

### POST

`POST /api/test-dates/`

Creates a new test.

_Role access: admin_

Request data:
```json
{
  "test": "test ID",
  "registrationDate": "2016-01-01",
  "adminDate": "2016-01-01"
}
```

Response data - an array of all test dates:
```json
[{
  "id": "1",
  "test": "test ID",
  "registrationDate": "2016-01-01",
  "adminDate": "2016-01-01"
}]
```

### PUT

`PUT /api/test-dates/{id}`

Updates a single test

_Role access: admin_

Request data:
```json
{
  "test": "testID",
  "registrationDate": "2016-01-01",
  "adminDate": "2016-01-01"
}
```

Response data - an array of all test dates:
```json
[{
  "id": "1",
  "test": "test ID",
  "registrationDate": "2016-01-01",
  "test_date": "2016-01-01"
}]
```

### DELETE

`DELETE /api/test-dates/{id}`

Deletes a single test

Response data - an array of all test dates:
```json
[{
  "id": "1",
  "test": "test ID",
  "registrationDate": "2016-01-01",
  "adminDate": "2016-01-01"
}]
```
