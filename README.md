# Harper ACL-Connect

This component allows you define a set of topics for pub/sub (MQTT) with ACLs specifying permissions.

To use this, add `@harperfast/acl-connect` to your projects dependencies and then add this extension to your application's config.yaml:

```yaml
acl-connect:
  package: "@harperfast/acl-connect"
  database: data # The database to use for pub/sub
  file: connect.json
```

And connect.json should be a JSON file with the following format:

```json
{
  "acls": [
    {
      "topicFilter": "topic/sub-topic/#",
      "publishers": [
        "a-group",
        "another-group"
      ],
      "subscribers": [
        "another-group"
      ]
    },
    ...
  ]
}
```

Topics support substitution with `%u` for the user's username and `%c` for the client id. For example, a topic of `user/%u` would be translated to `user/smith` for a user with the username `smith`.


### Anonymous Subscriptions
In order for anonymous subscriptions to work correctly:

`requireAuthentication` must be set to `false` in your harper config (`harper-config.yaml`). For example:

```yaml
mqtt:
    requireAuthentication: false
```

## Releasing

Every merge to `main` publishes to npm through the [release workflow](.github/workflows/release.yaml), using npm trusted publishing. If the `package.json` version is already on npm, the workflow increments its last number (the patch, or the `N` of `-next.N`) and commits that to `main`, so a prerelease line continues until a PR sets a release version. Otherwise it publishes the version as-is, so a PR chooses a minor, major or `-next.N` prerelease by setting `version` itself. Prereleases go to the `next` dist-tag. If a release run fails, re-run it: the re-run resumes the same version.
