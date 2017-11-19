> We do not have a traditional account creation system. This software is designed for a school-like heirarchy, as such we have three essential types of users: Admins, Instructors, and Students.
# Account Types

## Admins

Admins are the highest power in the land. These accounts must be manually put into place by the school. Admins have access to everything. Most importantly, they have the exclusive power to create courses and assign instructors to those courses.

## Instructors

Instructors are non-admin users who have been given instructor privileges for one or more courses. Instructors have the power to create categories, assignments, and add students to their courses. They do not have special powers outside of their assigned courses.

## Students

Students are the common user. They see only the courses in which they have been enrolled. They will recieve assignments through those courses, submit their work to the AutoGrader, and receive scores.

# Account Creation
Accounts for users are created automatically once a new user logs in with their Google Account. However, this user by default has no power and is assigned to no classes. The most powerful users, Admins, must be placed manually in the database by those deploying and maintaining the application. Instructors are assigned to courses by Admins and Students are added to those courses by Instructors.

Accounts for users are also automatically generated if a user is added to a course before they have signed in for the first time. When they eventually do sign in, their login will be paired with the pre-generated user.

In other words, most of this stuff is taken care of for you. There is no formal account creation system and you do not need one!