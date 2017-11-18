# Ubuntu Linux install instructions
> These instructions are tested and working on Ubuntu 14.04 and 16.04. Use other versions at your own risk.
### 1. Install Node.js

https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions

Follow the Node.js **version 8** install instructions.

Afterward, verify that your npm version is 5.3.0

### 2. Install MongoDB

https://docs.mongodb.com/master/tutorial/install-mongodb-on-ubuntu


### 3. Clone Our Repository
This can be done with the following command:
```
git clone https://github.com/Theknickerbocker/UB_Grader.git
```
By default, you will have our most recent public release. If you want our in-development version, travel into the UB_Grader directory and checkout the "dev" branch with the following commands:
```
cd UB_Grader
git checkout dev
```
### 4. npm install
While in the UB_Grader directory, enter the following command and wait for the installation to complete:
```
npm install
```
### 5. Generate Google OAuth 2.0 Credentials
Visit the [Google API Console](https://console.developers.google.com) and go to the "Credentials" section.
Create new credentials and select the "OAuth client ID" option.
Set it up as a web application, name it whatever you want ("AutoGrader" is fine).
Under "Authorized JavaScript origins", enter:
```
http://localhost:8000
```
Under "Authorized redirect URIs" enter:
```
http://localhost:8000/api/auth/google/callback
```
This will enable you to deploy locally. Add any other origins and URIs here that you may need to host later.

### 5. Configure Google OAuth API Keys
First create the config directory and keys.js file using the following commands:
```
mkdir server/config
touch server/config/keys.js
```
Make sure you you have your own Google OAuth 2.0 API keys. Inside of keys.js you need to put your googleClientID and googleClientSecret keys. The cookieKey is completely arbitrary and can be any random string. 

Example:
```
module.exports = {
googleClientID:'randomstring.apps.googleusercontent.com',
googleClientSecret: 'secret key',
cookieKey: 'randomstring'
}
```
Also be sure to create a OAuth 2.0 Client ID and in which http://localhost:8000 is added to your authorized Javascript origins and that http://localhost:8000/api/auth/google/callback is added to your authorize redirect URIs.

### 6. Set Up Tango
To run actual autograded jobs, you'll need to have Tango set up locally. The directions to do so can be found at https://github.com/daviddob/Tango/wiki

### 7. Launch!

Run npm install again
```
npm install 
```
Start the database
```
sudo service mongod start
```
Start the application!
```
npm start
```

That should have you up and running on localhost:8000.

Please use the following login credentials to see the view of a sample student registered for a course:

* Email: studentone.442@gmail.com
* Password: cse442fall2017

Please use the following login credentials to see the view of a sample instructor:

* Email: teacherone.442@gmail.com
* Password: cse442fall2017

Please use the following login credentials to see the view of a sample ADMIN:

* Email: superuserone.442@gmail.com
* Password: cse442fall2017

Note: You can also directly visit http://challenger.adhishchugh.com/ to view a live version of the beta and login with the above credentials, if you wish to avoid all the setup.
