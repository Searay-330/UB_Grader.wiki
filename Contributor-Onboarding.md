# Getting Started
First things first, make sure that you are well acquainted with our [Contributor Guidelines](https://github.com/Theknickerbocker/UB_Grader/wiki/Contributor-Guidelines). In order for your contributions to be added to this project we ask that you follow them in order to make this repo the best it can be.

Now that the guidelines to contributing are out of the way, you should get the project running locally using the directions in our wiki [Home](https://github.com/Theknickerbocker/UB_Grader/wiki).

After you have the project running locally, here is a breakdown of this repository:

### Frontend
Our frontend uses [React](https://github.com/facebook/react/), Facebook's popular Javascript UI framework, as well as [React Redux](https://github.com/reactjs/react-redux), which binds React to Redux. It is recommended that you are familiar with these frameworks. We also use the [Material UI](https://github.com/callemall/material-ui) Component library for it's stylized UI components

All frontend client code is located in the `client` directory. The directories an files in `client` that are of particular interest are as follows:
```
client/
├── components/
|   └── ...  
├── modules/
|   └── ...  
├── utility/
|   └── ...
...
├── main.css
├── reducers.js
├── routes.js
...
```

* **`components/`** - React components that are used throughout the client.
* **`modules/`** - Holds App component which wraps the site and holds modules used in particular pages.
* **`utilty/`** - ApiCaller has multiple functions that can be used to call routes on the backend API.
* **`main.css`** - Holds some universal CSS rules. Most colors are assigned by the Material UI library in `client/modules/App/App.js`.
* **`reducers.js`** - Combining of all reducers to be used in the client's Redux store.
* **`routes.js`** - Client's hierarchy of routes are specified and mapped to modules.

Mess around with the client to get a feel for how everything is hooked up. If you then still have questions please contact a frontend group member.

### Backend

All the backend code is located in the `server` directory. The directories and files in `server` that are of particular interest are as follows:
```
server/
├── controllers/
|   └── ...  
├── models/
|   └── ...  
├── routes/
|   └── routes.js
├── util/
|   └── ... 
...
├── server.js
...
```

* **`controllers/`** - Contains the various 'controller' files that contain the vast majority of the backend logic. Most of the code that is written for the backend is contained in this folder.
* **`models/`** - The models folder contains the database schemas for our MonogDB database.
* **`routes/`** - Contains all the REST API routes set up using the Express Router. The core logic for each route is contained in the controllers folder so a route just calls a function from one of the controllers.
* **`util/`** - Contains various util functions and other definitions used throughout the server folder (such as a function to determine if a user has valid access level to access a route, etc.)
* **`server.js`** - The main server file that essentially sets up the project as MERN stack, Google OAuth setup, etc.

The vast majority of code that you add if it is backend related will involve you adding a route if needed to routes.js and the corresponding logic into the appropriate controller in the controllers folder.
