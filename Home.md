Matter is a javascript library that provides common web application functionality such as user authentication and local/session/token storage. In order to build applications quickly, Matter uses [Tessellate](https://github.com/kypertech/tessellate) to store and manage application data.

## Application Data
Matter communicates with [Tessellate](http://github.com/KyperTech/tesselate) for users, auth groups, and other application data. This means that you must have an application on Tessellate or on your own Tessellate server in order for you to be able to control the groups.

## Features

* Login/Logout/Signup
* Authentication Groups
* Secure Auth State Persistence (jwt token + cookies)
* Session Management/Storage
* Authenticated request utility
* Logger utility

*Diagram Coming Soon*

## Examples
### Browser/Javascript
* [Simple](https://github.com/KyperTech/matter/tree/master/examples/browser)

### React

* [Simple](https://github.com/KyperTech/matter/tree/master/examples/React)
* [React-Router and Redux](https://github.com/KyperTech/webpack-redux-react-matter-starter)

### Angular
* [Angular 1](https://github.com/KyperTech/matter/tree/master/examples/angular1)
* [Angular 2](https://github.com/KyperTech/matter/tree/master/examples/Angular2)
