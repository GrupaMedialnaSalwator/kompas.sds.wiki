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