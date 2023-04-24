# Login

Route to login as admin.

**URL** : `/api/admin/login`

**Method** : `POST`

**Auth Required** : No

**Data constraints**

```json
{
    "username": "[valid username]"
    "password": "[password in plain text]"
}
```

**Data example**

```json
{
    "username": "admin",
    "password": "password"
}
```
## Success Response

**Code** : `200 OK`

**Content example**

```json
"Login Successful"
```
Note: A session will be created for the user upon successful login.

## Error Response

### Condition : If 'username' or 'password' is wrong.

**Code** : `401 Unauthorized`

**Content** :

```json
"Wrong username or password"
```
### Condition : Server Error

**Code** : `500 Internal Server Error`

**Content** :

```json
"Request failed"
```