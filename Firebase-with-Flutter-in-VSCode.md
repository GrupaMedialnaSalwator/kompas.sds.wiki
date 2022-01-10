## Local Firebase setup
* Install Firebase CLI on your machine https://firebase.google.com/docs/cli#windows-standalone-binary

## Firebase project setup
* Register the app with Firebase and add basic Firebase configuration files https://firebase.google.com/docs/flutter/setup?platform=android

## Set Firebase security rules
* Get App SHA codes used to authenticate the emulated devices. SHA keys are fingerprint certificates that can be added as exceptions for read/write access in Firebase security rules to avoid unwanted access to the db. In VSCode console `cd` to `your_project\android` and run `.\gradlew signingReport`
* Set security rules in Firebase:
	* https://gist.github.com/codediodeio/6dbce1305b9556c2136492522e2100f6
 	* https://stackoverflow.com/questions/54479483/get-error-firestore-the-caller-does-not-have-permission-to-execute-the-specif