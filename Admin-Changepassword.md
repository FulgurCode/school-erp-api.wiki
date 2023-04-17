# Change Password

Used to change as admin password.

**URL** : `/api/admin/change-password`

**Method** : `POST`

**Auth Required** : Yes

**Data constraints**

```json
{
    "password": "[new password in plain text]"
}
```

**Data example**

```json
{
    "password": "new-password"
}
```
## Success Response

**Code** : `200 OK`

**Content example**

```json
"Password Changed"
```

## Error Response

### Condition : If not logged in as admin user.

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