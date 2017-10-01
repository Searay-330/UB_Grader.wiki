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


### Get All The Submissions of a User In A Specific Assignment

***
* **URL**: `/api/courses/:course_id/assignments/:assignment_id/usersubmissions'

* **Method**:
 `GET`

* **URL Params**:  `course_id= id of course as stored in database ` `assignment_id= id of assignment as stored in database `

* **Success Response**: Returns a list of JSON objects, where each JSON object contains the submission in a specific assignment's information, as stored in the database.

* **Error Response**:

    * Status: 500
    * Content: Actual error message

