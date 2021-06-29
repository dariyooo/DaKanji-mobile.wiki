PR's for new languages or updates to existing ones are always welcome.

To manage localizations you can use [i18n manager](https://www.electronjs.org/apps/i18n-manager).
First add a `.json`-file with your language code (ex.: russian -> `ru.json`).
Than open the localization folder (`assets\translations`) with i18n manager and fill all the necessary fields.
Finally open a PR and your language will be included in the next release of DaKanji.

## Generating the code files from the json-files

The following commands have to be run in the top folder of the project.
They generate the code files to provide internationalization.

```
flutter pub run easy_localization:generate -S assets/translations/ -O ./lib -o locales_json.dart -f json

flutter pub run easy_localization:generate -S assets/translations/ -O ./lib -o locales_keys.dart -f keys
```

Also do not forget to add the new locales in:
* `ios/Runner/Info.plist`
* `lib/main.dart`