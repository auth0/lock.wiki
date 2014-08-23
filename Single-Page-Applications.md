## Single Page Applications

You can handle the authorization process client-side as follows:

```js
function callback(err, profile, id_token, access_token, state) {
    if (err) {
      // Handle authentication error
      return;
    }
    alert('hello ' + profile.name);
    //use result.id_token to call your rest api
}

var lock = new Auth0Lock('dsa7d77dsa7d7', 'mine.auth0.com');

var options = {
  callbackURL: 'http://my-app.com/',
  responseType: 'token'
}

widget.showSignin(options, callback);

```
