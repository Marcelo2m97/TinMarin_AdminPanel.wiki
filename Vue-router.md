Vue-router is used in this project to setup the routes of the views. This project has 3 views, so it also has 3 routes as you can see in the following code:
```javascript
const routes = [
  {
    path: '/',
    name: 'Login',
    component: Login
  },
  {
    path: '/home',
    name: 'Home',
    component: Home
  },
  {
    path: '/logout',
    name: 'Logout',
    component: Logout
  }
]
```
As you can see, all of the views, their path is the same name of the component, except for the _Login_ view which is the _root_ or _/_ path.