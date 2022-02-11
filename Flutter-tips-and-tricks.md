## Assign `Future<>` to a widget

`Future<>` values are often the result of db requests in `async` functions. Below is an example of assigning a `Future<>` value to a widget (requires stateful).
```dart
class AchievementTracker extends StatefulWidget {
  const AchievementTracker({
    Key? key,
  }) : super(key: key);

  @override
  State<AchievementTracker> createState() => _AchievementTrackerState();
}

class _AchievementTrackerState extends State<AchievementTracker> {
  int tripScore = 0;

  _AchievementTrackerState() {
  //AchievementOperations().readTripScore() returns Future<int>
    AchievementOperations().readTripScore().then((val) => setState(() {
          tripScore = val;
        }));
  }
  @override
  Widget build(BuildContext context) {
    return Text("$tripScore")}
}

```
## Fix broken flutter
Run the following commands in terminal:
1. `flutter clean`
2. `flutter pub get`
3. `flutter run`

## Android SDK versions
In `android/app/build.gradle` a developer can choose SDK Versions values

`compileSdkVersion` defines which Android SDK version will be used by gradle to compile your app  
`targetSdkVersion` defines for which Android version the app was designed and tested on  
`minSdkVersion` defines the lower bound for your app from the user perspective (it is also used by PlayStore to filter out incompatible apps)  

Ideally `compileSdkVersion`=`targetSdkVersion` = latest Android SDK Version

More in [this article](https://medium.com/androiddevelopers/picking-your-compilesdkversion-minsdkversion-targetsdkversion-a098a0341ebd)