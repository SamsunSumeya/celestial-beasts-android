# Celestial Beasts

Celestial Beasts is an Android creature-training and battle game developed as a two-person academic project for an Object-Oriented Programming course. Players can create and customize beasts, train them to earn experience, improve their attributes, and participate in turn-based battles.

## Features

- Local user registration and login using SQLite.
- Beast creation, customization and management.
- Timed training sessions that reward experience points.
- Experience conversion into attack, defense and maximum health upgrades.
- Turn-based battles with attack, defense and healing mechanics.
- Performance statistics and chart visualization using AnyChart.
- Local beast data storage using Java object serialization.

## Technologies

Java (Java 11 source compatibility), Android Studio, Android SDK, XML layouts, SQLite, Gradle, Kotlin DSL build scripts, AndroidX and AnyChart.

## Project structure

```text
app/src/main/
  java/com/example/project/
    Adapter/       # RecyclerView adapters
    Model/         # Beast data and storage
    View/          # Game screens and logic
    DBHelper.java  # Local user database
  res/             # Layouts, images and other resources
  AndroidManifest.xml
gradle/            # Gradle wrapper and dependency versions
```

## Getting started

1. Clone or download this repository.
2. Open the repository root in Android Studio.
3. Configure a compatible Gradle JDK (JDK 17 recommended), install Android SDK Platform 35 and allow Gradle to sync. An internet connection is needed to resolve dependencies.
4. Select an emulator or Android device running Android 9 (API 28) or newer.
5. Run the `app` configuration.

The original project uses Gradle 8.10.2 and Android Gradle Plugin 8.8.2. Build and runtime behavior have not been independently verified for this portfolio archive.

## Team and contributions

This project was developed collaboratively by two students.

| Contributor | Responsibilities |
| --- | --- |
| [SamsunSumeya](https://github.com/SamsunSumeya) | Application development: UI implementation, Java/OOP design, game mechanics, local database, storage and integration. |
| Project teammate | Application testing and preparation of the project report. |

The repository is shared with permission from the project participants. The teammate is identified by role until their preferred attribution name is added.

## Screenshots

Screenshots of the running application can be added here after capturing them on a device or emulator.

## Known limitations

This is an educational prototype, not a production-ready application. In particular, the original login implementation stores passwords in plain text. Use fictional demo credentials only. The original code has been retained for portfolio purposes.

## Academic context

Created as a group project for an Object-Oriented Programming course. Third-party libraries and any externally sourced assets remain subject to their respective terms.
