## User configurable options

```js
var lock = new Auth0Lock('clientID', 'account.auth0.com');

lock.show(options);
lock.showSignin(options);
lock.showSignup(options);
lock.showReset(options);
```

### connections {Array}
Array of enabled connections that will be used for the `signin|signup|reset` actions. Defaults to all enabled connections.

```js
// The following will only display
// username and password signin form
lock.show({
  connections: ['Username-Password-Database-Connection']
});

// ... social connections only
lock.show({
  connections: ['twitter', 'facebook', 'linkedin']
});

// ... enterprise connections only
lock.show({
  connections: ['qraftlabs.com']
});
```

![][connections-image]

### container {String}

The `id` of the `NodeElement` where the widget will be contained in `DOM`.


```html
<div id="login"></div>

<script>
  // initialize
  var lock = new Lock('xxxxxx', '<account>.auth0.com');
  // render in `login` container
  lock.show({
    container: 'login'
  })

</script>
```

### dict {String|Object}
`dict` is a string matching the language (`'en'`, `'es'`, `'it'`, [etc.][i18n-link]) or object containing all your customized text labels.

```js
// select a supported language
lock.show({
  dict: 'es'
});

// or customize the text labels yourself
lock.show({
  dict: {
    signin: {
      title: "Login me in",
      placeholderText: "something@youremail.com"
    }
  }
});
```

### disableSignupAction {Boolean}

Force hide signup button action. Defaults to `false` on `.show`, and `true` on every other `.show*()` action.

```js
// 
lock.show({
  disableSignupAction: true
});
```

### signupLink {String}

Set `signup` button action link to `signupLink`. When set, forces `disableSignupAction` to `false`.

```js
// 
lock.show({
  signupLink: 'https://yoursite.com/signup'
});
```

### disableResetAction {Boolean}

Force hide reset button action. Defaults to `false` on `.show`, and `true` on every other `.show*()` action.

```js
// 
lock.show({
  disableSignupAction: true
});
```

### resetLink {String}

Set `reset` button action link to `forgotLink`. When set, forces `disableResetAction` to `false`.

```js
// 
lock.show({
  resetLink: 'https://yoursite.com/signup'
});
```

### focusInput {Boolean}

Resolves whether focus or not the *email|username* input when shown. Defaults to `false` when mobile or embedded mode, `true` in other cases.

```js
lock.show()
```

### popup {Boolean}

Enable popup mode. Defaults to `false`. When a `callback` is provided it's set to `true` and enables `no-redirect` mode fosigning in.

```js
lock.show()
```

### popupOptions {Object}

Options for the `window.open` parameters.

```js
lock.show();
```

### extraParameters {Object}

List of parameters for `auth0.js` API call request.

### sso {Boolean}

Sets a cookie used for single sign on. This only applies to Database Connections when using `popup: true`. The cookie will bused later to show the "Last time you signed in with ..."

```js
lock.show();
```
### closable {Boolean}

Enable/disable closable feature when not embeded in DOM. Defaults to `true`.

```js
lock.show();
```

### rememberLastLogin {Boolean}

Ask for SSO data and enable **last time you signed in with[...]** message. Defaults to `true`.

```js
lock.show();
```

### enableADRealmDiscovery {Boolean}


```js
lock.show();
```

### username_style {String}

Set `username` input `type` to either `username` or `email`. Defaults to `email`.

```js
lock.show();
```

### title {String}

Set widget's heading to `title`.

### socialBigButtons {Boolean}

Force large social buttons insted of icons. Defaults to `true` for less than 4, and `false` for more than 3.

### userPwdConnectionName {String}

When multiple database connections enabled force `signin`/`signup`/`reset` to the one described here. If not provided, defaultto the first on list of connections. Shall be renamed to just `forceDatabase`. |

## Internally resolved

The following are all internal options. The only reason to be listed here is to have a full documentation for the options object.

> Note: Passing any of the following to the `options` object will be overridden by `Auth0Lock`s options manager. Do not attempt to modify these... it won't happen.

### mode {String}

Set the `show` mode for the display. Allowed values are `signin`, `signup` and `reset`. Defaults to `signin`.

### popupCallback {Function}

Internally setted from `callback` parameter


[connections-image]: https://cloudup.com/c5lcry6Cj9C+
[i18n-link]: https://github.com/auth0/lock/tree/master/i18n