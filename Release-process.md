In order to process a release for a new version of the `Auth0Lock`, the following steps need to be executed in order.

```
  # STEP 1 (optional): Clean and update dependencies.
  # Note: next step will warn for outdated dependencies.
  $ rm -rf node_modules
  $ npm cache clean
  $ npm i

  # STEP 2: Release new version with `bin` command
  # Note: if outdated dependencies, will fail and claim for STEP 1.
  $ ./bin/version {patch,minor,major}

  # STEP 3: Update remote repository
  $ git push origin master --tags

  # STEP 4: Publish new version to NPM
  # Note: (you might wan't to wait tests pass on CI)
  $ npm publish
```

That's it!