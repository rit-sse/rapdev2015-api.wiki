### Accept an event

```
POST /api/invites/:id/accept
```

##### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the invite|

##### Response

```json
{}
```

### Decline an event

```
POST /api/invites/:id/decline
```
##### Parameters

| Field | Type| Description|
|-------|-----|------------|
| `id` | `number`| **Required**. The id of the invite|

##### Response

```json
{}
```