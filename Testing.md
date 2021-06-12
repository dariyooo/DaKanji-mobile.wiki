# DaKanji - Testing

This section of the wiki contains the current testing guide.
It contains of a general testing section (those test should be run on all supported platforms) and also of platform specific sections.

## General
1. Drawing
    |       action       | expected result |
    | :----------------- | :-------------- |
    | Draw: 兄   | should recognize the character|
    | delete **all** strokes with the undo-button | canvas should be clear |
    | Draw: ふ   | should recognize the character|
    | delete **all** strokes with the clear-all-button | canvas should be clear |
    | Draw: ギ   | should recognize the character|
    | delete **two** strokes with the undo-button than clear with the clear-all-button | canvas should be clear |
    | press undo-button | nothing should happen |
    | press clear-all-button | nothing should happen |
1. Settings

## Android
* Takoboto
* Aedict
* Akebi
* Google translator

## Automated tests
Currently there is no automated testing 😢.
However in the future the general section will become an automated test.

If you want to contribute to this project that would be a welcomed addition.