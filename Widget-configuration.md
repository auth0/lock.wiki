## Initialization options and parameters

### `new Auth0Lock(clientID, domain[, options])`

Initialize `Auth0Lock` for `clientID` and account `domain` combination. Also allow for `options` to be passed to configure `auth0-js` lib dependency.

#### Required parameters

| Name                    | Type            | Description
|:----------------------- |:---------------:|:------------
| clientID                | [String]        | Your application clientID in Auth0.
| domain                  | [String]        | Your Auth0 domain. Usually ```<account>.auth0.com```.

#### Allowed options

| Name                    | Type            | Description
|:----------------------- |:---------------:|:------------
| callbackURL             | [Boolean]       | The url auth0 will redirect back after authentication.
| callbackOnLocationHash  | [Boolean]       | Should be set to `true` for Single Page Applications, otherwise `false`. Default is `false`.
| forceJSONP              | [Boolean]       | Force JSONP requests for all `auth0-js` instance requests. Default is `false`
| cdn                     | [String]        | Use as CDN base url. Defaults to `domain` if it doesn't equal `*.auth0.com`
| assetsUrl               | [String]        | Use as assets base url. Defaults to `domain` if it doesn't equal `*.auth0.com`
