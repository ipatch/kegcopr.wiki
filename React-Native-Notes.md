## Setting up react-native

### iOS setup
* Xcode needs to be installed.
* Node.js >= 4.5 needs to be installed.
* Install `watchman` via Homebrew
```fish
brew install watchman
```
* Install `react-native` as a global package on the local system
```fish
npm install -g react-native-cli
```
To setup initial project / app, run the below command
```fish
react-native init kegcopr
```

### Android setup
* Install _Java SDK_ / _JDK_
* Install _Node.js_
* Install _Python 2.x_
* search for _Android Studio download_
* Install _Android Studio_
* Install `react-native`
```fish
npm install -g react-native-cli
```
Bootstrap the project
```fish
react-native init <projec-name>
```
#### Android Studio / emulator setup
Create an environment variable called `JAVA_HOME`
> ⚠️ the `JAVA_HOME` is not required.<br />

Add the Android _platform-tools_ to the `PATH`

## Running a react-native app
### iOS
```fish
react-native run-ios
```
> The app should also be able to run within Xcode,
#### iOS - Xcode
Open `ios/mr-fancy-pants.xcodeproj` with Xcode
* To launch the app in the Simulator
Click the `Run` button in the Xcode interface

### Android
To run the app on Android
```fish
react-native run-android
```
> ⚠️ Make sure the Android emulator is running already from Android Studio

