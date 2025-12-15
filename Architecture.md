# Purpose

This document details the structural design of the application, outlining the key components and technologies used for both the frontend and backend. It serves as a technical reference for developers and stakeholders.

---

# Architecture Overview

This application follows a **client-server architecture** built with a unified technology stack. The Flutter frontend, developed in **FlutterFlow** and **Dart**, runs on the user's device and communicates with a **Firebase backend** hosted on Google Cloud servers.

The backend handles:
- Data persistence
- Authentication
- Serverless business logic

External data is integrated via the **OpenWeatherMap API**.

---

# Architecture Diagram

The diagram below illustrates the flow of data and interactions between the system components.


```mermaid
graph TD
    subgraph "Client Device (Frontend)"
        A[Flutter/Dart UI<br/>Built with FlutterFlow] --> B[FlutterFire SDK];
    end

    subgraph "Cloud Backend & Services"
        B --> C[Firebase:<br/>Auth, Firestore, Functions];
        C --> D[(Cloud Storage)];
        
        B --> E[Third-Party API];
        E --> F{OpenWeatherMap API};
    end

    A -- HTTP/REST --> F;
    C -- Handles Logic & Data --> A;
```
*Diagram 1: System architecture showing data flow between components*

  
---

# Frontend Architecture

The frontend is the user-facing part of the application, built using **FlutterFlow** for visual development and **Dart** for custom logic.

## Structure & Core Concepts

- **Component-Based Architecture**  
  The UI is constructed from reusable, modular widgets (components), making the interface easier to build and maintain.

- **State Management**  
  The app's state (user data, UI settings, weather info) is managed to ensure a responsive and consistent user experience. FlutterFlow manages this through its built-in **App State** and **Local State** variables.

- **Responsive Design**  
  The layout adapts to different screen sizes and orientations using Flutter's flexible widget system.

---

## Technology Stack

| Component | Technology / Package | Purpose |
|---------|----------------------|---------|
| UI Framework | Flutter (via FlutterFlow) | Cross-platform rendering engine and widget library |
| Programming Language | Dart | Core language for all app logic and custom functions |
| Firebase Integration | FlutterFire (`firebase_core`, `firebase_auth`, `cloud_firestore`) | Official Dart plugins to connect the app to Firebase backend services |
| Network Requests | `http` package (Dart) | Used to make HTTP GET requests to the OpenWeatherMap API |
| Navigation | FlutterFlow Navigator / GoRouter | Manages routing and navigation between app screens |

---

## Key FlutterFlow Features Utilized

- **Visual Builder**  
  Designing UI layout, styles, and component hierarchy

- **Action Flows**  
  Defining interactive logic (e.g., *when button is pressed → call API → navigate*)

- **Data Integration**  
  Binding UI components directly to data from Firebase Firestore or API responses

- **Custom Functions**  
  Writing Dart code to handle complex logic not covered by visual actions

---

# Backend Architecture

The backend provides services, data storage, and business logic without running on the user's device. This app leverages **Backend-as-a-Service (BaaS)** and **serverless models** via Firebase.

---

## Core Backend Services (Firebase)

Firebase acts as the primary backend, eliminating the need to manage physical servers. Initialization is done in Dart using the **FlutterFire CLI**.

```dart
// Initialization in `lib/main.dart`
import 'package:firebase_core/firebase_core.dart';
import 'firebase_options.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  await Firebase.initializeApp(
    options: DefaultFirebaseOptions.currentPlatform,
  );
  runApp(const MyApp());
}
