
<p align="center"><img src="https://raw.githubusercontent.com/hivedb/hive/master/.github/logo_transparent.svg" width="500" /></p>

 

[Hive](https://pub.dev/packages/hive) is a lightweight key-value (nosql) on-device database for Flutter written in Dart.
<br/><br/>

## Add Hive to your project
To add Hive to your project, follow these steps:
1. Add Hive to your `pubspec.yaml` dependencies
```yaml
dependencies:
  hive: ^2.0.5
  hive_flutter: ^1.1.0
  flutter:
    sdk: flutter
```
2. Add Hive imports in your script
```dart
import 'package:hive/hive.dart';
import 'package:hive_flutter/hive_flutter.dart';
```
3. Initialize Hive database in `main()` 
```dart
void main() async{
  await Hive.initFlutter();   //init hive
  runApp(const MyApp());
}
```
You are now set to use Hive!
You can read about basic implementation in this article: [CRUD operations in Hive](https://blog.logrocket.com/handling-local-data-persistence-flutter-hive/)