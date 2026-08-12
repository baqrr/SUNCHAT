# SUN CHAT — Supabase Edition

Connected to the SUN Supabase project.

## Backend
- Supabase Auth (email/password)
- PostgreSQL tables: profiles, conversations, conversation_members, messages
- Row Level Security enabled
- Realtime enabled for `messages`
- Storage buckets planned/managed in Supabase Dashboard: `avatars`, `chat-media`
- Android uses the Supabase Kotlin SDK, not Firebase.

## Build
Requirements: Android Studio, JDK 17, Android SDK 36.

1. Open this folder in Android Studio.
2. Keep `local.properties` on your machine. It contains the Supabase project URL and publishable key and is ignored by Git.
3. Sync Gradle.
4. Build → Generate App Bundles or APKs → Generate APKs.

APK: `app/build/outputs/apk/debug/app-debug.apk`

## GitHub
Do NOT commit `local.properties`.

```bash
git init
git add .
git commit -m "SUN CHAT Supabase"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/SUN-CHAT.git
git push -u origin main
```

## Notes
This is the Supabase-connected foundation. The current UI has account creation/login and a Realtime chat foundation. Media upload, private-chat discovery, groups, push notifications, and production call signaling still need their dedicated UI/backend flows.


## Phone-only GitHub → APK flow

This repository includes `.github/workflows/build-apk.yml`. You can upload the folder from a phone to GitHub and let GitHub Actions build the APK in the cloud.

1. Create a GitHub repository named `SUN-CHAT`.
2. Upload all files/folders from this project, including `.github/workflows/build-apk.yml`.
3. Open GitHub → Actions.
4. Select **Build SUN CHAT APK**.
5. Tap **Run workflow** if it is not already running.
6. Open the completed workflow run.
7. Under **Artifacts**, download `SUN-CHAT-debug-apk`.
8. Extract the artifact and install `app-debug.apk` on Android.

### Message retention
Supabase is configured to keep only the newest 10 messages in each conversation. When message 11 arrives, the oldest message is deleted automatically. The Android chat also requests only the newest 10 rows.

### Media
Avatar and chat-media buckets are intentionally postponed for now, as requested.


## Supabase connection
The Android build contains the provided Supabase Project URL and anonymous client key as a fallback so the GitHub Actions APK can connect without local.properties. The key is an `anon` client key, not a service-role secret. Keep Row Level Security enabled.
