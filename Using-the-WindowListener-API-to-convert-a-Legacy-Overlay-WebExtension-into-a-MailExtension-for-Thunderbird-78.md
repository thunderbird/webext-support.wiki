The update process using the WindowListener API is described step by step in this manual.

1. [Getting Started](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Getting-Started)
> The first steps will be done while still using Thunderbird 68. We remove the legacy flag and setup the WindowListener API.

2. [JavaScript Injection](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-JavaScript-Injection)
> Instead of overlaying, the WindowListener API injects a JavaScript file into each opened window. This section outlines how these JavaScript files have to look like.

3. [Finalizing](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Finalizing)
> In the last step we switch over to Thunderbird 78 and deal with internal changes since Thunderbird 68.

_Please note: Updating add-ons with the WindowListener API should only be the first step, as it is an [experimental API](https://thunderbird-webextensions.readthedocs.io/en/latest/how-to/experiments.html) which is only a temporary solution. We encourage add-on developers to continue the update process to pure MailExtensions, following the tutorials listed in the [tutorials section](https://github.com/thundernest/addon-developer-support/issues/37). These tutorials are each designed to be completed in a short amount of time, to get the legacy components out piece by piece._

**Please note: Do not use the provided wrapper APIs to create new add-ons. New add-ons can be created as proper WebExtensions with dedicated Experiments directly. Feel free to ask questions on [discuss.thunderbird.net](https://thunderbird.topicbox.com/groups/addons) about creating new add-ons.**
