## Real-Time Event Management App (Flutter + Firebase)

This project implements the requirements from `app_requirement.md`: a real-time event management system with role-based access (admin vs user), media upload, offline support, and complex UI states/animations.

### Tech Stack
- **Frontend**: Flutter 3.x, **Riverpod** for state management
- **Backend**: **Firebase** (Firebase Auth, Cloud Firestore, Firebase Storage, Firebase Cloud Messaging)
- **Offline cache**: Hive
- **Media**: `image_picker`, `video_compress`, `video_player`, `carousel_slider`

---

## 1. Getting Started

1. **Create a Flutter project** (if you haven't already):
   ```bash
   flutter create event_manager_app
   cd event_manager_app
   ```

2. Replace the generated files with the ones from this repository:
   - Overwrite `pubspec.yaml` with the provided one.
   - Replace the `lib/` folder with the provided `lib/` folder.
   - Copy this `README.md` and `app_requirement.md` into the project root.

3. Run:
   ```bash
   flutter pub get
   ```

4. **Configure Firebase**:
   - Create a Firebase project in the Firebase console.
   - Enable **Email/Password** and (optionally) **Google** sign-in in Firebase Auth.
   - Create a **Cloud Firestore** database in production mode.
   - Enable **Firebase Storage** and **Firebase Cloud Messaging**.
   - Add Android/iOS apps and download:
     - `android/app/google-services.json`
     - `ios/Runner/GoogleService-Info.plist`
   - Add `firebase_core` initialization code (already wired in `main.dart`) and run:
     ```bash
     flutterfire configure
     ```

---

## 2. Architecture Overview

- **Entry point**: `lib/main.dart`
  - Initializes Firebase and Hive.
  - Sets up Riverpod (`ProviderScope`) and routes.
  - Listens to auth state and routes to either `AuthScreen` or `HomeScreen`.

- **State management**: Riverpod
  - `auth_controller.dart` – handles sign in/out, role resolution (admin vs user).
  - `event_controller.dart` – handles CRUD for events, upload workflows, and sync.
  - `event_stream_provider.dart` – exposes real-time Firestore streams for events.

- **Data layer**:
  - `models/event.dart` – event model with JSON serialization.
  - `models/user_role.dart` – enum & helpers for admin/user.
  - `repositories/auth_repository.dart` – wraps `firebase_auth`.
  - `repositories/event_repository.dart` – wraps Firestore for event CRUD and real-time snapshots.
  - `repositories/media_repository.dart` – wraps Storage, upload & compression logic.
  - `repositories/offline_cache_repository.dart` – wraps Hive for offline caching.

- **UI layer** (`lib/presentation/`):
  - `auth/auth_screen.dart` – email/password auth, optional Google.
  - `home/home_screen.dart` – bottom/tab navigation for events, analytics, profile.
  - `events/events_page.dart` – tabs for Upcoming / Ongoing / Completed.
  - `events/event_detail_page.dart` – carousel, video player, countdown, "Mark Interested".
  - `events/admin_event_editor_page.dart` – admin-only event editor + image/video upload.
  - `analytics/analytics_page.dart` – simple stats (events per status, attendees, interested).

---

## 3. State Management Explanation

- **Riverpod** is used as follows:
  - `Provider` / `FutureProvider` / `StreamProvider` for **read-only** Firestore streams and fetched data.
  - `StateNotifierProvider` for **mutable state** such as:
    - Authentication status and current user role.
    - Event editor (selected images, video, upload progress).
    - Offline sync status and pending actions.
  - This separation keeps business logic away from UI widgets; widgets simply `watch` providers.

---

## 4. Offline Sync Logic

- **Firestore Offline**:
  - Firestore’s built-in offline persistence is used so reads/writes are cached and auto-synced.
  - The app still exposes explicit offline state using Hive to be more transparent to the user.

- **Hive Cache**:
  - Events are mirrored into a `Hive` box.
  - When the app starts:
    - Load cached events from Hive immediately for instant UI.
    - Then start Firestore real-time streams; when updates arrive they update both in-memory state and the Hive cache.
  - When offline:
    - Event list/detail uses the last cached data.
    - “Mark Interested” and admin updates are stored as **queued actions** in Hive.

- **Sync on reconnect**:
  - A small sync service listens to connectivity changes.
  - When connection is restored, queued actions are replayed against Firestore in order.
  - On success, queued items are removed from Hive.

---

## 5. Event Data Model (Firestore)

- Collection: `events`
  - Fields:
    - `id` (document id)
    - `title`
    - `description`
    - `location`
    - `startTime` (Timestamp)
    - `endTime` (Timestamp)
    - `createdBy` (uid)
    - `images` (array of Storage URLs)
    - `videoUrl` (string, nullable)
    - `attendeesCount` (int)
    - `status` (string: `upcoming` / `ongoing` / `completed`)

- Collection: `user_interests`
  - Documents keyed by user id, with per-event interest flags if needed.

---

## 6. Running the App

After configuring Firebase and replacing the files:

```bash
flutter pub get
flutter run
```

Use:
- `user@example.com` → role = user
- `someone@admin.com` → role = admin (based on email suffix `@admin.com` in `auth_controller.dart`).

Admins can create/edit/delete events and upload media; users can browse and mark interest.


