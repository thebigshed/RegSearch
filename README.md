# RegSearch

Finds a vehicle from a partly-read number plate: photograph or type the plate, and wildcard characters are expanded and checked against the DVLA.

## What it does

- Takes a photo with the camera and reads the plate text with ML Kit text recognition, or you type it in.
- Unknown characters (`?`) are expanded into candidate plates for the current, prefix and suffix UK formats, or by brute force (`generatePlates`, `generateBruteForce`).
- Each candidate is looked up with OkHttp against the DVLA vehicle enquiry API. Matches (registration, make, colour) are listed in a RecyclerView, and you can filter by make or colour.

```mermaid
flowchart LR
  CAM["Camera photo"] --> OCR["ML Kit text recognition"] --> PAT["Plate pattern with ? wildcards"]
  TYPE["Typed plate"] --> PAT
  PAT --> GEN["Generate candidate plates"] --> DVLA["DVLA VES lookups"] --> LIST["Matching vehicles"]
```

This needs a DVLA Vehicle Enquiry Service API key.

## Requirements

- Android Studio (or the Gradle wrapper with a JDK 17+)
- minSdk 24, targetSdk 36

Built with Kotlin and Jetpack Compose. Application ID: `com.example.reg_search`.

### Permissions

- `CAMERA`
- `INTERNET`

## Build and run

```sh
./gradlew assembleDebug        # APK in app/build/outputs/apk/debug/
./gradlew installDebug         # install on a connected device
```

Or open the folder in Android Studio and press Run.

## Project layout

```
app/src/main/
java/com/example/reg_search/MainActivity.kt
java/com/example/reg_search/VehicleAdapter.kt
```

## Licence

Private, all rights reserved.
