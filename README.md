# EQ Event Android SDK

**Version:** 1.0.0

Event management and location tracking SDK for Android applications.

---

## Overview

EQ Event SDK provides powerful features for building event-based applications with real-time location tracking, user management, interactive maps, and chat.

---

## Choose Your SDK

| | sdk-core-release.aar | sdk-ui-release.aar |
|-|---------------------|-------------------|
| **Size** | 95 KB | 788 KB |
| **Use case** | Custom UI — bring your own screens | Rapid integration with pre-built UI |
| **Includes** | Auth, repositories, location services | Everything in Core + ready-to-use Activities |

---

## Requirements

| Requirement | Version |
|-------------|---------|
| Android SDK | API 26+ (Android 8.0+) |
| Target SDK | API 35 |
| Java | 17 |
| Gradle | 8.0+ |
| Android Studio | Hedgehog (2023.1.1) or later |
| Firebase BOM | 32.7.4 |
| Mapbox SDK | 11.14.1 |

---

## Installation

### Step 1 — Add AAR to your project

Copy the AAR file into your project:

```
your-project/
  app/
    libs/
      sdk-core-release.aar   ← Core only
      sdk-ui-release.aar     ← Full UI solution
```

### Step 2 — Add dependencies in `app/build.gradle`

```gradle
dependencies {
    // Option 1: Core only (data layer)
    implementation files('libs/sdk-core-release.aar')

    // Option 2: Full UI solution
    implementation files('libs/sdk-ui-release.aar')

    // Required — Firebase
    implementation platform('com.google.firebase:firebase-bom:32.7.4')
    implementation 'com.google.firebase:firebase-auth-ktx'
    implementation 'com.google.firebase:firebase-firestore-ktx'
    implementation 'com.google.firebase:firebase-storage-ktx'
    implementation 'com.google.firebase:firebase-messaging-ktx'

    // Required — Mapbox
    implementation 'com.mapbox.maps:android:11.14.1'
}
```

### Step 3 — Initialize SDK in Application class

```java
public class MyApplication extends Application {
    @Override
    public void onCreate() {
        super.onCreate();

        SDKConfig sdkConfig = new SDKConfig.Builder()
            .mapboxAccessToken(getString(R.string.mapbox_access_token))
            .enableCrashlytics(true)
            .enableAnalytics(true)
            .build();

        EQMeetUpSDK.initialize(this, sdkConfig);
    }
}
```

### Step 4 — Configure Firebase

Add your `google-services.json` to `app/` folder.

---

## Usage

### SDK-Core Example

```java
// Fetch all events
EventRepository.getAllEvents()
    .thenAccept(events -> {
        for (EQEvent event : events) {
            Log.d("SDK", "Event: " + event.getTitle());
        }
    });

// Register user
UserAuthenticator.registerUsingEmailPassword(name, email, password)
    .thenAccept(userDetail -> {
        Log.d("SDK", "Registered: " + userDetail.getName());
    });

// Get current user
UserRepository.getUser(userId)
    .thenAccept(user -> {
        Log.d("SDK", "User: " + user.getEmail());
    });
```

### SDK-UI Example

```java
// Launch full app
EQUILauncher.launchApp(context);

// Launch login only
AuthLauncher.launchLogin(context, callback);

// Launch events
EventsLauncher.launchHome(context, eventCallback);

// Launch map
MapLauncher.launchMap(context, navigationCallback);

// Launch chat
ChatLauncher.launchChatGroups(context, chatCallback);
```

---

## Package Verification

```
sdk-core-release.aar: 46ba34a69a9f8b620f855fbbd33c91b590b7c6555d380d1627cea5301d9e7301
sdk-ui-release.aar:   10e488ea8acbdf71354d8fabb87843aa2d09f146a6f5d12a30d95d69b6a22cd8
```

---

## Release History

| Version | Date | Notes |
|---------|------|-------|
| v1.0.0 | 2026-03-18 | Initial public release |

---

## Support

- **Email:** support@eq-event.com
- **Response Time:** Within 24 hours