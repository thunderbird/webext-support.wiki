Using the experimental WindowListener API allows to complete the conversion from a Legacy Overlay WebExtension (Thunderbird 68) into a MailExtension (Thunderbird 78) with minimal amount of changes. This guide aims to describe this update process step by step.

_Please keep in mind, that the future of experimental APIs is uncertain and they could get disabled in a later ESR as it was done for Firefox. The update using the WindowListener API should only be the first step. We encourage and try to support add-on developers to continue the update process to a pure MailExtension. Help us to identify and create still missing MailExtensions APIs, as this will allow to build future proof add-ons, which are independent of internal Thunderbird changes._

1. [Getting Started](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Getting-Started)

> The first steps will be done while still using Thunderbird 68. We remove the legacy f

2. [Options Dialog](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Options-Dialog)

> The options dialog needs special treatment and must be converted to HTML
 
3. [Finalizing](https://github.com/thundernest/addon-developer-support/wiki/WindowListener-API:-Finalizing)

> In the last step we switch over to Thunderbird 78 and deal with internal changes between since Thunderbird 68.