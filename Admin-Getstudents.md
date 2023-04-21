# Get Students 

Route Used to get students details.

**URL** : `/api/admin/get-students`

**Method** : `GET`

**Auth Required** : YES

**Query**

`search` : To specify find student based on what 
`value` : Value that can be used to identify the student

**Example query** 

`http://localhost:9000/api/admin/get-students?search=admissionNo&&value=1`
 

## Success Response

**Code** : `200 OK`

**Content example**

```json
{
    "admissionNo": "1",
    "admissionDate": "21-04-2023",
    "applicationNo": "1",
    "name": "Amit Kumar",
    "aadhaarNo": "1234 5678 9012",
    "gender": "Male",
    "nameOfParent": "Rajesh Kumar",
    "occupationOfParent": "Businessman",
    "relationshipWithGuardian": "Father",
    "religion": "Hindu",
    "caste": "Nair",
    "category": "General",
    "dob": "15-05-2005",
    "class": "11",
    "course": "PCMB",
    "secondLanguage": "Hindi",
    "qualifyingExamDetails": {
        "nameOfBoard": "CBSE",
        "registerNo": "3456",
        "passsingTime": "March-2023"
    },
    "tcDetailsOnAdmission": {
        "number": "TC-2023-XYZ",
        "date": "20-04-2023",
        "school": "ABC High School"
    }
}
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