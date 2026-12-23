# PomodoroApp

An Android app that combines a Pomodoro timer with a task list. You pick a task, work on it in 25-minute blocks, and the app records how many it took. The interface is in Czech.

Semester project from 2021, made by two people.

## Features

- Timer with 25-minute work blocks, 5-minute breaks and a 30-minute break after every fourth block
- Main tasks with a description, a due date and a count of finished pomodoros
- Remembers where you worked on a task and shows it on a map
- Minor tasks for things that come up while you work, sorted into urgent and deferrable
- Sign-in with an email or a Google account; tasks sync through Firebase

## Tech

Kotlin, MVVM with ViewModel and LiveData, coroutines, Firebase Authentication and Firestore, Google Maps and Location Services.

## Building

1. Open the `PomodoroApp` folder in Android Studio. The project dates from 2021 (Gradle 6.5, Android Gradle Plugin 4.1) and needs JDK 8 or 11.
2. For the map, put your own Google Maps API key in `app/src/debug/res/values/google_maps_api.xml`.
3. To use your own backend, create a Firebase project with Authentication and Firestore, and replace `app/google-services.json`.

## Authors

Anna Vičíková ([@redcoff](https://github.com/redcoff)) and Matthew
