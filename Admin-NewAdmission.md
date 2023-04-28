# New Admission

Route for entering new admission

**URL** : `/api/admin/new-admission`

**Method** : `POST`

**Auth Required** : YES

**Data constraints**

```json
{
  "admissionDate": "date of admission",
  "applicationNo": "application number in central admission registry", // This should be an integer
  "name": "name of student",
  "aadhaarNo": "aadhaar number of student",
  "phone": "phone number of student/parent", // This should be an integer
  "gender": "gender of student",
  "nameOfParent": "name of parent / guardian",
  "occupationOfParent": "occupation of parent / guardian",
  "relationshipWithGuardian": "Relationship of the student to the guardian",
  "addressOfGuardian": "Address of Guardian",
  "religion": "religion of student",
  "caste": "caste of student",
  "category": "category of student",
  "linguisticMinority": "minority language",
  "obc": "if student comes in any obc category", // this should be boolean value
  "dob": "date of birth of student",
  "class": "class of student", // This should be an integer
  "course": "student course",
  "secondLanguage": "second language of student",
  "status": "status of admission",
  "qualifyingExamDetails": {
    "nameOfBoard": "board name of qualifying exam",
    "registerNo": "register number of qualifying exam", // This should be an integer
    "passsingTime": "month and year of passing"
  },
  "tcDetailsOnAdmission": {
    "number": "tc number",
    "date": "tc issued date",
    "school": "tc issued school"
  }
}
```

**Data Example** 

```json
{
  "admissionDate": "21-04-2023",
  "applicationNo": 1,
  "name": "Amit Kumar",
  "aadhaarNo": "1234 5678 9012",
  "phone": 9876543210,
  "gender": "Male",
  "nameOfParent": "Rajesh Kumar",
  "occupationOfParent": "Businessman",
  "relationshipWithGuardian": "Father",
  "addressOfGuardian": "chattanchal,kasargod",
  "religion": "Hindu",
  "caste": "Nair",
  "category": "General",
  "linguisticMinority": "kannada",
  "obc": false, // this should be boolean value
  "dob": "15-05-2005",
  "class": 11,
  "course": "PCMB",
  "secondLanguage": "Hindi",
  "status": "permanent",
  "qualifyingExamDetails": {
    "nameOfBoard": "CBSE",
    "registerNo": 3456,
    "passingTime": "March-2023"
  },
  "tcDetailsOnAdmission": {
    "number": "TC-2023-XYZ",
    "date": "20-04-2023",
    "school": "ABC High School"
  }
}
```

## Success Response

**Code** : `200 OK`

**Content example**

```json
"644953a14a6a764b8d7f0a98"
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