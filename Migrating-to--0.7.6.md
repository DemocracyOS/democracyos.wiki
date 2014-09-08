We have migrated [Component](https://github.com/componentjs/component) to its 1.0.0-rc5 version, solving the problem in which the build failed due to too many requests made to the GitHub API.

Here is the [Guide](https://github.com/componentjs/guide) to [Component(1)](https://github.com/componentjs/component).

For that, two new `env variables` are required to be set on the production server.
* GITHUB_USERNAME: GitHub username for created token. (Create your token on https://github.com/settings/tokens/new)
* GITHUB_PASSWORD: GitHub token.

You can create a new token [here](https://github.com/settings/tokens/new).

For local development environment, you have to include the following entries to the `~/.netrc` file:
```
machine api.github.com
  login <username>
  password <token>
```

Also, `node` and `npm` versions have been bumped to `0.10.28` and `1.4.9` respectively. 