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

**TODO**
