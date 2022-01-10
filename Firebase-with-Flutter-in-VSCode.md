This page is a quick step-by-step guide for Firebase setup for a new Flutter project using VSCode.

## Local Firebase setup
* Install Firebase CLI on your machine https://firebase.google.com/docs/cli#windows-standalone-binary
* (optional) Get App SHA codes used to authenticate the emulated devices. SHA keys are fingerprint certificates that can be added as exceptions for read/write access in Firebase security rules to avoid unwanted access to the db.
	* In VSCode console cd to `your_project\android` and run `.\gradlew signingReport`

## Firebase project setup
* Register the app with Firebase and add basic Firebase configuration files https://firebase.google.com/docs/flutter/setup?platform=android