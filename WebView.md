Fulguris is using [WebView] to display web pages.

# DevTools
Fulguris provides easy access to [WebView DevTools] from *Menu > Settings > About > WebView version*.

## WebView Flags
From the [WebView DevTools] you can change so called Flags allowing you to tweak your [WebView] behaviour.
Here we list some notably Flags you may want to try out. After changing your Flags make sure you restart Fulguris for them to take effect.

### SwipeToMoveCursor
From Android 11 you can enable this flag. It will make it easier to reposition your cursor in text fields.
Just swipe within a focused text field filled with text and see how you can now move your cursor easily.

## Change WebView Provider
From the menu of your [WebView DevTools] you can *Change WebView Provider*.
That will let you select your WebView implementation.
Though actually installing WebView implementations other than the Android System WebView can be tricky.
This feature is also accessible from your [developer options].

# Install alternative WebView implementations
Your Android device should have an Android System WebView pre-installed. By default that could be the only implementation you have access to.
However there are a number of other WebView implementations available on Google Play.

## WebView implementations

Below we list some well-known WebView implementation, from the more stable ones to the experimental ones:

| Name  | Package | Provider |
| ------------- | ------------- | ------------- |
| Android System WebView | com.android.webview  | Firmware |
| Android System WebView | com.google.android.webview | Google Play |
| Android System WebView Beta | com.google.android.webview.beta | Google Play |
| Android System WebView Dev | com.google.android.webview.dev | Google Play |
| Android System WebView Canary | com.google.android.webview.canary | Google Play |


https://chromium.googlesource.com/chromium/src/+/HEAD/android_webview/docs/build-instructions.md#Changing-package-name

[WebView]: https://www.chromium.org/developers/androidwebview
[WebView DevTools]: https://chromium.googlesource.com/chromium/src/+/HEAD/android_webview/docs/developer-ui.md
[developer options]: https://developer.android.com/studio/debug/dev-options