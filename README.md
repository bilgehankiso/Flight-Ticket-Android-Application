# Flight Ticket Android Application

## Project Overview

An Android application prototype for searching flight routes, viewing route details, and progressing through a
booking and payment-selection flow.

## Features and Flow

- Login and registration activities.
- Lists routes with origin, destination, date, times, duration, and price.
- Displays route details and carries selected route data into booking confirmation and payment-choice screens.
- Includes profile, ticket-detail, and admin activities for route management.

## Technology Stack

- Java and Android; compile/target SDK 29, minimum SDK 21.
- Android Gradle Plugin 4.1.3 and Gradle Wrapper 6.5.
- Firebase Authentication and Realtime Database; AndroidX and Material Components.

## Repository Structure

- `app/src/main/java/com/example/flightapplication/`: activities, adapters, route/user models, and interfaces.
- `app/src/main/res/`: layouts, strings, and application assets.
- `app/src/test/` and `app/src/androidTest/`: generated sample tests.
- `app/build.gradle`, `gradlew`, and `settings.gradle`: build configuration.

## Setup and Run

Open the project in Android Studio with an SDK containing API 29. Configure the Firebase Android application
and place the generated `google-services.json` in `app/`; that file is not included here. Then run:

```sh
./gradlew assembleDebug
./gradlew test
```

## Architecture and Integrations

Activities read route records from Firebase Realtime Database and use Firebase Authentication for user flows.
Booking details are passed between activities and saved to Firebase. The repository contains payment-choice
screens but does not establish an external payment gateway integration.

## Roadmap and Known Limitations

- The available test classes are Android template tests and do not verify booking or payment behavior.
- Firebase setup is required; the project does not include its Firebase configuration.
- No TODO/FIXME markers were found in application source.

## Verification Required

The Firebase database schema/rules and the intended production payment flow are not defined in the repository.
The available Git history contains only the initial snapshot.
