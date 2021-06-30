PR's for new languages or updates to existing ones are always welcome.

To manage localizations you can use [i18n manager](https://www.electronjs.org/apps/i18n-manager).
First add a `.json`-file with your language code (ex.: russian -> `ru.json`).
Than open the localization folder (`assets\translations`) with i18n manager and fill all the necessary fields.
Finally open a PR and your language will be included in the next release of DaKanji.

### Important things to know
While adding a translation a few things regarding syntax are important to know.
| syntax | meaning |
|:-----------------------------:|:---------:|
| @:link | Link to a different i18n translation element <br> Ex.: @:dark will be replaced by the translation of the dark element. |
| \[text which users sees\]\(url\)  | A link where the part in [] is the text the users sees. <br> And () is the url which the user will be redirected when clicking on it. |
| WORDS_IN_CAPS_WITH_UNDERSCORE     | Those are variables which will be replaced by a value at runtime. <br> They should not be changed while translating. |

## Generating the code files from the json-files

The following command (python in PATH needed) generates the localization files for the flutter project from the i18n files.

``` bash
python generate_localization.py
```

**Important: do not forget to add the new locales in:**
* `ios/Runner/Info.plist`
* `lib/main.dart`