Vuex is used to help the project to have a centralized _data store_ for all the components that somehow interact between each other. Here is the composition of the objects in the store.

## **state:**
* views: this is an array of objects, each object contains a string for name and a boolean as flag to keep track of what's on the screen. The flag of each of the objects inside the array change for false to true when the user clicks in the corresponding tab on the screen. Also the flag changes from true to false when the user clicks another tab.
* token: this is basically a string that retrieves from the local storage the auth token. If in the local storage exists a string called _token_ this string copies that value, but if not it is set to null.
* isLoading: this is a boolean flag which indicates if the app is in a loading state or not. If true, the app shows a loading animation. False is the natural state.
```javascript
  state: {
    views: [
      {
        name: 'Education Areas',
        active: false
      },
      {
        name: 'Exhibition Rooms',
        active: false
      },
      {
        name: 'Exhibitions',
        active: false
      },
      {
        name: 'FAQ',
        active: false
      },
      {
        name: 'Recommendation',
        active: false
      },
      {
        name: 'Recommended Websites',
        active: false
      },
      {
        name: 'Suggestions',
        active: false
      },
      {
        name: 'Suggestion Types',
        active: false
      }
    ],
    token: localStorage.getItem('token') || null,
    isLoading: false
  }
```
## **getters:**
* loggedIn: this a method that receives the _state_ object as parameter. It returns true if the the token was retrieved in the state object, if the value of the _token_ is null it returns false.
* getHeader: this a method that receives the _state_ object as parameter. It returns an object necessary when doing requests that need authorization header. In this case, it contains a string formatted as Bearer Token.
* getLoadingState: this a method that receives the _state_ object as parameter. It returns true or false, depending on the value of _isLoading_. This method is used to check if the loading animation should be shown or not.
```javascript
  getters: {
    loggedIn (state) {
      return state.token !== null
    },
    getHeader (state) {
      return {
        Authorization: 'Bearer ' + state.token
      }
    },
    getLoadingState (state) {
      return state.isLoading
    }
  }
```
## **mutations:**
* retrieveToken: It receives the _state_ object and the Auth Token as parameters. It basically just saves in _state.token_ the value of the Token that was passed via parameters.
* destroyToken: It receives the _state_ object as a parameter and sets to null the _state.token_ variable.
* changeLoadingState: It receives the _state_ object as parameter. It changes the state from true to false or false to true of the _state.isLoading_ flag.
```javascript
  mutations: {
    retrieveToken (state, token) {
      state.token = token
    },
    destroyToken (state) {
      state.token = null
    },
    changeLoadingState (state) {
      if (state.isLoading === true) state.isLoading = false
      else state.isLoading = true
    }
  }
```
## **actions:**
* retrieveToken: it receives two parameters, the context and the credentials written in the login box. This method makes a request to start a session, if credentials are valid it returns an Auth Token, otherwise it returns an exception.
* destroyToken: it receives the context as parameter. It deletes the token from the local storage of the browser.
* changeLoadingState: it receives the contextas parameter. It calls the method that changes the loading state.
```javascript
  actions: {
    retrieveToken (context, credentials) {
      return new Promise((resolve, reject) => {
        axios.post('/auth/login', {
          username: credentials.username,
          password: credentials.password
        })
          .then(response => {
            const status = response.status
            const token = response.data.token
            if (token && status === 200) {
              localStorage.setItem('token', token)
              context.commit('retrieveToken', token)
            }
            resolve(response)
          })
          .catch(error => {
            reject(error)
          })
      })
    },
    destroyToken (context) {
      if (context.getters.loggedIn) {
        localStorage.removeItem('token')
        context.commit('destroyToken')
      }
    },
    changeLoadingState (context) {
      context.commit('changeLoadingState')
    }
  }
```