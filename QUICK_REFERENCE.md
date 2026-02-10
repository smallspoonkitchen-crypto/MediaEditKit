# QUICK REFERENCE CARD
## MediaKit - Essential Information at a Glance

---

## 📱 APP BASICS

**Name:** MediaKit  
**Category:** Tools / Productivity  
**Target:** India-first, global expansion  
**Timeline:** 6-8 weeks (solo developer)  
**Min SDK:** 26 (Android 8.0)  
**Target SDK:** 34 (Android 14)  

---

## 🛠️ TECH STACK (COPY-PASTE READY)

### build.gradle.kts (app level)

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("com.google.dagger.hilt.android")
    id("com.google.devtools.ksp")
}

android {
    namespace = "com.mediakit.app"
    compileSdk = 34
    
    defaultConfig {
        applicationId = "com.mediakit.app"
        minSdk = 26
        targetSdk = 34
        versionCode = 1
        versionName = "1.0.0"
    }
    
    buildFeatures {
        compose = true
    }
    
    composeOptions {
        kotlinCompilerExtensionVersion = "1.5.8"
    }
}

dependencies {
    // Compose BOM
    implementation(platform("androidx.compose:compose-bom:2024.01.00"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.activity:activity-compose:1.8.2")
    
    // Hilt
    implementation("com.google.dagger:hilt-android:2.50")
    ksp("com.google.dagger:hilt-compiler:2.50")
    implementation("androidx.hilt:hilt-navigation-compose:1.1.0")
    
    // Room
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    ksp("androidx.room:room-compiler:2.6.1")
    
    // WorkManager
    implementation("androidx.work:work-runtime-ktx:2.9.0")
    
    // FFmpeg-Kit
    implementation("com.arthenica:ffmpeg-kit-min:6.0-2")
    
    // Coil (image loading)
    implementation("io.coil-kt:coil-compose:2.5.0")
    
    // Google Sign-In
    implementation("com.google.android.gms:play-services-auth:20.7.0")
    implementation("androidx.credentials:credentials:1.2.0")
    implementation("androidx.credentials:credentials-play-services-auth:1.2.0")
    
    // Google Play Billing
    implementation("com.android.billingclient:billing-ktx:6.1.0")
    
    // AdMob
    implementation("com.google.android.gms:play-services-ads:22.6.0")
    
    // Navigation
    implementation("androidx.navigation:navigation-compose:2.7.6")
    
    // Lifecycle
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.7.0")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.7.0")
}
```

---

## 📂 PROJECT STRUCTURE (QUICK REFERENCE)

```
app/src/main/java/com/mediakit/app/
├── data/
│   ├── local/
│   │   ├── database/         # Room DB
│   │   ├── preferences/      # Encrypted SharedPrefs
│   │   └── storage/          # MediaStore, Cache
│   ├── repository/           # Repositories
│   └── worker/               # WorkManager workers
├── domain/
│   ├── model/                # Data models
│   ├── usecase/              # Business logic
│   └── repository/           # Repository interfaces
├── presentation/
│   ├── ui/                   # Screens & ViewModels
│   ├── navigation/           # NavGraph
│   └── theme/                # Material 3 theme
├── core/
│   ├── ffmpeg/               # FFmpeg executor
│   ├── util/                 # Utilities
│   ├── analytics/            # Analytics
│   └── ads/                  # AdMob
└── di/                       # Hilt modules
```

---

## 🎨 MATERIAL 3 COLORS (COPY-PASTE)

```kotlin
// Color.kt
val Purple80 = Color(0xFFBB86FC)
val PurpleGrey80 = Color(0xFFCCC2DC)
val Pink80 = Color(0xFFEFB8C8)

val Purple40 = Color(0xFF6200EE)
val PurpleGrey40 = Color(0xFF625b71)
val Pink40 = Color(0xFF7D5260)
```

---

## 🔧 FFMPEG COMMANDS (QUICK REFERENCE)

### Audio Cutter
```bash
ffmpeg -i input.mp3 -ss 10 -to 30 -c copy output.mp3
```

### Audio Joiner
```bash
# Create concat.txt:
# file 'audio1.mp3'
# file 'audio2.mp3'
ffmpeg -f concat -safe 0 -i concat.txt -c copy output.mp3
```

### Video Cutter
```bash
ffmpeg -i input.mp4 -ss 10 -to 30 -c copy output.mp4
```

### Video Compressor (WhatsApp)
```bash
ffmpeg -i input.mp4 -vf "scale=-2:720" -c:v libx264 -b:v 500k -c:a aac -b:a 96k -movflags +faststart output.mp4
```

### Video to Audio
```bash
ffmpeg -i input.mp4 -vn -c:a copy output.mp3
```

### Images to Video (Simple)
```bash
ffmpeg -framerate 1/5 -i img%d.jpg -i audio.mp3 -c:v libx264 -c:a aac -shortest output.mp4
```

---

## 📋 PERMISSIONS (AndroidManifest.xml)

```xml
<!-- Media permissions (API 33+) -->
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
<uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
<uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />

<!-- Legacy storage (API < 33) -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="28" />

<!-- Network -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<!-- Background processing -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.WAKE_LOCK" />

<!-- Notifications (API 33+) -->
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
```

---

## 💰 PRICING (PLAY CONSOLE)

### In-App Products

| Product ID | Type | Price (INR) | Price (USD) |
|------------|------|-------------|-------------|
| `pro_lifetime` | In-App Purchase | ₹299 | $3.50 |
| `pro_monthly` | Subscription | ₹49/month | $0.60/month |
| `pro_yearly` | Subscription | ₹399/year | $4.80/year |

---

## 📊 KEY METRICS (TARGET)

| Metric | Week 1-2 | Month 1 | Month 3 |
|--------|----------|---------|---------|
| **Installs** | 100 | 1,000 | 10,000 |
| **D1 Retention** | 60% | 50% | 40% |
| **D7 Retention** | - | 40% | 30% |
| **Exports/User** | 1 | 3 | 5 |
| **Pro Conversion** | - | 1% | 2% |
| **Rating** | - | 4.0+ | 4.2+ |

---

## 🚨 COMMON ERRORS & FIXES

### FFmpeg Error: "No such file or directory"
```kotlin
// ❌ Wrong
val path = "/storage/emulated/0/file.mp3"

// ✅ Correct (use content URI)
val path = context.contentResolver.openFileDescriptor(uri, "r")?.use {
    "/proc/self/fd/${it.fd}"
}
```

### WorkManager Not Running
```kotlin
// ✅ Add constraints
val constraints = Constraints.Builder()
    .setRequiredNetworkType(NetworkType.NOT_REQUIRED)
    .setRequiresBatteryNotLow(true)
    .build()

val workRequest = OneTimeWorkRequestBuilder<ExportWorker>()
    .setConstraints(constraints)
    .build()
```

### Permission Denied
```kotlin
// ✅ Request at runtime
val launcher = rememberLauncherForActivityResult(
    ActivityResultContracts.RequestPermission()
) { isGranted ->
    if (isGranted) { /* proceed */ }
}

if (ContextCompat.checkSelfPermission(context, permission) != PERMISSION_GRANTED) {
    launcher.launch(permission)
}
```

---

## 🔗 ESSENTIAL LINKS

### Documentation
- [Jetpack Compose](https://developer.android.com/jetpack/compose)
- [FFmpeg-Kit Android](https://github.com/arthenica/ffmpeg-kit)
- [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)
- [Google Play Billing](https://developer.android.com/google/play/billing)
- [Material 3](https://m3.material.io/)

### Tools
- [Play Console](https://play.google.com/console)
- [AdMob](https://admob.google.com/)
- [Firebase Console](https://console.firebase.google.com/)

### Support
- [Stack Overflow](https://stackoverflow.com/questions/tagged/android)
- [Android Developers Slack](https://developer.android.com/community)
- [r/androiddev](https://reddit.com/r/androiddev)

---

## ✅ PRE-LAUNCH CHECKLIST (QUICK)

- [ ] All MVP features working
- [ ] Tested on Android 8, 10, 12, 14
- [ ] Tested on 2GB RAM device
- [ ] No critical bugs
- [ ] App icon (512x512)
- [ ] Screenshots (5-8)
- [ ] Privacy policy published
- [ ] Play Console filled
- [ ] Signed AAB generated
- [ ] Internal testing (5+ testers)
- [ ] Submit to Play Store

---

## 🎯 DAILY DEVELOPMENT ROUTINE

### Morning (2-3 hours)
1. Pick 1-2 tasks from `DEVELOPMENT_TASKS.md`
2. Implement features
3. Test on real device

### Afternoon (2-3 hours)
1. Continue implementation
2. Fix bugs
3. Commit to Git

### Evening (1 hour)
1. Review progress
2. Update task list
3. Plan next day

### Weekly (Friday)
1. Test all features end-to-end
2. Fix critical bugs
3. Deploy to internal testing (if ready)

---

## 💡 PRO TIPS

### 1. Start Simple
- Build audio cutter first (simplest)
- Test FFmpeg early
- Don't optimize prematurely

### 2. Test on Real Devices
- Emulator ≠ real device
- Test on low-end device (2GB RAM)
- Test offline scenarios

### 3. Version Control
- Commit after each task
- Use meaningful commit messages
- Create branches for features

### 4. User Feedback
- Internal testing track (5-10 testers)
- Listen to feedback
- Fix critical bugs fast

### 5. Play Store
- Read policies carefully
- Write clear privacy policy
- Respond to reviews quickly

---

## 🆘 EMERGENCY CONTACTS

**Play Store Rejection:**
- Play Console → Help & Feedback
- Response: 24-48 hours

**Billing Issues:**
- Play Console → Billing Support
- Response: 24-48 hours

**Critical Bug:**
- Fix immediately
- Release hotfix
- Notify users via Play Console

---

## 📝 QUICK NOTES SPACE

Use this space for your own notes:

```
TODO:
- [ ] 
- [ ] 
- [ ] 

BLOCKERS:
- 

LEARNINGS:
- 

NEXT STEPS:
- 
```

---

**Keep this file open while developing!**

**Document Version:** 1.0  
**Last Updated:** 2026-02-09
