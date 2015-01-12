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

##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Response

```json
  [{
    "name": "Projects",
    "color": "#0000FF"
  },
  {
    "name": "School",
    "color": "#00FF00"
  }]
```

### Add a tag to an todo

```
PUT /api/todos/:id/tags/add
```
##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Request
| Field | Type| Description|
|-------|-----|------------|
| `tagId` | `number`| **Required**. The id of the todo|

##### Response

```json
{
  "added": true
}
```

### Revove a tag to a todo

```
PUT /api/todos/:id/tags/remove
```
##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Request
| Field | Type| Description|
|-------|-----|------------|
| `tagId` | `number`| **Required**. The id of the todo|

##### Response

```json
{
  "removed": true
}
```

### Get all reminders

```
GET /api/todos/:id/reminders
```

##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Response

```json
  [{
    "type": "Email",
    "minutesBefore": 30
  },
  {
    "type": "Email",
    "minutesBefore": 10
  }]
```

### Create a reminder

```
POST /api/todos/:id/reminders
```
##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Request
| Field | Type| Description|
|-------|-----|------------|
| `type` | `string`| **Required**. The type of reminder|
| `minutesBefore` | `number`| **Required**. The minutes before the todo for the reminder|

##### Response
```json
{
  "added": true
}
```

### Delete a reminder

```
DELETE /api/todos/:id/reminders
```

##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the todo|

##### Response
```json
{}
```
