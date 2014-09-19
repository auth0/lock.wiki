## API syntax

```js
var lock = new Auth0Locl(clientID, domain).

// called every time triggered
lock.on('signin ready', function() {
  // singin mode is displayed
});

// called only once
lock.once('signup ready', function() {
  // signup mode is displayed
});

// remove all listener handlers for `event`
lock.removeAllListeners('singin ready');

// remove just the following handler
lock.removeListener('signin ready', signinHandlerFn);
```

## Index of events

- `shown`: Triggers when the Lock early opens.
- `ready`: Triggers when the Lock is ready for user interaction.
- `hidden`: Triggers when Lock has hidden.
- `signin ready`: Triggers when signin mode view is displayed.
- `signup ready`: Triggers when signup mode is displayed.
- `reset ready`: Triggers when reset mode is displayed.
- `loggedin ready`: Triggers when loggedin mode is displayed.
- `kerberos ready`: Triggers when integrated windows authentication mode is displayed.
- `loading ready`: Triggers when loading mode is displayed.
- `client initialized`: (**internal only**)Triggers when `clientID`'s config data is fetched and loaded.

## Internals (use at your own risk)

- `shown icon`: Triggered when Lock icon or gravatar image has been shown.
- `hide icon`: Triggered when Lock icon or gravatar image has been hidden.
- `shown avatar`: Triggered when Lock avatar has been shown.
- `hide icon`: Triggered when Lock avatar has been hidden.