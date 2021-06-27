To easily add and manage localizations you can use [i18n manager](https://www.electronjs.org/apps/i18n-manager).
You need to open the localization folder (`assets\translations`) with it and add your translations there.

PR's for new languages are always welcome.
Just add a file called `"your-language-code".json` to `./assets/translations/` and fill all the necessary fields with i18n manager.
Than open a PR and your language will be included in the next release of DaKanji.

## Generating the code files from the json-files

The following commands have to be run in the top folder of the project.
They generate the code files to provide internationalization.

```
flutter pub run easy_localization:generate -S assets/translations/ -O ./lib -o locales_json.dart -f json

flutter pub run easy_localization:generate -S assets/translations/ -O ./lib -o locales_keys.dart -f keys
```

Also do not forget to add the new locales in `ios/Runner/Info.plist` and also in `lib/main.dart`