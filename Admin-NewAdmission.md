# New Admission

Route used for entering new admission

**URL** : `/api/admin/new-admission`

**Method** : `POST`

**Auth Required** : YES

## Success Response

**Code** : `200 OK`

**Content example**

```json
"Successfully added"
```

## Error Response

### Condition : Not Logged In as admin.

**Code** : `401 Unauthorized`

**Content** :

```json
"Not Logged In"
```
### Condition : Server Error

**Code** : `500 Internal Server Error`

**Content** :

```json
"Request failed"
```