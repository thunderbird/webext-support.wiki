Thunderbird 78 usually requires significant changes to add-ons, such as the locale and preference system as well converting XUL documents to HTML. Furthermore, the new WebExtension technology does not yet provide all the functions which are available to add-ons by using legacy Thunderbird APIs.

To support developers when updating we created the WindowListener bridge technology, which does not require all of these changes, just to get the add-on running in Thunderbird 78 again. The goal is to get as many add-ons compatible with the current ESR version, so the users can continue to work with their beloved add-ons.

The update process using the WindowListener API is described step by step in this manual.

1. [Getting Started](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Getting-Started)
> The first steps will be done while still using Thunderbird 68. We remove the legacy flag and setup the WindowListener API.

2. [JavaScript Injection](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-JavaScript-Injection)
> Instead of overlaying, the WindowListener API injects a JavaScript file into each opened window. This section outlines how these JavaScript files have to look like.

3. [Finalizing](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Finalizing)
> In the last step we switch over to Thunderbird 78 and deal with internal changes since Thunderbird 68.

_Please note that the future of experimental APIs is uncertain and they could be deactivated in a later ESR like it was done for Firefox. Updating with the WindowListener API should only be the first step. We encourage and try to help add-on developers to continue the upgrade process to a pure MailExtension. Help us to identify and create still missing MailExtensions APIs, as this will allow building future proof add-ons, which are independent of internal Thunderbird changes._