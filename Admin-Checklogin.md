# Check Login

Used to check if logged in as admin.

**URL** : `/api/admin/checklogin`

**Method** : `GET`

**Auth Required** : No

## Success Response

**Code** : `200 OK`

**Content example**

```json
true
```

## Error Response

### Condition : If not logged in.

**Code** : `401 Unauthorized`

**Content** :

```json
false
```
