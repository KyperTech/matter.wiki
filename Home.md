Welcome to the Matter wiki!

Matter is a javascript library that provides common web application functionality such as user authentication and local/session/token storage. Matter communicates with [Tessellate](http://github.com/KyperTech/tesselate) for user, auth group, as well as other application data.

*Diagram Coming Soon*
## Features

* Login/Logout/Signup
* Authentication Groups
* Auth State Persistance (jwt token)
* Session Management/Storage
* Authenticated request utility
* Logger utility



## Super Dogfood

### Frontend

[Tessellate's front end](https://github.com/KyperTech/tessellate/tree/master/public) uses [Grout](https://github.com/KyperTech/grout) to communicate with it's own backend for app creation/management. [Grout](https://github.com/KyperTech/grout) extends Matter (which is an ES6 Class) to have it's user authentication, authenticated request, and logging capabilities.

### Backend
When we create the Matter->Grout object on the front end, 'tessellate' is used as the application name, which means of the functionality of Tessellate runs on itself. All of the Users of Tessellate are within our Group named "users", and as the admins, we created a group named "admin".

**New Grout (extended Matter) object in [Tessellate](https://github.com/KyperTech/tessellate)**
```javascript
//Grout extends Matter internally
var tessellate = new Grout();
```
**Extending of Matter in [Grout](https://github.com/KyperTech/grout)**
```javascript
/**Grout Client Class
 * @ description Extending matter provides token storage and login/logout/signup capabilities
 */
class Grout extends Matter {
  constructor() {
    //Call Matter with 'tessellate'
    super('tessellate');
  }
}
```

Running super within an ES6 constructor calls the super class, which is Matter in this case. This pattern provides modularity through seperating the functional pieces into their own modules as well as by allowing usage of npm modules. 


> This is currently called "tesselnception" since it is Tessellate within Tessellate but that isn't so easy to pronounce so...