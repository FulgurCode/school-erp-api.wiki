# New Admission

Route used for entering new admission

**URL** : `/api/admin/new-admission`

**Method** : `POST`

**Auth Required** : YES

**Data constraints**

```json
{
  "admissionDate": "[ date of admission ]",
  "applicationNo": "[ application number in central admission registry ]",
  "name": "[ name of student ]",
  "aadhaarNo": "[ aadhaar number of student ]",
  "gender": "[ gender of student ]",
  "nameOfParent": "[ name of parent / guardian ]",
  "occupationOfParent": "[ occupation of parent / guardian ]",
  "relationshipWithGuardian": "[ Relationship of the student to the guardian ]",
  "religion": "[ religion of student ]",
  "caste": "[ caste of student ]",
  "dob": "[ date of birth of student ]",
  "class": "[ class of student ]",
  "course": "[ student course ]",
  "secondLanguage": "[ second language of student ]",
  "qualifyingExamDetails": {
    "nameOfBoard": "[ board name of qualifying exam ]",
    "registerNo": "[ register number of qualifying exam ]",
    "passsingTime": "[ month and year of passing ]"
  },
  "tcDetailsOnAdmission": {
    "number": "[ tc number ]",
    "date": "[ tc issued date ]",
    "school": "[ tc issued school ]"
  }
}

```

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