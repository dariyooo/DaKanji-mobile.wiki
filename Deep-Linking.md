**This is only available on Android, iOS**

Other applications can link to DaKanji via deep linking.
The base link is defined as `dakanji://dakanji`.
Adding a dictionary to the link will result in predictions opening in this dictionary.<br/>
Example:
> Setting the link to <code>dakanji://dakanji/jisho</code> will open DaKanji.
> All look ups made, will than use jisho.org. <br/>

For web dictionaries which are currently not supported, you can use the <code>dakanji://dakanji/URL/YOUR_URL_HERE</code> link.
Just replace `YOUR_URL_HERE` with the search url of your dictionary and put `%X%` as a placeholder for the character to search.<br/>
Example:
> If you want to link to japandict.com with the search url: <code>https://www.japandict.com/%X%</code>
> Setting the link to <code>dakanji://dakanji/URL/https://www/japandict.com/%X%</code> is all one needs to do.

A table with all supported deep links can be found [here](https://htmlpreview.github.io/?https://github.com/CaptainDario/DaKanji-Mobile/blob/main/docs/deeplink_examples.html).
You can try them out directly in your browser.


#### Android
Currently supported links are:
* `dakanji://dakanji/jisho` (web)
* `dakanji://dakanji/wadoku` (web)
* `dakanji://dakanji/weblio` (web)
* `dakanji://dakanji/URL/YOUR_URL_HERE`
* `dakanji://dakanji/akbei` (app)
* `dakanji://dakanji/takoboto` (app)
* `dakanji://dakanji/aedict` (app)