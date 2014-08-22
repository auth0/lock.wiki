## User configurable options
The **Auth0Lock** can be customized through the `options` parameter sent to the `.show()` methods.

```js
var lock = new Auth0Lock('clientID', 'account.auth0.com');

// default signin with signup and reset actions
lock.show(options);

// only signin
lock.showSignin(options);

// only signup
lock.showSignup(options);

// only reset
lock.showReset(options);
```

### List of allowed options

- [connections](#connections-array)
- [container](#container-string)
- [dict](#dict-stringobject)
- [disableSignupAction](#disablesignupaction-boolean)
- [signupLink](#signuplink-string)
- [disableResetAction](#disableresetaction-boolean)
- [resetLink](#resetlink-string)
- [focusInput](#focusinput-boolean)
- [popup](#popup-boolean)
- [popupoptions](#popupoptions-object)
- [authParams](#authparams-object)
- [ss0](#sso-boolean)
- [closable](#closable-boolean)
- [rememberLastLogin](#rememberlastlogin-boolean)
- [kerberosLogin](#kerberoslogin-boolean)
- [usernameStyle](#usernamestyle-string)
- [usernameStyle](#usernamestyle-string)
- [socialBigButtons](#socialbigbuttons-boolean)
- [userPwdConnectionName](#userpwdconnectionname-string)

#### connections {Array}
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

#### container {String}

The `id` of the html element where the widget will be contained in `DOM`.

```html
<div id="login"></div>

<script>
  // initialize
  var lock = new Lock('xxxxxx', '<account>.auth0.com');

  // render in `#hiw-login-container` element
  lock.show({
    container: 'hiw-login-container'
  });
</script>
```

![][container-image]

#### dict {String|Object}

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
      emailPlaceholder: "something@youremail.com"
    }
  }
});
```
![][dict-image]

#### disableSignupAction {Boolean}

Force hide signup button action. Defaults to `false` on `.show`, and `true` on every other `.show*()` action.

```js
// 
lock.show({
  disableSignupAction: true
});
```

![][disablesignup-image]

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
  disableResetAction: true
});
```

![][disablereset-image]

### resetLink {String}

Set `reset` button action link to `forgotLink`. When set, forces `disableResetAction` to `false`.

```js
// 
lock.show({
  resetLink: 'https://yoursite.com/reset-password'
});
```

### focusInput {Boolean}

Resolves whether focus or not the *email|username* input when shown. Defaults to `false` when mobile or embedded mode, `true` in other cases.

```js
lock.show({
  focusInput: false
});
```

### popup {Boolean}

Enable popup mode. Defaults to `false`. When a `callback` is provided it's set to `true` and enables `no-redirect` mode fosigning in.

```js
lock.show({
  popup: true
});
```

![][popup-image]

### popupOptions {Object}

Options for the `window.open` [position and size][windowopen-link] features.

```js
lock.show({
  popup: true,
  popupOptions: { width: 300, heigth: 400, left: 200, top: 300 }
});
```

![][popupoptions-image]

### authParams {Object}

You can send parameters when starting a login by adding them to the options object. The example below adds a `state` parameter with a value equal to `foo`.

```js
lock.show({
  // ... other options ...
  authParams: {
    state: 'foo'
  }
});
```

> Note: For a full spec on every supported parameter check the wiki [article][authparams-link] on this topic.

### sso {Boolean}

Sets a cookie used for single sign on. This only applies to Database Connections when using `popup: true`. The cookie will bused later to show the "Last time you signed in with ..."

```js
lock.show({
  sso: true
});
```

### closable {Boolean}

Enable/disable closable feature. Defaults to `true` for modal show and false for embedded.

```js
// closable action enabled by default
lock.show();

// disable the closable action
lock.show({
  closable: false
});
```

![][closable-image]

### rememberLastLogin {Boolean}

Request for SSO data and enable **Last time you signed in with[...]** message. Defaults to `true`.

```js
// rememberLastLogin is enabled by default
lock.show();

// and this way you can disable it
// to force for input credentials
lock.show({
  rememberLastLogin: false
});
```

![][remember-image]

### kerberosLogin {Boolean}

Allows for Realm discovery by `AD`, `LDAP` connections. Defaults to `true`.

```js
// AD|LDAP Realm discovery enabled by default
lock.show();

// disable Realm discovery to force
// input of credentials
lock.show({
  kerberosLogin: false
});
```

### usernameStyle {String}

Set `username` input `type` to either `username` or `email`. Defaults to `email`.

```js
// email as default username style
lock.show();

// force `username` input style
lock.show({
  usernameStyle: 'username'
});
```

![][username-image]

### socialBigButtons {Boolean}

Force large/small social buttons. Defaults to `true` when no `database` or `ad/ldap` connections enabled and `false` when at least one is configured. Although, setting this property will override previous defaults.

```js
// `false` when at least
// 1 database connection
lock.show();

// `true` when none
lock.show({
  connections: ['facebook', 'linkedin', 'amazon']
});

// force big buttons
lock.show({
  socialBigButtons: true
});

// force small icons
lock.show({
  connections: ['facebook', 'linkedin', 'amazon'],
  socialBigButtons: false
});
```

![][socialbuttons-image]

### userPwdConnectionName {String}

When multiple Database/AD-LDAP connections, specify which one should be used with the Email/Password fields. Defaults to the first Database connection found (if exists) or the first AD-LDAP connection found.
> Shall be renamed to just `forceDatabase`.

```js
// defaults to the first configured
// database connection in Auth0's dashboard
// configured are `production-database`,
// `staging-database` and `test-database`
lock.show();

// defaults to the first on the list
// of provided database connections
lock.show({
  // `production-database` not listed
  connections: ['staging-database', 'test-database']
});

// force `test-database`
lock.show({
  userPwdConnectionName: 'test-database'
});
```

## Internally resolved

The following are all internal options. The only reason to be listed here is to have a full documentation for the options object.

> Note: Passing any of the following to the `options` object will be overridden by `Auth0Lock`s options manager. Do not attempt to modify these... it won't happen.

### mode {String}

Set the `show` mode for the display. Allowed values are `signin`, `signup` and `reset`. Defaults to `signin`.

### popupCallback {Function}

Internally setted from `callback` parameter


[connections-image]: https://cloudup.com/c5lcry6Cj9C+
[container-image]: https://cloudup.com/cs2FwrQg-Fh+
[dict-image]: https://cloudup.com/cfQWrtVACO3+
[remember-image]: https://cloudup.com/cUqUZgG_apa+
[disablesignup-image]: https://cloudup.com/cdHWtzNrCAi+
[disablereset-image]: https://cloudup.com/cnolm6HqGMq+
[username-image]: https://cloudup.com/cYAiKnsV_EQ+
[authparams-link]: https://github.com/auth0/lock/wiki/Sending-authentication-parameters
[closable-image]: https://cloudup.com/cySs9OP6yUc+
[socialbuttons-image]: https://cloudup.com/cMsyrifz46s+
[popup-image]: https://cloudup.com/cY08amfJ1yh+
[windowopen-link]: https://developer.mozilla.org/en-US/docs/Web/API/Window.open#Position_and_size_features
[popupoptions-image]: https://cloudup.com/cqvq_Gz5VUZ+
[i18n-link]: https://github.com/auth0/lock/tree/master/i18n