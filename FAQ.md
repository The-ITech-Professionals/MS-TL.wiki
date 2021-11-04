### How do I request a new feature to be added?
Use "Report an issue" from the Help menu in MS-TL, then select the Feature request option in the newly opened window. Alternatively, click Issues in the top navigation on the MS-TL GitHub, then New issue and choose feature request.

### Does MS-TL support Teams free?
Unfortunately, MS-TL does not support the free offering of Microsoft Teams. This is because functions that MS-TL relies on are not available in the free version. This may change in the future, in which case MS-TL would be updated to support when the functionality becomes available.

### Why are there multiple login prompts when starting MS-TL initially?
Multiple Azure resources are used within MS-TL, and the Microsoft identity platform does not allow you to get a token for several resources at once. This leads to having to authenticate for each resource being used within the application. After authentication, the token is cached locally on your device until it expires. Once it expires, a new token is requested silently, avoiding the need for another login prompt.

### Why aren't I receiving any notifications for new messages?
You may have Windows action center notifications turned off. To manage notifications, Select the Start button, then select Settings > System > Notifications & actions. Ensure Get notifications from apps and other senders is turned On.
