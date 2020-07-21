We encourage add-on developers to follow the WebExtension concept and try to use WebExtension/MailExtension APIs and write dedicated experiments for functions not yet available. However, we do know that this is not an easy task and many add-on developers struggle to get their add-on running in Thunderbird 78.

The conversion from a Legacy Overlay WebExtension (Thunderbird 68) to a MailExtension (Thunderbird 78) can be completed with minimal changes, when using the experimental WindowListener API. This update process is described step by step in this manual.

_Please note that the future of experimental APIs is uncertain and they could be deactivated in a later ESR like it was done for Firefox. Updating with the WindowListener API should only be the first step. We encourage and try to help add-on developers to continue the upgrade process to a pure MailExtension. Help us to identify and create still missing MailExtensions APIs, as this will allow building future proof add-ons, which are independent of internal Thunderbird changes._

1. [Getting Started](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Getting-Started)
> The first steps will be done while still using Thunderbird 68. We remove the legacy flag and setup the WindowListener API.

2. [JavaScript Injection](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-JavaScript-Injection)
> Instead of overlaying, the WindowListener API injects a JavaScript file into each opened window. This section outlines how these JavaScript files have to look like.

3. [Options Dialog](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Options-Dialog)
> The options dialog needs special treatment and must be converted to HTML.
 
4. [Finalizing](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Finalizing)
> In the last step we switch over to Thunderbird 78 and deal with internal changes since Thunderbird 68.