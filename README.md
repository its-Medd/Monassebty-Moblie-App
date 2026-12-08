# Monasebty

Monasebty is a mobile-first wedding planning and venue marketplace concept for Casablanca, Morocco. It combines vendor discovery, venue filtering and saved venues with a personal wedding checklist, budget tracker, guest planner, and quote-request workflow.

The repository contains:

- a Flutter application for Android, iOS, and web;
- a TypeScript/Fastify REST API;
- PostgreSQL persistence through Prisma;
- Docker Compose configuration for local PostgreSQL development.

> Monasebty is a product concept and demo. The venue catalog, prices, ratings, and vendor categories are sample data. The frontend does not send messages or contact vendors.

## Table of contents

- [Features](#features)
- [Technology stack](#technology-stack)
- [Repository structure](#repository-structure)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Quick start](#quick-start)
- [Running the frontend](#running-the-frontend)
- [Running the backend](#running-the-backend)
- [API configuration](#api-configuration)
- [API overview](#api-overview)
- [Offline behavior and data storage](#offline-behavior-and-data-storage)
- [Testing and quality checks](#testing-and-quality-checks)
- [Building for production](#building-for-production)
- [Security and privacy](#security-and-privacy)
- [Known demo limitations](#known-demo-limitations)
- [Troubleshooting](#troubleshooting)
- [License and attribution](#license-and-attribution)

## Features

### Venue discovery

- Browse featured and all wedding venues in Casablanca.
- Search venues by name, area, or venue type.
- Filter by date, guest capacity, and starting price.
- View venue details, ratings, capacity, gallery images, location, description, and starting price.
- Save venues and manage a favorites list.
- Browse catering, photography, and flower categories.

### Quote requests

- Submit a date, guest count, email, optional message, and selected venue.
- Validate that guest counts do not exceed venue capacity.
- Save requests locally and synchronize them with the API.
- Review saved requests and their details from the wedding dashboard.

### Wedding planning

- Set and update the wedding date.
- Track a four-item planning checklist.
- Manage estimated costs for venue, catering, and photography.
- Organize guests into family, friends, and other-guests groups.
- View combined budget and guest totals.

### User experience

- Mobile-first layout with a maximum content width of 480 px.
- Bottom navigation for Explore, Saved, My wedding, and Profile.
- Responsive narrow-phone behavior.
- Material 3 theming.
- Instrument Serif display typography and DM Sans interface typography.
- Bundled SVG icons and PNG photographs.
- Android, iOS, and web targets.

## Technology stack

| Area | Technology |
| --- | --- |
| Mobile and web client | Flutter, Dart, Material 3 |
| Client state | `ChangeNotifier` and `AnimatedBuilder` |
| Client persistence | `shared_preferences` |
| HTTP client | Dart `http` package |
| API | Node.js 20+, TypeScript, Fastify 5 |
| Validation | Zod |
| Database | PostgreSQL 16 |
| ORM and migrations | Prisma 6 |
| Local database | Docker Compose |
| Security middleware | Helmet and CORS |
| Rate limiting | Fastify rate-limit |

## Repository structure

```text
Monasebty/
├── Monassebty-flutter/
│   ├── lib/
│   │   ├── main.dart        # Application shell and navigation
│   │   ├── design.dart      # Theme, typography, icons, surfaces, and controls
│   │   ├── model.dart       # Venue and planner data models
│   │   ├── api.dart         # Flutter REST API client
│   │   ├── marketplace.dart # Venue discovery and saved venues
│   │   ├── planner.dart     # Wedding dashboard and planning tools
│   │   └── quote.dart       # Quote form and confirmation
│   ├── assets/
│   │   ├── icons/           # SVG interface artwork
│   │   ├── photos/          # Bundled venue and marketing photos
│   │   └── fonts/           # DMSans and Instrument Serif
│   ├── test/
│   │   └── widget_test.dart
│   ├── android/
│   ├── ios/
│   └── web/
└── backend/
    ├── src/
    │   └── server.ts        # Fastify routes and server configuration
    ├── prisma/
    │   ├── schema.prisma
    │   ├── seed.ts
    │   └── migrations/
    ├── docker-compose.yml
    ├── package.json
    └── .env.example
```

## Architecture

```text
Flutter client
  ├── UI screens and navigation
  ├── Shared Plan/ChangeNotifier state
  ├── SharedPreferences offline cache
  └── MonasebtyApi HTTP client
             │
             │ X-Planner-Id + JSON
             ▼
Fastify REST API
  ├── Zod request validation
  ├── Venue, planner, and quote routes
  ├── Helmet, CORS, and rate limiting
  └── Prisma ORM
             │
             ▼
PostgreSQL database
```

At startup, the Flutter app creates or loads an installation-specific UUID in SharedPreferences. It then attempts to load venues and planner data from the API. API failures fall back to the local plan and planning mutations remain available on the device.

The database stores:

- venue and vendor category records;
- saved venues;
- checklist tasks;
- budget items;
- guest groups;
- wedding date;
- quote requests.

## Prerequisites

Choose the platform-specific tools you need:

### Flutter

- Flutter 3.50 or later
- Dart SDK bundled with Flutter
- Android Studio and Android SDK for Android
- Xcode and macOS for iOS
- Chrome for web development

Verify the environment:

```powershell
flutter doctor
flutter --version
dart --version
```

### Backend

- Node.js 20 or later
- npm
- Docker with Docker Compose

Verify them:

```powershell
node --version
npm --version
docker --version
docker compose version
```

## Quick start

Run the database and API:

```powershell
cd "C:\Users\medbe\Desktop\proj\Monassebty Mobile\backend"
Copy-Item .env.example .env
docker compose up -d postgres
npm install
npm run db:generate
npm run db:migrate
npm run db:seed
npm run dev
```

In another terminal, run the Flutter app:

```powershell
cd "C:\Users\medbe\Desktop\proj\Monassebty Mobile\Monassebty-flutter"
flutter pub get
flutter run
```

The API is available at `http://localhost:8080`, and its health endpoint is `http://localhost:8080/health`.

## Running the frontend

Install packages:

```powershell
cd "C:\Users\medbe\Desktop\proj\Monassebty Mobile\Monassebty-flutter"
flutter pub get
```

List available devices:

```powershell
flutter devices
```

Run on a specific device:

```powershell
flutter run -d <device-id>
```

Run on Chrome:

```powershell
flutter run -d chrome
```

Run on an Android emulator:

```powershell
flutter emulators
flutter emulators --launch <emulator-id>
flutter run -d <device-id>
```

Run on iOS from macOS:

```sh
cd Monassebty-flutter
flutter pub get
cd ios
pod install
cd ..
flutter run
```

### Default API URLs

The client selects an API URL based on build mode and platform:

| Platform | Default URL |
| --- | --- |
| Web | `http://localhost:8080/api/v1` |
| Android emulator | `http://10.0.2.2:8080/api/v1` |
| iOS simulator | `http://localhost:8080/api/v1` |

Override the URL with `--dart-define` for physical devices or deployments:

```powershell
flutter run --dart-define=API_BASE_URL=https://api.example.com/api/v1
```

For a physical Android or iOS device, `localhost` and `10.0.2.2` point to the wrong machine. Use a computer LAN IP or an HTTPS deployment URL:

```powershell
flutter run --dart-define=API_BASE_URL=http://192.168.1.25:8080/api/v1
```

## Running the backend

Copy the environment template:

```powershell
cd "C:\Users\medbe\Desktop\proj\Monassebty Mobile\backend"
Copy-Item .env.example .env
```

Start PostgreSQL:

```powershell
docker compose up -d postgres
docker compose ps
docker compose logs -f postgres
```

Install dependencies and initialize Prisma:

```powershell
npm install
npm run db:generate
npm run db:migrate
npm run db:seed
```

Development server with file watching:

```powershell
npm run dev
```

Stop local infrastructure:

```powershell
docker compose down
```

To also remove the PostgreSQL volume:

```powershell
docker compose down -v
```

Do not use `down -v` if you need to preserve local planning or quote data.

### Backend environment variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `DATABASE_URL` | Example local PostgreSQL URL | PostgreSQL connection string |
| `HOST` | `0.0.0.0` | API bind address |
| `PORT` | `8080` | API listen port |
| `CORS_ORIGINS` | Empty | Comma-separated browser origins; empty allows local/development origins |
| `LOG_LEVEL` | `info` | Fastify and application log level |

Example local `.env`:

```dotenv
DATABASE_URL="postgresql://monasebty:monasebty@localhost:5432/monasebty?schema=public"
HOST="0.0.0.0"
PORT="8080"
CORS_ORIGINS=""
LOG_LEVEL="info"
```

## API configuration

All application JSON routes use `/api/v1`. Planner and quote routes require:

```text
X-Planner-Id: <installation UUID>
```

To point the app at the API, use:

```powershell
flutter run --dart-define=API_BASE_URL=https://api.example.com/api/v1
```

The API URL must be reachable from the device or browser running the app.

## API overview

| Method | Path | Description |
| --- | --- | --- |
| `GET` | `/health` | API process health check |
| `GET` | `/api/v1/venues` | Search and filter venues |
| `GET` | `/api/v1/venues/:id` | Get one venue |
| `GET` | `/api/v1/vendor-categories` | List vendor categories |
| `GET` | `/api/v1/planner` | Load or initialize the planner |
| `PUT` | `/api/v1/planner` | Replace planner data |
| `GET` | `/api/v1/quote-requests` | List requests for the planner |
| `POST` | `/api/v1/quote-requests` | Create a quote request |

Venue search supports:

```text
query=<text>
capacity=any|small|medium|large
minPrice=<integer>
maxPrice=<integer>
```

Example request:

```powershell
Invoke-RestMethod "http://localhost:8080/api/v1/venues?capacity=medium"
```

Example planner replacement:

```json
{
  "date": "2027-05-17",
  "saved": ["riad"],
  "tasks": [true, false, false, false],
  "budget": {
    "Venue": 30000,
    "Catering": 35000,
    "Photography": 10000
  },
  "groups": {
    "Family": 80,
    "Friends": 50,
    "Other guests": 20
  }
}
```

Example quote request:

```json
{
  "venue": "riad",
  "date": "2027-05-17",
  "guests": 120,
  "email": "couple@example.com",
  "message": "We need an evening ceremony and dinner."
}
```

The API validates request bodies, venue capacity, UUID headers, dates, ranges, and maximum field lengths.

## Offline behavior and data storage

The Flutter app stores a local JSON snapshot with:

- random `X-Planner-Id` UUID;
- saved venue IDs;
- checklist state;
- budget estimates;
- guest groups;
- wedding date;
- quote requests.

If the API is unavailable:

- saved venues and planning changes remain on the device;
- existing local requests remain visible;
- quote submission still confirms locally;
- planner changes are retried when the API becomes available.

If local state and remote state differ, startup behavior depends on whether a local snapshot already exists. When a local snapshot exists, the app sends it to the API and then loads the server result. API errors are logged locally and do not prevent the app from opening.

### Data model

Prisma relationships include:

- `Planner` → saved venues;
- `Planner` → checklist tasks;
- `Planner` → budget items;
- `Planner` → guest groups;
- `Planner` → quote requests;
- `Venue` → quote requests;
- cascaded deletion for dependent planner records.

## Testing and quality checks

### Flutter checks

```powershell
cd "C:\Users\medbe\Desktop\proj\Monassebty Mobile\Monassebty-flutter"
flutter analyze
flutter test
flutter test test\widget_test.dart
flutter build web
```

The widget test suite covers:

- venue discovery;
- capacity filtering;
- saving venues;
- quote validation;
- quote tracking;
- narrow-phone layout;
- checklist updates;
- budget updates;
- guest count updates.

### Backend checks

```powershell
cd "C:\Users\medbe\Desktop\proj\Monassebty Mobile\backend"
npm run build
```

Validate the API manually:

```powershell
Invoke-RestMethod "http://localhost:8080/health"
Invoke-RestMethod "http://localhost:8080/api/v1/venues"
```

## Building for production

### Android APK

```powershell
cd "C:\Users\medbe\Desktop\proj\Monassebty Mobile\Monassebty-flutter"
flutter build apk --release --dart-define=API_BASE_URL=https://api.example.com/api/v1
```

The release APK is generated under `build/app/outputs/flutter-apk/`.

### Android App Bundle

```powershell
flutter build appbundle --release --dart-define=API_BASE_URL=https://api.example.com/api/v1
```

The bundle is generated under `build/app/outputs/bundle/release/`.

### Web

```powershell
flutter build web --release --dart-define=API_BASE_URL=https://api.example.com/api/v1
```

Deploy `build/web/` to a static hosting provider. The API must allow the deployed web origin through `CORS_ORIGINS`.

### iOS

On macOS:

```sh
cd Monassebty-flutter
flutter build ios --release --dart-define=API_BASE_URL=https://api.example.com/api/v1
```

Then open `ios/Runner.xcworkspace` in Xcode for signing and App Store submission.

### Backend

```powershell
cd "C:\Users\medbe\Desktop\proj\Monassebty Mobile\backend"
npm run build
npm run db:generate
npm run db:migrate
npm start
```

In production, set the real `DATABASE_URL`, `CORS_ORIGINS`, and `LOG_LEVEL` as deployment environment variables. `npm start` runs `node dist/src/server.js`.

## Security and privacy

Before production use:

- replace planner UUID headers with real user authentication;
- authorize each planner, quote request, and mutation by account;
- use HTTPS for the Flutter API URL and database connection;
- restrict `CORS_ORIGINS` to exact deployed origins;
- configure database TLS and network restrictions;
- rotate database credentials;
- add privacy terms, consent, retention, and deletion policies;
- avoid storing or logging unnecessary email and quote message data;
- add server-side ownership checks for every planner resource;
- add monitoring and backup procedures.

The current planner ID is not an authentication credential. Anyone who knows another installation's UUID can potentially read or modify that planner if they call the API directly.

## Known demo limitations

- Only two venues are part of the sample directory.
- Vendor category listings contain no real vendor records.
- Quote requests are saved, but no email or vendor notification is sent.
- The app does not confirm vendor availability.
- A profile is shown as demo UI and has no account system.
- Language preference is display-only.
- Remote and local conflict resolution is intentionally simple.
- There is no password, session, role, or per-user authorization system.
- There are no analytics, payment, booking, or cancellation flows.

## Troubleshooting

### Flutter cannot connect to the API

Check that:

- Docker PostgreSQL is running;
- the API listens on port `8080`;
- `/health` responds;
- the physical device can reach the API host;
- `API_BASE_URL` includes `/api/v1`;
- CORS includes the web origin.

### Android emulator returns connection refused

Use `10.0.2.2` instead of `localhost`:

```powershell
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8080/api/v1
```

### PostgreSQL container does not start

Inspect its status and logs:

```powershell
docker compose ps
docker compose logs postgres
docker compose down
docker compose up -d postgres
```

### Prisma migration or client errors

Regenerate the client and apply migrations:

```powershell
npm run db:generate
npm run db:migrate
```

For a fresh local database:

```powershell
docker compose down -v
docker compose up -d postgres
npm run db:migrate
npm run db:seed
```

### Flutter dependency or build cache issues

```powershell
flutter clean
flutter pub get
flutter pub upgrade
```

## License and attribution

The bundled font files include their OFL license text:

- [DMSans license](Monassebty-flutter/assets/fonts/DMSans-OFL.txt)
- [Instrument Serif license](Monassebty-flutter/assets/fonts/InstrumentSerif-OFL.txt)

The app includes locally bundled icon and photo artwork. Confirm source and usage rights before commercial distribution.
