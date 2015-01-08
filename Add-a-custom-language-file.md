Adding new languages to DemocracyOS is very easy.

First, double-check the language you want to add isn't already available. You can see current language files under the [lib/translations/lib](https://github.com/DemocracyOS/app/tree/master/lib/translations/lib) directory.

If you want to add a new language file, please follow the following steps:

1. Create a `your_language_locale_code.json` file inside `lib/translations/lib` directory. Use one of the existing files in that directory as an example (we recommend you use `en.json` since it usually is the most complete/tested language file).
2. Add `your_language_file.json` inside `lib/translations/component.json`, under the `json` array.
3. Add your language variable into `lib/translations/index.js` (just follow the same pattern as for any other language).
4. Update `locale` variable in your [config file](https://github.com/DemocracyOS/app/wiki/Environments-and-config-files) and/or [environment variable](https://github.com/DemocracyOS/app/wiki/Environment-variables).

Kudos to [@tarasdudar](https://github.com/tarasdudar) for this guide.