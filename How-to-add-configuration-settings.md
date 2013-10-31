Follow this checklist whenever you need a new config value so the rest of us can continue coding happily with your changes.

1. Add the configuration key to `config/sample.json`
  1. If the setting is intended to be shared with the client, then list it at `client` key on the same file.
  2. Edit `lib/config/env.js` to map the recently added keys. (**Note:** Environment variables name should be the same as the config variable name but in ALL_CAPS. Follow the examples in that file.)
2. Restart your app to get new `config` keys merged to your `config/<environment>.json` settings. (**Note:** `client` settings won't be merged)
3. If needed, edit your `config/<environment>.json` file used or your environment settings for custom environment settings (non-default).
4. If new `client` settings added (check `2.`) make sure your co-developers know they have to manually add those to their `config/<environment>.json` settings.
5. Add those values to `env vars` at your running environments so your new code works.

### *DemocracyOS developers* should update [all of these](https://github.com/DemocracyOS/app/wiki/DemocracyOS-environments).