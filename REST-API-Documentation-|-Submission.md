### Get All The Submissions Of A User In An Assignment Of A Specific Course

***
* **URL**: `/courses/:course_num/assignments/:assignment_num/submissions/user/:email`

* **Method**:
 `GET`

* **URL Params**:  `course_num= course_num of course as stored in database ` `assignment_num= id assignment_num assignment as stored in database ` `email= user's email address`

* **Success Response**: Returns a list of JSON objects, where each JSON object contains the submission of the user in an assignment of a specific course, as stored in the database.

* **Error Response**:

    * Status: 500
    * Content: Actual error message

If unable to find any submissions in that assignment:

    * Status: 406
    * Content: {Status: 406, Message: 'lorem ipsum'}

### Get All The Submissions In An Assignment Of A Specific Course

***
* **URL**: `api/courses/:course_num/assignments/:assignment_num/submissions`

* **Method**:
 `GET`

* **URL Params**:  `course_num= course_num of course as stored in database ` `assignment_num= id assignment_num assignment as stored in database `

* **Success Response**: Returns a list of JSON objects, where each JSON object contains the submission in an assignment of a specific course, as stored in the database.

* **Error Response**:

    * Status: 500
    * Content: Actual error message

### Get The Latest Submission of a User In An Assignment Of A Specific Course

***
* **URL**: `api/courses/:course_num/assignments/:assignment_num/submissions/:email/latest`

* **Method**:
 `GET`

* **URL Params**:  `course_num= course_num of course as stored in database ` `assignment_num= id assignment_num assignment as stored in database ` `email= user's email address`

* **Success Response**: Returns a JSON object of the latest submission

* **Error Response**:

    * Status: 500
    * Content: Actual error message

### Create A Submission In An Assignment Of A Specific Course

***
* **URL**: `api/courses/:course_num/assignments/:assignment_num/submissions/create`

* **Method**:
 `POST`

* **Content-Type:**
`multipart/form-data`

* **Request:**
` <file> `

* **URL Params**:  `course_num= course_num of course as stored in database ` `assignment_num= id assignment_num assignment as stored in database `

* **Success Response**: Returns a JSON object of the new submission

* **Error Response**:

    * Status: 500
    * Content: Actual error message