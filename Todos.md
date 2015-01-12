### Get all todos

```
GET /api/todos
```

##### Parameters

##### Response

```json
  [{
    "id": 1,
    "name": "Example Todo",
    "dueDate": "2015-12-31",
    "completed": true,
    "lapseTime": 30,
    "parentId": 2
  },
  {
    "id": 2,
    "name": "Example Parent Todo",
    "dueDate": "2015-12-31",
    "completed": true,
    "lapseTime": 30,
    "parentId": 0
  }]
```

### Create an todo

```
POST /api/todos
```

##### Request

| Field | Type| Description|
|-------|-----|------------|
| `name` | `string`| **Required**. The name of the todo|
| `dueDate` | `date` | The due date |
| `time` | `number` | The length of time it will take in minutes|

##### Response

```json
  {
    "id": 1,
    "name": "Example Todo",
    "dueDate": "2015-12-31",
    "completed": false,
    "lapseTime": 30,
    "parentId": 0
  }
```

### Get an todo

```
GET /api/todos/:id
```

#### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Response

```json
  {
    "id": 1,
    "name": "Example Todo",
    "dueDate": "2015-12-31",
    "completed": true,
    "lapseTime": 30,
    "parentId": 2
  }
```

### Update an todo

```
PUT /api/todos/:id
```

### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Request

| Field | Type| Description|
|-------|-----|------------|
| `name` | `string`| **Required**. The name of the todo|
| `dueDate` | `date` | The due date |
| `time` | `number` | The length of time it will take in minutes|

##### Response

```json
  {
    "id": 1,
    "name": "Example Todo",
    "dueDate": "2015-12-31",
    "completed": false,
    "lapseTime": 30,
    "parentId": 0
  }
```

### Delete an todo

```
DELETE /api/todos/:id
```

##### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Response

```json
{ }
```

### Complete a todo

```
PUT /api/todos/:id/complete
```
##### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Response
```json
  {
    "id": 1,
    "name": "Example Todo",
    "dueDate": "2015-12-31",
    "completed": true,
    "lapseTime": 30,
    "parentId": 0
  }
```

### Reopen a todo

```
PUT /api/todos/:id/reopen
```

##### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Response
```json
  {
    "id": 1,
    "name": "Example Todo",
    "dueDate": "2015-12-31",
    "completed": false,
    "lapseTime": 30,
    "parentId": 0
  }

### Get all subtasks

```
GET /api/todos/:id/subtasks
```

##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Response

```json
  [{
    "id": 1,
    "name": "Example Todo",
    "dueDate": "2015-12-31",
    "completed": true,
    "lapseTime": 30,
    "parentId": 3
  },
  {
    "id": 2,
    "name": "Example Todo",
    "dueDate": "2015-12-31",
    "completed": true,
    "lapseTime": 30,
    "parentId": 3
  }]
```

### Create a subtask

```
POST /api/todos/:id/subtasks
```

##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Request

| Field | Type| Description|
|-------|-----|------------|
| `name` | `string`| **Required**. The name of the todo|
| `dueDate` | `date` | The due date |
| `time` | `number` | The length of time it will take in minutes|

##### Response

```json
  {
    "id": 2,
    "name": "Example Todo",
    "dueDate": "2015-12-31",
    "completed": false,
    "lapseTime": 30,
    "parentId": 1
  }
```

### Get todo tags

```
GET /api/todos/:id/tags
```

##### Response

### Add tags to an todo

```
PUT /api/todos/:id/tags
```

##### Request

##### Response

### Delete tags

```
DELETE /api/todos/:id/tags
```

##### Response

### Get all reminders

```
GET /api/todos/:id/reminders
```

##### Response

### Create a reminder

```
POST /api/todos/:id/reminders
```

##### Request

##### Response

### Delete a reminder

```
DELETE /api/todos/:id/reminders
```

##### Response

