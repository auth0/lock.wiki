> **Warning:** This section is currently being edited.

This guide will walk you through the needed changes to migrate from Auth0 Widget to Auth0 Lock.

## Initialization

In Widget:
```js
  var widget = new Auth0Widget({
    domain:         'your-domain.auth0.com',
    clientID:       'YOUR_CLIENT_ID',
    callbackURL:    'http://localhost/dummy'
  });
```

Now becomes in Auth0 Lock:
```js
  var lock = new Auth0Lock('YOUR_CLIENT_ID', 'your-domain.auth0.com');
```

For more information (for instance, `cdn` and `assetsUrl`parameters), check [Auth0 Lock Initialization](https://github.com/auth0/lock/wiki/Auth0Lock-initialization) section.

## `show` method parameters

**TODO**: Write me

## Events

**TODO**: Write me