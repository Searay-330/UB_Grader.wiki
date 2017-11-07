### Get All The Submissions Of A User In An Assignment Of A Specific Course

***
* **URL**: `/courses/:course_num/assignments/:assignment_num/submissions/user/:email`

* **Method**:
 `GET`

* **URL Params**:  
    * `course_num = course_num of course as stored in database ` 
    * `assignment_num = id assignment_num assignment as stored in database ` 
    * `email = user's email address`

* **Success Response**:

    * Status: 200
    * Message: 'Submissions sent successfully'
    * Content: list of JSON objects, where each JSON object contains the submission of the user in an assignment 
               of a specific course, as stored in the database.

* **Error Response**:

    * Status: 500
    * Message: 'Internal Server Error'
    * Content: Actual error message

If unable to find any submissions of that user in the assignment:

    * Status: 404
    * Message: 'No submissions from this user at the moment'
    * Content: null

### Get All The Submissions All The Users In An Assignment Of A Specific Course

***
* **URL**: `api/courses/:course_num/assignments/:assignment_num/submissions`

* **Method**:
 `GET`

* **URL Params**:  
    * `course_num = course_num of course as stored in database `
    * `assignment_num = id assignment_num assignment as stored in database `

* **Success Response**:

    * Status: 200
    * Message: 'Submissions sent successfully'
    * Content: list of JSON objects, where each JSON object contains the submission of the user in an assignment 
               of a specific course, as stored in the database.

* **Error Response**:

    * Status: 500
    * Message: 'Internal Server Error'
    * Content: Actual error message

If unable to find any submission for the assignment:

    * Status: 404
    * Message: 'No submissions from this user at the moment'
    * Content: null

### Get The Latest Submission of a User In An Assignment Of A Specific Course

***
* **URL**: `api/courses/:course_num/assignments/:assignment_num/submissions/:email/latest`

* **Method**:
 `GET`

* **URL Params**:
    * `course_num= course_num of course as stored in database `
    * `assignment_num= id assignment_num assignment as stored in database `
    * `email= user's email address`

* **Success Response**:

    * Status: 200
    * Message: 'Submission sent successfully'
    * Content: Returns a JSON object of the latest submission

* **Error Response**:

    * Status: 500
    * Message: 'Internal Server Error'
    * Content: Actual error message

If unable to find any submissions of that user in the assignment:

    * Status: 404
    * Message: 'No submissions from this user at the moment'
    * Content: null

### Get The Latest Submission Of All Users In An Assignment Of A Specific Course

***
* **URL**: `/courses/:course_num/assignments/:assignment_num/submissions/latest`

* **Method**:
 `GET`

* **URL Params**:
    * `course_num= course_num of course as stored in database `
    * `assignment_num= id assignment_num assignment as stored in database `

* **Success Response**:

    * Status: 200
    * Message: 'Submissions sent successfully'
    * Content: list of JSON objects, where each JSON object contains the submission of the user in an assignment 
               of a specific course, as stored in the database

* **Error Response**:

    * Status: 500
    * Message: 'Internal Server Error'
    * Content: Actual error message

If unable to find any submissions the assignment:

    * Status: 404
    * Message: '"No submissions at the moment'
    * Content: null

### Get The Latest Submission Of All Users In All Assignments Of A Specific Course

***
* **URL**: `/courses/:course_num/submissions/latest`

* **Method**:
 `GET`

* **URL Params**:
    * `course_num= course_num of course as stored in database`

* **Success Response**:

    * Status: 200
    * Message: 'Submissions sent successfully'
    * Content: list of JSON objects, where each JSON object contains the submission of the user in an assignment 
               of a specific course, as stored in the database

* **Error Response**:

    * Status: 500
    * Message: 'Internal Server Error'
    * Content: Actual error message

If unable to find any submissions:

    * Status: 404
    * Message: 'No submissions at the moment'
    * Content: null

### Get The Latest Submission Of A User In All Assignments Of A Specific Course

***
* **URL**: `/courses/:course_num/submissions/:email/latest`

* **Method**:
 `GET`

* **URL Params**:
    * `course_num= course_num of course as stored in database`

* **Success Response**:

    * Status: 200
    * Message: 'Submissions sent successfully'
    * Content: list of JSON objects, where each JSON object contains the submission of the user in an assignment 
               of a specific course, as stored in the database

* **Error Response**:

    * Status: 500
    * Message: 'Internal Server Error'
    * Content: Actual error message

If unable to find any submissions:

    * Status: 404
    * Message: 'No submissions from this user at the moment'
    * Content: null

### Create A Submission In An Assignment Of A Specific Course

***
* **URL**: `api/courses/:course_num/assignments/:assignment_num/submissions/create`

* **Method**:
 `POST`

* **Request:**
` <file> `

* **URL Params**:
    * `course_num= course_num of course as stored in database `
    * `assignment_num= id assignment_num assignment as stored in database `

* **Success Response**: 
    * Status: 200
    * Message: Submission created successfully
    * Content: Returns a JSON object of the new submission

* **Error Response**:

    * Status: 500
    * Message: Internal Server Error
    * Content: Actual error message