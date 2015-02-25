# <img src="http://cdn.tjw.io/images/sails-logo.png" height='43px' /> auth

Creating a new User for sails-auth is as simple as creating a new Waterline object with the required fields.

## Using local database Authentication
```js
User.create({
    username: 'tjwebb',
    email: 'me@traviswebb.com'
  })
  .then(function (user) {
    sails.log('created new user', user);
  })
  .catch(function (error) {
    sails.log.error(error);
  });
```

## Using passport.js (Google, Facebook, etc) Authentication

Send a request to the specified provider endpoint. e.g. if you're using [passport-google](https://www.npmjs.com/package/passport-google) for Google OpenID authentication, simply visit
```
/auth/google
```

More information on passport.js Providers available here: http://passportjs.org/guide/