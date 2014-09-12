This guide will walk you through the needed changes to migrate from Auth0 Widget to Auth0 Lock.

## Initialization

While with the legacy Widget you had to:

```js
  var widget = new Auth0Widget({
    domain:         'your-domain.auth0.com',
    clientID:       'YOUR_CLIENT_ID',
    callbackURL:    'http://localhost/dummy'
  });
```

In the new Auth0Lock it becomes:

```js
  var lock = new Auth0Lock('YOUR_CLIENT_ID', 'your-domain.auth0.com');
```

For more information about Auth0Lock's initialization, check the [[Auth0Lock Initialization]] section.

## .show() method parameters

The legacy `.signin()` method has been renamed to `.showSignin()`. Same applies to `.signup()` (`.showSignup()`) and `.reset()` (`.showReset()`). 

So for instance, where you used to have:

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

In Auth0Lock should be:

```js
lock.showSignin({
  connections: [
    'facebook',
    'google-oauth2',
    'twitter',
    'Username-Password-Authentication'
  ]
});
```
> Checkout the [API documentation][api-readme-url] section in the [README][readme-url]

Some of the customization parameters have also changed:

| Widget Name  | Lock Name  |
|---|---|
| `enableReturnUserExperience `  | `rememberLastLogin` |
| `username_style` |  `usernameStyle` |
| `userPwdConnectionName` |  `defaultUserPasswordConnection` |
| `callbackOnLocationHash` | [`responseType`][responseType] <sup>[1](#response-type-ref)</sup> |
| `showIcon` | Removed from API options <sup>[2](#show-icon-ref)</sup> |

 * <a name="response-type-ref"></a> <sup>1</sup> [`responseType`][responseType] can be either `token` (`callbackOnLocation: true`) or `code` (`callbackOnLocation: false`).
 * <a name="show-icon-ref"></a> <sup>2</sup> `showIcon` argument has been removed. If [`icon`][icon] property is provided it will be immediately displayed. Otherwise, if you want to remove default icon badge, the recommended way is by [customizing css](https://github.com/auth0/lock/wiki/UI-Customization).

For more information, check the [[Auth0Lock Customization]] section.

## Events

If you were using events on Auth0 Widget, some of the event names have changed. For instance, all the low dash separated events such as `signin_ready` have been replaced with space separated ones: `signin ready`. A complete list of events can be [found here](https://github.com/auth0/lock/wiki/Events#index-of-events).

For more information about events, check [Auth0 Lock Events](https://github.com/auth0/lock/wiki/Events) section.


<!-- Links -->
[readme-url]: https://github.com/auth0/lock#auth0-lock
[api-readme-url]: https://github.com/auth0/lock#api
[responseType]: https://github.com/auth0/lock/wiki/Auth0Lock-customization#responsetype-boolean
[icon]: https://github.com/auth0/lock/wiki/Auth0Lock-customization#icon-string