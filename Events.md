### Get all events

```
GET /api/events
```

##### Parameters

##### Response

```json
[{
  "id": 1,
  "name": "Example Event",
  "startDate": "2015-01-31",
  "endDate": "2015-02-28",
  "description": "Event description"
},
{
  "id": 2,
  "name": "Example Event",
  "startDate": "2015-01-31",
  "endDate": "2015-02-28",
  "description": "Event description"
}]
```

### Create an event

```
POST /api/events
```

##### Request

| Field | Type| Description|
|-------|-----|------------|
| `name` | `string`| **Required**. The name of the event|
| `startDate` | `datetime` | **Required**. The start date |
| `endDate` | `datetime` | **Required**. The end date |
| `description` | `string` | Description |


##### Response
```json
{
  "id": 1,
  "name": "Example Event",
  "startDate": "2015-01-31",
  "endDate": "2015-02-28",
  "description": "Event description"
}
```

### Get an event

```
GET /api/events/:id
```

##### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the event|

##### Response
```json
{
  "id": 1,
  "name": "Example Event",
  "startDate": "2015-01-31",
  "endDate": "2015-02-28",
  "description": "Event description"
}
```


### Update an event

```
PUT /api/events/:id
```

##### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the event|

##### Request

| Field | Type| Description|
|-------|-----|------------|
| `name` | `string`| **Required**. The name of the event|
| `startDate` | `datetime` | **Required**. The start date |
| `endDate` | `datetime` | **Required**. The end date |
| `description` | `string` | Description |


##### Response
```json
{
  "id": 1,
  "name": "Example Event",
  "startDate": "2015-01-31",
  "endDate": "2015-02-28",
  "description": "Event description"
}
```

### Delete an event

```
DELETE /api/events/:id
```

##### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the event|

##### Response

```json
{ }
```

### Invite someone to an event

```
POST /api/events/:id/invite
```

##### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the event|

##### Request

| Field | Type| Description|
|-------|-----|------------|
| `email` | `string`| **Required**. The email of the user you are inviting |

##### Response

```json
{ }
```

### Get event tags

```
GET /api/events/:id/tags
```

##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the event|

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

### Add a tag to an event

```
POST /api/events/:id/tags
```
##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the event|

##### Request
Array or single object of type
| Field | Type| Description|
|-------|-----|------------|
| `name` | `string`| **Required**. The name  of the tag|

##### Response

```json
{
  "id": 1,
  "name": "Example Tag",
  "color": "ff8100"
}
```

### Remove a tag to a event

```
DELETE /api/events/:id/tags/:name
```
##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the event
| `name` | `string`| **Required**. The name of tha tag url encoded |

##### Response
Status Code: 204
```json
{ }
```

### Get all reminders

```
GET /api/events/:id/reminders
```

##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the event|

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
POST /api/events/:id/reminders
```
##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the event|

##### Request
| Field | Type| Description|
|-------|-----|------------|
| `type` | `string`| **Required**. The type of reminder|
| `minutesBefore` | `number`| **Required**. The minutes before the event for the reminder|

##### Response
```json
{
  "added": true
}
```

### Delete a reminder

```
DELETE /api/events/:id/reminders
```

##### Parameters
| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the event|

##### Request
| Field | Type| Description|
|-------|-----|------------|
| `reminderId` | `number`| **Required**. The id of the reminder|

##### Response
```json
{ }
```
