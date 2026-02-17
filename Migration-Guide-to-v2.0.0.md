## React Native
Minimum React Native version: `0.78.3` -> `0.80.3`

#### Update `package.json`

`"parakey-sdk-react-native": "github:parakey-ab/parakey-sdk-react-native#2.0.0",`

#### Updated API

The `Parakey.initialize()` method has been removed from the api. 
Both native platforms are now initialized through the native code.

## iOS
Simply update your `podfile` so the pod matches correct native version.

`pod 'ParakeySDK', :git => 'git@github.com:parakey-ab/parakey-sdk-ios.git', :tag => '1.16.11'`

## Android
In `android/build.gradle` update native sdk versioning

```gradle
ext {
    // ...
    compileSdkVersion = 36
    targetSdkVersion = 36
}
```

In `android/app/build.gradle` add parakey as dependency, this makes it possible to make calls to the SDK from the native code

```gradle
dependencies {
    implementation("co.parakey:sdk:1.17.2")
    implementation("com.facebook.react:react-android")
    // ...
}
```
Lastly initialize the SDK in the `MainApplication` class of the project 

```kotlin
import co.parakey.sdk.Parakey

class MainApplication : Application(), ReactApplication {
    // ...
    override fun onCreate() {
        super.onCreate()
        Parakey.initialize(this)
        loadReactNative(this)
    }
}
```
