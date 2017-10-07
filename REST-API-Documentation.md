### Google OAuth Login

***
* **URL**: `/api/auth/google`

* **Method**:
 `GET`

* **URL Params**: None

* **Success Response**: If authenticated by Google OAuth, redirects to `/courses`.

* **Error Response**: Not applicable.



### Log User Out

***
* **URL**: `/api/logout`

* **Method**:
 `GET`

* **URL Params**: None

* **Success Response**: Redirects user back to homepage.

* **Error Response**: Not applicable.



### Determine Which User Is Logged In

***
* **URL**: `/api/current_user`

* **Method**:
 `GET`

* **URL Params**: None

* **Success Response**: Sends back a JSON of the user's information as stored in the database.

* **Error Response**: Not applicable. Will not return anything if no one is logged in.


### Create A New Course

***
* **URL**: `/api/courses/create`

* **Method**:
 `POST`

* **Request Format (should be part of req.body as a JSON)**:
<pre>
{
        course_num: string  
        display_name: string    
        semester: string
}
</pre>

Example of what the 3 fields of req.body should contain:
<pre>
{
        course_num: "cse331-f17",
        display_name: "CSE 331: Introduction to Algorithm Design",    
        semester: "Fall 17"
}
</pre>

* **URL Params**: None

* **Success Response**: Returns a JSON object of the new course

* **Error Response**:

    * Status: 500
    * Content: Actual error message

### Enroll A Single User To A Course

***
* **URL**: `/api/courses/:course_num/enroll`

* **Method**:
 `POST`

