# Import Students

Route for importing students using csv file.

**URL** : `/api/admin/import-students`

**Method** : `POST`

**Auth Required** : YES

**Data constraints**

- The file must be in CSV format.

**Data example**

- The file should be included as part of a `multipart/form-data` request.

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