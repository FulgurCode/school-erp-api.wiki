# Check Login

Used to check if logged in as admin.

**URL** : `/api/admin/checklogin`

**Method** : `GET`

**Auth Required** : No

## Success Response

### Condition : logged in.

**Code** : `200 OK`

**Content example**

```json
true
```

### Condition :  not logged in.

**Code** : `200 OK`

**Content** :

```json
false
```
