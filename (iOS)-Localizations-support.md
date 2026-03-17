# Adding support for localizations 

These steps are only required if your application doesn't already use the native iOS workflow for handling multiple languages.

When integrating the SDK in a React Native iOS app, you may need to explicitly declare which localizations your app supports in Info.plist.

Add the CFBundleLocalizations key to your app’s Info.plist including all languages supported by _**your**_ app.
```
<key>CFBundleLocalizations</key>
<array>
	<string>en</string>
	<string>sv</string>
	<string>nb</string>
</array>
```

The Parakey SDK will automatically adapt if the user has selected a supported language in the system settings, otherwise the SDK will default to english.
