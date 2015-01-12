### Get all tags

```
GET /api/tags
```

##### Parameters

##### Response

'''json
[{
  "id": 1,
  "name": "Example Tag",
  "color": "0266c8"
},{
  "id": 2,
  "name": "Great Tag",
  "color": "ff8100"
}]
'''

### Create an tag

```
POST /api/tags
```

##### Request

| Field | Type| Description|
|-------|-----|------------|
| 'name' | 'string' | **required**.  The name of the tag |
| 'color' | 'string' | **required**.  The hex color code for the tag |

##### Response

```json
{
  "id": 1,
  "name": "Example Tag",
  "color": "ff8100"
}
```

### Get an tag

```
GET /api/tags/:id
```

##### Response

### Update an tag

```
PUT /api/tags/:id
```

##### Request

##### Response

### Delete an tag

```
DELETE /api/tags/:id
```

##### Response
