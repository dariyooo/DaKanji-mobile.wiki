# DaKanji - Testing

This section of the wiki contains the current testing guide.
It contains of a general testing section (those test should be run on all supported platforms) and also of platform specific sections.

## General
1. Drawing
    |       action       | expected result |
    | :----------------- | :-------------- |
    | Draw each of: 鬱, 鷽, 鸞, 麌, 贔, 蠻 | Should recognize the characters |
    | Delete **all** strokes with the clear-all-button | Canvas should be clear |
    | Draw: ふ   | Should recognize the character|
    | Delete **all** strokes with the undo-button | Canvas should be clear |
    | Draw: ギ   | Should recognize the character|
    | Delete **two** strokes with the undo-button <br/> than clear with the clear-all-button | Canvas should be clear |
    | Press undo-button | Nothing should happen |
    | Press clear-all-button | Nothing should happen |
    | Draw: 音   | Should recognize the character |
    | Double tap the predicted 音| 音should be added to search-box |
    | Draw: 読   | Should recognize the character |
    | Double tap the predicted 読| 読 should be added to search-box |
    | Draw: み   | Should recognize the character |
    | Double tap the predicted み| み should be added to search-box |
    | Long press the search-box | The whole word should be searched in a dictionary |
    | Swipe left on the search-box | み should be removed from the search-box |
    | Double-tap the search-box | The search-box should be empty |
    | Setting: "a custom URL" = "www.japandict.com/%X%" | Predictions open japandict |
    | Setting: "Invert long/short press" | Inverts the short long press behavior |
    | Setting: "Empty canvas after double tap" | double tapping a prediction clears the canvas |


## Android
**Note:** Deep links can easily be tested on [this site](https://htmlpreview.github.io/?https://github.com/CaptainDario/DaKanji-Mobile/blob/main/docs/deeplink_examples.html)

1. Drawing
    |       action       | expected result |
    | :----------------- | :-------------- |
    | Open a prediction in Takoboto | Should open Takoboto and show the character |
    | Open a prediction in Aedict | Should open Aedict and show the character |
    | Open a prediction in Akebi | Should open Akebi and show the character |
    | Open a prediction with a system translator | Should open the system translator and show the character |
    | Deep Linking: jisho.org | Searching predictions after opening the app <br/> with deep linking, links back to jisho |
    | Deep Linking: wadoku.de | Searching predictions after opening the app <br/> with deep linking, links back to wadoku |
    | Deep Linking: weblio.org | Searching predictions after opening the app <br/> with deep linking, links back to weblio |
    | Deep Linking: custom URL | Searching predictions after opening the app <br/> with deep linking, links back to custom URL|
    | Deep Linking: Takoboto (app) | Searching predictions after opening the app <br/> with deep linking, links back to Takoboto |
    | Deep Linking: Aedict (app) | Searching predictions after opening the app <br/> with deep linking, links back to Aedict |
    | Deep Linking: Akebi (app) | Searching predictions after opening the app <br/> with deep linking, links back to Akebi |

## Automated tests
Currently there is no automated testing 😢.
However in the future the general section will become an automated test.

If you want to contribute to this project, tests would be a welcomed addition.