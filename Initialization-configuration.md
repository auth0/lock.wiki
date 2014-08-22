## Initialization options and parameters

### Initialization
```javascript
// Initialize with clientID and domain
var lock = new Auth0Lock(clientID, domain);

// Initialize with options
var lock = new Auth0Lock(clientID, domain, options);
```

#### Required parameters

| Name                    | Type            | Description
|:----------------------- |:---------------:|:------------
| clientID                | [String]        | Your application clientID in Auth0.
| domain                  | [String]        | Your Auth0 domain. Usually ```<account>.auth0.com```.

#### Allowed options

| Name                    | Type            | Description
|:----------------------- |:---------------:|:------------
| cdn                     | [String]        | Use as CDN base url. Defaults to `domain` if it doesn't equal `*.auth0.com`
| assetsUrl               | [String]        | Use as assets base url. Defaults to `domain` if it doesn't equal `*.auth0.com`
