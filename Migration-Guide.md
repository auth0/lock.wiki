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

`signin` method is now called `showSignin` (also can be invoked by using `show`). Same applies to `signup` (`showSignup`) and `reset` (`showReset`). 

So for instance, if you had:

```js
widget.signin({
  connections: [
    'facebook',
    'google-oauth2',
    'twitter',
    'Username-Password-Authentication'
  ]
});
```

In Auth0 Lock would be:

```js
lock.show({
  connections: [
    'facebook',
    'google-oauth2',
    'twitter',
    'Username-Password-Authentication'
  ]
});
```
Some parameter names have changed:

| Widget Name  | Lock Name  |
|---|---|
| `enableReturnUserExperience `  | `rememberLastLogin` |
| `username_style` |  `usernameStyle` |
| `userPwdConnectionName` |  `defaultUserPasswordConnection` |
| `callbackOnLocationHash` | [`responseType`][responseType] ([1][response-type-ref]) |
| `showIcon` | Removed from API options ([2][show-icon-ref]) |

 * <a name="response-type-ref"></a> (1) [`responseType`][responseType] can be either `token` (`callbackOnLocation: true`) or `code` (`callbackOnLocation: false`).
 * <a name="show-icon-ref"></a> (2) `showIcon` argument has been removed. If [`icon`][icon] property is provided it will be immediately displayed. Otherwise, if you want to remove default icon badge, the recommended way is by [customizing css](https://github.com/auth0/lock/wiki/UI-Customization).

For more information, check [Auth0 Lock Customization](https://github.com/auth0/lock/wiki/Auth0Lock-customization) section.

## Events

If you were using events on Auth0 Widget, some of the event names have changed. For instance, all the low dash separated events such as `signin_ready` have been replaced with space separated ones: `signin ready`. A complete list of events can be [found here](https://github.com/auth0/lock/wiki/Events#index-of-events).

For more information about events, check [Auth0 Lock Events](https://github.com/auth0/lock/wiki/Events) section.


<!-- Links -->
[responseType]: https://github.com/auth0/lock/wiki/Auth0Lock-customization#responsetype-boolean
[icon]: https://github.com/auth0/lock/wiki/Auth0Lock-customization#icon-string

<!-- Table links -->
[response-type-ref]: #response-type-ref
[show-icon-ref]: #show-icon-ref