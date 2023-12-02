The Vit framework lets you create apps. These can use graphical windows, or simply be a background process.

The basic component of an app is the `App` and `AppThread` class. These allow you to centralise control over the threading of your app. App threads are different from native threads by being able to run in "single-threaded" mode where multiple app threads run on one native thread or "multi-threaded" mode, where each app thread runs on its own native thread. You can switch between these 2 modes at will. Additionally, you can rate limit them and gather performance statistics.

When creating an app, you may want to include add-ons, which are packages of code, such as SDL windowing.