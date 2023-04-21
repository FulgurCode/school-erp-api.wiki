# Check Login

Route to check if logged in as admin.

**URL** : `/api/admin/checklogin`

**Method** : `GET`

**Auth Required** : No

## Success Response

### Condition : Logged In.

**Code** : `200 OK`

**Content example**

```json
true
```

### Condition :  Not Logged In.

**Code** : `200 OK`

**Content** :

```json
false
```