* **Request Format (User to be enrolled's email and course role should be part of req.body, all lower case)**:
<pre>
{
       student_email: string      
       course_num: string  
}
</pre>

Example of an appropriate request:
<pre>
{
       student_email: 'studentone.442@gmail.com' 
       course_role: 'student'
}
</pre>

* **URL Params**: course_num=course_num as stored in database

* **Success Response**: {Status: 200, Message: 'lorem ipsum'}

* **Error Response**:
If internal server/database error:

    * Status: 500
    * Content: Actual error message

If unable to find user/or course:

    * Status: 404
    * Content: {Status: 404, Message: 'lorem ipsum'}

### Enroll A Single User To A Section In A Course

***
* **URL**: `/api/courses/:course_num/:section_name/enroll`

* **Method**:
 `POST`

* **Request Format (User to be enrolled's email should be part of req.body)**:
<pre>
{
       student_email: string      
}
</pre>

Example of an appropriate request:
<pre>
{
       student_email: 'studentone.442@gmail.com' 
}
</pre>

* **URL Params**: course_num=course_num as stored in database, section_name=section_name as stored in database

* **Success Response**: {Status: 200, Message: 'lorem ipsum'}

* **Error Response**:
If internal server/database error:

    * Status: 500
    * Content: Actual error message

If unable to find user/or course:

    * Status: 404
    * Content: {Status: 404, Message: 'lorem ipsum'}

If user is not enrolled in course:

    * Status: 406
    * Content: {Status: 406, Message: 'lorem ipsum'}


### Remove A Single User From A Section In A Course

***
* **URL**: `/api/courses/:course_num/:section_name/drop`

* **Method**:
 `POST`

* **Request Format (User to be dropped's email should be part of req.body)**:
<pre>
{
       student_email: string      
}
</pre>

Example of an appropriate request:
<pre>
{
       student_email: 'studentone.442@gmail.com' 
}
</pre>

* **URL Params**: course_num=course_num as stored in database, section_name=section_name as stored in database

* **Success Response**: {Status: 200, Message: 'lorem ipsum'}

* **Error Response**:
If internal server/database error:

    * Status: 500
    * Content: Actual error message

If unable to find user:

    * Status: 404
    * Content: {Status: 404, Message: 'lorem ipsum'}

If user is not enrolled in that course and not registered for that section:

    * Status: 406
    * Content: {Status: 406, Message: 'lorem ipsum'}


### Remove A Single User From A Course

***
* **URL**: `/api/courses/:course_num/drop`

* **Method**:
 `POST`

* **Request Format (User to be dropped's email should be part of req.body)**:
<pre>
{
       student_email: string      
}
</pre>

Example of an appropriate request:
<pre>
{
       student_email: 'studentone.442@gmail.com' 
}
</pre>

* **URL Params**: course_num=course_num as stored in database

* **Success Response**: {Status: 200, Message: 'lorem ipsum'}

* **Error Response**:
If internal server/database error:

    * Status: 500
    * Content: Actual error message

If unable to find user:

    * Status: 404
    * Content: {Status: 404, Message: 'lorem ipsum'}

If user is not enrolled in that course:

    * Status: 406
    * Content: {Status: 406, Message: 'lorem ipsum'}

### Import Class Roster

***
* **URL**: `/api/courses/:course_num/importRoster`

* **Method**:
 `POST`

* **Request Format (Boolean indicating whether full class roster is being sent should be part of req.body. **Also the roster as a .csv file should be part of req.file** Note that if complete = true, then any students already registered for course not part of this .csv file will be unregistered from course)**:
<pre>
{
       complete: boolean   
}
</pre>

Example of an appropriate request:
<pre>
{
       complete: true 
}
</pre>

* **URL Params**: course_num=course_num as stored in database

* **Success Response**: {Status: 200, Message: 'lorem ipsum'}

* **Error Response**:

    * Status: 500
    * Content: Actual error message


### Update A Course

***
* **URL**: `/api/courses/:course_num/update`

* **Method**:
 `POST`

* **Request Format (should be part of req.body as a JSON)**:
<pre>
{
        display_name: string
        semester: string
        sections: [{
                     name: string
                     start_date: Date
                     due_date: Date
                     end_date: Date
                  }]
}
</pre>

Example of what req.body can contain:
<pre>
{
        display_name: "CSE 331: Introduction to Algorithm Analysis and Design",   
        semester: "Fall 2017",
        sections: [{
                    name: "Section 1",
                    start_date: "09/20/2017",
                    due_date: "09/25/2017",
                    end_date: "09/28/2017"
                  },
                  {
                    name: "Section 2",
                    start_date: "09/21/2017",
                    due_date: "09/26/2017",
                    end_date: "09/29/2017"
                  }]
}
</pre>

* **URL Params**: `course_num = course_num of course as stored in database `

* **Success Response**: Returns a JSON object of the updated course

* **Error Response**:

    * Status: 500
    * Content: Actual error message



### Get Courses Of A User

***
* **URL**: `/api/courses`

* **Method**:
 `GET`

* **URL Params**: None

* **Success Response**: Returns a list of JSON objects, where each JSON object contains the following information:

<pre>
{
        id: mongoose.Types.ObjectId
        course_num: string;   
        display_name: string;    
        semester: string;
}
</pre>

* **Error Response**:

    * Status: 500
    * Content: Actual error message



### Get All Assignments Of A Course

***
* **URL**: `/api/courses/:course_num/assignments`

* **Method**:
 `GET`

* **URL Params**: `course_num= course_num of course as stored in database `

* **Success Response**: Returns a list of JSON objects, where each JSON object contains an assignment's details, as stored in the database.

* **Error Response**:

    * Status: 500
    * Content: Actual error message

### Get All Students In A Course

***
* **URL**: `/api/courses/:course_num/students`

* **Method**:
 `GET`

* **URL Params**: `course_num= course_num of course as stored in database `

* **Success Response**: Returns a list of JSON objects, where each JSON object contains the student's information, as stored in the database.

* **Error Response**:

    * Status: 500
    * Content: Actual error message

### Get All Sections Of A Course

***
* **URL**: `/api/courses/:course_num/sections`

* **Method**:
 `GET`

* **URL Params**: `course_num= course_num of course as stored in database `

* **Success Response**: Returns a list of JSON objects, where each JSON object contains the section's information of specified course, as stored in the database.

* **Error Response**:

    * Status: 500
    * Content: Actual error message


### Get All Students In A Specific Section

***
* **URL**: `/api/courses/:course_num/:section_id/students`

* **Method**:
 `GET`

* **URL Params**:  `course_num= course_num of course as stored in database ` `section_id= id of section as stored in database `

* **Success Response**: Returns a list of JSON objects, where each JSON object contains the student in a specific section's information, as stored in the database.

* **Error Response**:

    * Status: 500
    * Content: Actual error message


### Get Information About A Specific User

***
* **URL**: `/api/users/:user_id`

* **Method**:
 `GET`

* **URL Params**: `user_id= id of user as stored in database `

* **Success Response**: Returns a JSON object containing the user's information as stored in the database

* **Error Response**:

    * Status: 500
    * Content: Actual error message


### Get All The Submissions In An Assignment Of A Specific Course

***
* **URL**: `api/courses/:course_num/assignments/:assignment_num/submissions'

* **Method**:
 `GET`

* **URL Params**:  `course_num= course_num of course as stored in database ` `assignment_num= id assignment_num assignment as stored in database `

* **Success Response**: Returns a list of JSON objects, where each JSON object contains the submission in an assignment of a specific course, as stored in the database.

* **Error Response**:

    * Status: 500
    * Content: Actual error message

### Get All The Submissions Of A User In An Assignment Of A Specific Course

***
* **URL**: `api/courses/:course_num/assignments/:assignment_num/submissions/:email`

* **Method**:
 `GET`

* **URL Params**:  `course_num= course_num of course as stored in database ` `assignment_num= id assignment_num assignment as stored in database ` `email= user's email address`

* **Success Response**: Returns a list of JSON objects, where each JSON object contains the submission of the user in an assignment of a specific course, as stored in the database.

* **Error Response**:

    * Status: 500
    * Content: Actual error message

### Get The Latest Submissions of a User In An Assignment Of A Specific Course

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

* **Content-Type**
`multipart/form-data`

* **URL Params**:  `course_num= course_num of course as stored in database ` `assignment_num= id assignment_num assignment as stored in database `

* **Success Response**: Returns a JSON object of the new submission

* **Error Response**:

    * Status: 500
    * Content: Actual error message