# Monoposto Pit Wall — Native Android App (Kotlin)

Real Android app with live **MediaProjection** screen capture, a draggable floating HUD overlay drawn directly on top of Monoposto, **TextToSpeech** team radio (`BOX, BOX`), a **24-track setup tuner** (Wing, Brake Balance, Aero Balance, Suspension), and a **Mistake Coach** that tracks errors and prescribes setup + driving fixes.

## How to Build & Install on Your Phone

1. Extract `MonopostoRaceEngineer-Android.zip` on a PC with **Android Studio** (Hedgehog / Iguana / Jellyfish or newer).
2. Click **Open** in Android Studio and select the `MonopostoRaceEngineer` folder.
3. Let Gradle sync finish (requires internet on first open to download AndroidX/Material libraries).
4. Connect your Android phone with **USB Debugging** enabled, or generate an APK via **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Install and open **Monoposto Pit Wall** on your phone.
6. Tap **Start Live Overlay**:
   - Allow **Display over other apps** when prompted.
   - Allow **Notifications** (Android 13+).
   - Tap **Start Now** on the Screen Capture consent dialog.
7. Launch **Monoposto**. The draggable mini-HUD stays on top while you race and announces `"BOX, BOX"` when red warnings appear.

## Customizing HUD Scan Coordinates

In `RaceEngineerEngine.kt`, adjust the two normalized screen regions (`0.0f` to `1.0f`) if your phone aspect ratio places Monoposto's tire indicator or sky slightly differently:
- `tireStats`: defaults to bottom-right (`left = 0.78f, top = 0.72f, right = 0.96f, bottom = 0.94f`)
- `skyStats`: defaults to top-right (`left = 0.65f, top = 0.04f, right = 0.95f, bottom = 0.22f`)

## Included Files
- `MainActivity.kt` — Setup tuner, mistake coach, and permission flow
- `OverlayService.kt` — Foreground `MediaProjection` capture + floating overlay + voice radio
- `RaceEngineerEngine.kt` — Live frame analyzer (tire warning color + sky brightness heuristic)
- `TrackData.kt` — All 24 Monoposto circuits with dry/damp/wet & understeer/oversteer tuning
- `MistakeCoach.kt` — Error logger with persistent `SharedPreferences` counts and fix engine
