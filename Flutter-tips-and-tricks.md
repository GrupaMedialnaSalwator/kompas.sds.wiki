## Assign `future<>` to a widget

Below is an example of assigning a future value to a widget (requires stateful)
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