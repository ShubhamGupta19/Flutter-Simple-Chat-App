# Flash Chat

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white) ![Dart 2](https://img.shields.io/badge/Dart-2-0175C2) ![Firebase](https://img.shields.io/badge/Firebase-Auth%20%2B%20Firestore-A94B00)

[Example](#try-the-example) · [Architecture](#how-a-message-reaches-the-room) · [Setup](#run-locally) · [Trade-offs](#trade-offs)

## Project overview

Flash Chat is a shared chat room built with Flutter. Register with an email address, sign in, and watch new messages appear across connected devices. Your own bubbles display **You**. Other participants appear by email address.

<p align="center">
  <img src="./simplechat.gif" width="280" alt="Flash Chat demo showing the mobile interface">
</p>

## Results and demonstration

### Try the example

Connect two clients to the same Firebase development project. Send a message from each and check that both screens update without a refresh.

## System architecture

#### How a message reaches the room

```mermaid
flowchart TD
  A[Registration or sign-in] --> B[Firebase Authentication]
  B --> C[Chat screen]
  C -->|Send| D[(Firestore messages)]
  D -->|Ordered snapshots| E[Message bubbles on each client]
```

The [chat screen](lib/screens/chat_screen.dart) subscribes to one shared collection. It orders documents by a timestamp from the sending device, so devices with different clock settings can disagree about when a message was sent.

| Firestore collection | Fields written | Purpose |
| --- | --- | --- |
| `Name` | `name`, `email` | [Registration](lib/screens/registration_screen.dart) saves a profile after account creation. |
| `messages` | `sender`, `text`, `timestamp` | Each send stores the sender's email, message body and Unix time in milliseconds. |

## Technology stack

### Tech stack flow

![Flutter · Dart to Firebase Auth to Cloud Firestore to Flutter · Dart](docs/tech-stack-flow.svg)

## Getting started

### Run locally

Use a Flutter SDK bundled with Dart 2 and a compatible native build toolchain. The [dependency manifest](pubspec.yaml) uses legacy FlutterFire packages and excludes Dart 3.

```sh
git clone https://github.com/ShubhamGupta19/Flutter-Simple-Chat-App.git
cd Flutter-Simple-Chat-App
flutter pub get
```

1. Create a development Firebase project and register your target app using the package or bundle identifier in its native project.
2. Supply your own platform configuration in `android/app/google-services.json` or `ios/Runner/GoogleService-Info.plist` for the selected platform.
3. Enable Email/Password authentication and create a Firestore database. Configure access for authenticated room reads, message creation with the signed-in email, and profile creation by the account owner.
4. Start an emulator or connect a device and run `flutter run`.

## Testing

### Validation

Use two authenticated clients to verify that ordered Firestore snapshots update both screens and that each sender sees their own messages labeled **You**.

### Try it with two accounts

Open two clients connected to the same development project. Register separate test accounts and send a short message from each. Both clients should update without a refresh. Check that each client sees **You** on its own messages and the other account's email on replies.

## Limitations and future enhancements

### Trade-offs

The prototype uses one shared room and shows other participants by email. Treat the Firebase rules and choice of test accounts as part of the demo setup.
