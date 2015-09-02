# API Documentation

Methods are part of the matter object you create in the getting started guide:

```javascript
var matter = new Matter('exampleApp');
```
## Authentication

### `login()`

Log user in provided username/email and password.

**Example:**
```javascript
matter.login({username: 'test', password: 'test'})
.then(function(userData){ 
  console.log('User logged in. Account:', userData.account);
});
```

### `signup()`

Signup a new user and login as that user. Useful for a signup page that has authentication and userdata available when it succeeds.

**Example:**
```javascript
var signupInfo = {
  username: 'test', 
  name:'Test User', 
  email:'test@test.com', 
  password: 'test'
};
matter.signup(signupInfo)
.then(function(userData){ 
  console.log('User signed up. Account:', userData.account);
}, function(err){
  //Handle errors such as username being taken
  console.error('Error siging up: ', err);
});

```
### `logout()`

Log currently logged in user out. This is safe to use even if there is not a user currently logged in, and it can be handled through the error callback.

**Example:**
```javascript
matter.logout().then(function(){ 
  console.log('User logged out');
}, function(err){
  console.error(err);
});
```

### `isLoggedIn`

Get logged in status for current user. Useful for showing and hideing items that only logged in users should see. See `examples/browser` for an example of a logout button that shows/hides.

**Example:**
```javascript
//If currently logged in
if(matter.isLoggedIn){
  console.log('User is logged in');
}
```

### `currentUser()`

Get currently logged in user's account information. Useful for displaying the currently logged in user's username or email in navs/headers.

**Example:**
```javascript
matter.currentUser().then(function(user){ 
  console.log('Currently logged in user:', user)
});
```


## token

### `token.data`
Authentication token object.

**Example:**
```
//Get Decoded token data
var tokenData = matter.token.data;
```

### `token.string`
Authentication token string. This is not very useful externally unless you are attempting to decode the token yourself (already handled when `token.data` is called).

**Example:**
```javascript
//Get token as a string
var token = matter.token.string;
```


## storage

Internal storage that safely uses session storage when available.

#### `storage.setItem()`

Safely store item within in memory storage and session storage when available (in the browser). Works for strings and objects.

Alias: `storage.item`

**Example:**

```javascript
//Storing a string
matter.storage.setItem('myString', 'AnyStringValue');

//Storing an object
var myData = {some:'example data'};
matter.storage.setItem('myObject', myData);

//Using item alias
matter.storage.item('myString', 'AnyStringValue');

```
#### `storage.getItem()`

Safely get an item from within in-memory storage and `sessionStorage` when available (in the browser). Works for strings and objects.

**Example:**

```javascript
//Getting a string
var myStr = matter.storage.getItem('myString');

//Getting an object
var myObj = matter.storage.getItem('myObject');
```

## Settings
Pass a settings object when creating a new Matter object:

```javascript
//Reference another tessellate server
var matter = new Matter('exampleApp', {serverUrl:'https://test.elasticbeanstalk.com'});

//Set api server to local (for local tessellate instance)
var localMatter = new Matter('exampleApp', {localServer:true});

```
### serverUrl
**type**: `string`

Set server url. If you are using a separately hosted Tessellate server or a server of your own, this is where you will set your server's base url.

### localServer 
**type**: `Boolean`

Use local server url instead of hosted version of [Tessellate](http://tessellate.elasticbeanstalk.com)
