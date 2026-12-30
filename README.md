# PlanTask

A small, cross-platform to-do app built with Flutter. Tasks are stored locally on the device, so it works offline and without an account.

PlanTask was built in August 2023 as the final project of a one-month Flutter app development course.

<p>
  <img src="docs/screenshots/task-list.png" width="200" alt="Task list with open and completed tasks">
  <img src="docs/screenshots/add-task.png" width="200" alt="Screen for adding a new task">
  <img src="docs/screenshots/delete-task.png" width="200" alt="Dialog asking to confirm deleting a task">
  <img src="docs/screenshots/settings.png" width="200" alt="Settings with a switch for done tasks and a clear button">
</p>

## Features

- Add tasks and check them off
- Delete single tasks, with a confirmation dialog
- Show or hide completed tasks
- Clear all completed tasks at once
- Tasks and settings are kept after restarting the app

## Built with

| | |
| --- | --- |
| [Flutter](https://flutter.dev) and Dart | UI with Material 3 |
| [Provider](https://pub.dev/packages/provider) | State management |
| [Hive](https://pub.dev/packages/hive) | Local key-value storage |

## How it works

```text
lib/
├── main.dart          App entry point, theme and routes
├── screens/           Task list, add task and settings
├── providers/         App state for tasks and settings
└── services/          Hive storage
```

- **Screens** show the state and pass user actions to the providers.
- **Providers** hold the state, save every change and notify the screens.
- **HiveService** is the only class that accesses the database, so the storage could be replaced without changing the screens.

Hive was chosen over sqflite because it also runs on the web. Isar was tried first, but its documentation was too limited at the time.

## Getting started

You need the [Flutter SDK](https://docs.flutter.dev/get-started/install), version 3.29 or newer.

```sh
git clone https://github.com/andrereus/plan_task.git
cd plan_task
flutter pub get
flutter run
```

To run it in the browser, use `flutter run -d chrome`.

## Possible next steps

- A typed `Task` model instead of maps
- Editing existing tasks
- Due dates and sorting
- Automated tests
