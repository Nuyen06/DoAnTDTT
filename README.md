# RouteMate — Motorcycle Group Riding Safety App

<p>
  <img src="https://img.shields.io/badge/Flutter-^3.11.5-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white" alt="Dart" />
  <img src="https://img.shields.io/badge/TypeScript-5.6-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat-square&logo=firebase&logoColor=white" alt="Firebase" />
  <img src="https://img.shields.io/badge/Mapbox-000000?style=flat-square&logo=mapbox&logoColor=white" alt="Mapbox" />
  <img src="https://img.shields.io/badge/Gemini_AI-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini AI" />
</p>

## Overview

**RouteMate** is a cross-platform mobile application and serverless Firebase backend built to improve safety and coordination for motorcycle touring groups. Riders can create or join group rooms, monitor teammates on a live radar, evaluate route weather/risk conditions, trigger SOS alerts, and interact hands-free with a voice-enabled AI assistant.

---

## Key Features

- **Real-Time Group Radar & Room Lobby** (`group_radar`, `rooms.ts`, `radar.ts`)
  - Create or join riding rooms via **6-character room codes** or **QR scanning** (`qr_flutter`, `mobile_scanner`).
  - Role-based group coordination (`Leader`, `Sweeper`, `Member`) with live GPS synchronization via Firebase Realtime Database.
- **Interactive Map & Multi-Route Navigation** (`main_map`, `map_routing`, `geocode.ts`, `places.ts`)
  - Map rendering, geocoding, place search, compass heading, and live GPS tracking using Mapbox, `flutter_map`, and `geolocator`.
- **SOS Emergency & Route Risk Alerts** (`sos_emergency`, `sos.ts`, `riskLabels.ts`, `weather.ts`)
  - Emergency SOS dispatch, battery and network connectivity monitoring (`battery_plus`, `connectivity_plus`), plus weather and route risk labeling.
- **Voice & AI Riding Assistant** (`voice/services`, `ai.ts`)
  - Speech-to-text voice commands paired with Gemini AI (`google_generative_ai` / `@google/genai`) for hands-free assistance.
- **Authentication & Rider Profiles** (`auth`, `profile`)
  - Firebase Authentication with Google Sign-In support and rider profile management.

---

## My Contributions (`Nguyễn Công Nguyên — Frontend Group Radar / M3`)

- **Real-Time Group Radar & GPS Streaming:** Built real-time location sharing via Firebase Realtime Database (`gps/{roomId}/{memberId}: {lat, lng, updatedAt}`) and Flutter `LocationService` (`geolocator` with a `50m` `distanceFilter` and proper stream lifecycle disposal).
- **Room Lobby & Session Management:** Implemented `RoomSessionManager` supporting 6-character room codes and `Leader` / `Sweeper` / `Member` group roles, along with room lobby UI enhancements.
- **Environment Security & Local Emulator Setup:** Secured Mapbox API tokens in `.env` (`flutter_dotenv`) and configured Android cleartext networking and Firebase Emulator connectivity for local testing.
- **Multi-Threaded GPS Simulation:** Developed a Python multi-threaded GPS simulation (`threading.Thread` + Haversine distance calculation) to validate `Safe`, `Warning`, and `Danger` group-separation alert thresholds.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Mobile Frontend** | Flutter (`^3.11.5`), Dart, Provider, Mapbox (`mapbox_maps_flutter`), `flutter_map`, `geolocator`, `flutter_compass`, `speech_to_text`, `google_generative_ai`, `qr_flutter`, `mobile_scanner`, `flutter_dotenv` |
| **Serverless Backend** | Firebase Cloud Functions (Node.js 20, TypeScript `^5.6`), Firebase Auth, Firebase Realtime Database, Cloud Firestore, Firebase Storage, FCM, `@google/genai`, Axios |
| **Dev & Local Tooling** | Firebase Emulators (`auth`, `functions`, `firestore`, `database`) |

---

## Project Structure

```text
DoAnTDTT/
├── app/                                  # Flutter mobile application (route_mate_app)
│   ├── lib/
│   │   ├── core/                         # Core utilities & shared config
│   │   ├── data/                         # Data layer & models
│   │   ├── features/
│   │   │   ├── auth/                     # Authentication flows
│   │   │   ├── group_radar/              # Real-time group radar & room lobby (M3)
│   │   │   ├── main_map/                 # Primary map view
│   │   │   ├── main_shell/               # App navigation shell
│   │   │   ├── map_routing/              # Routing & navigation
│   │   │   ├── profile/screens/          # Rider profile screens
│   │   │   ├── sos_emergency/            # SOS emergency workflows
│   │   │   └── voice/services/           # Speech-to-text & voice services
│   │   ├── firebase_options.dart
│   │   └── main.dart
│   └── pubspec.yaml
├── backend/
│   ├── database.rules.json               # RTDB security rules
│   ├── firestore.rules                   # Firestore security rules
│   ├── firestore.indexes.json
│   ├── storage.rules
│   └── functions/                        # Firebase Cloud Functions (TypeScript)
│       ├── package.json
│       └── src/                          # ai.ts, geocode.ts, places.ts, radar.ts,
│                                         # riskLabels.ts, rooms.ts, sos.ts, weather.ts, index.ts
└── README.md
```

---

## Screenshots / Demo

> Add 2–3 mobile UI screenshots (e.g., Group Radar, Room Lobby, Interactive Map / SOS) inside a `docs/` folder and embed them here for quick visual review.

---

## Getting Started

### Prerequisites

- **Flutter SDK** (`^3.11.5`) & **Dart**
- **Node.js 20** & **npm**
- **Firebase CLI** (`npm install -g firebase-tools`)

### 1. Environment Configuration

Create a `.env` file inside `app/` (never commit secrets) containing your Mapbox / API credentials as expected by `flutter_dotenv`:

```env
MAPBOX_ACCESS_TOKEN=your_mapbox_token_here
```

### 2. Run Firebase Backend & Emulators

```bash
cd backend/functions
npm install
npm run build
cd ..
firebase emulators:start
```

### 3. Run the Flutter App

```bash
cd app
flutter pub get
flutter run
```

---

## Credits & Upstream Note

This repository is forked from the Group 07 team repository ([AnDang2962/DoAnTDTT](https://github.com/AnDang2962/DoAnTDTT)) developed for the **Computational Thinking** (*Tư duy tính toán*) course project at **University of Science, VNU-HCM (VNU-HCMUS)**.
