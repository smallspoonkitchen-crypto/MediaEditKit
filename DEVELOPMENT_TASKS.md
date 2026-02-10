# DEVELOPMENT TASK BREAKDOWN
## Phase-Wise Implementation Plan

---

## OVERVIEW

**Total Timeline:** 6-8 weeks (solo developer)  
**Methodology:** Agile sprints (1-week sprints)  
**Testing Strategy:** Manual testing + Play Store internal testing track  

---

## PHASE 1: PROJECT SETUP & FOUNDATION (Week 1)

### Sprint 1.1: Project Initialization

**Tasks:**

- [ ] **TASK-001: Create Android Project**
  - Create new Android Studio project (Kotlin, Jetpack Compose)
  - Package name: `com.mediakit.app` (or your choice)
  - Min SDK: 26 (Android 8.0)
  - Target SDK: 34 (Android 14)
  - **Estimate:** 1 hour
  - **Dependencies:** None

- [ ] **TASK-002: Setup Version Catalog**
  - Create `gradle/libs.versions.toml`
  - Define all dependency versions
  - **Estimate:** 1 hour
  - **Dependencies:** TASK-001

- [ ] **TASK-003: Add Core Dependencies**
  - Jetpack Compose (BOM 2024.01.00)
  - Hilt (2.50)
  - Room (2.6.1)
  - WorkManager (2.9.0)
  - FFmpeg-Kit (6.0-2)
  - Coil (2.5.0)
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-002

- [ ] **TASK-004: Setup Hilt**
  - Add Hilt Gradle plugin
  - Create `@HiltAndroidApp` application class
  - Create base modules (AppModule, DatabaseModule)
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-003

- [ ] **TASK-005: Setup Material 3 Theme**
  - Create `Color.kt`, `Theme.kt`, `Type.kt`
  - Define light/dark color schemes
  - Setup dynamic colors (Android 12+)
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-003

- [ ] **TASK-006: Create Module Structure**
  - Create packages: `data`, `domain`, `presentation`, `core`, `di`
  - Create subpackages as per architecture doc
  - **Estimate:** 1 hour
  - **Dependencies:** TASK-001

- [ ] **TASK-007: Setup Git Repository**
  - Initialize Git
  - Create `.gitignore` (exclude `local.properties`, `keystore`)
  - Create `README.md`
  - First commit
  - **Estimate:** 1 hour
  - **Dependencies:** TASK-001

**Total Sprint 1.1:** ~11 hours (~2 days)

---

## PHASE 2: AUTHENTICATION & NAVIGATION (Week 2) ⚠️ **UPDATED**

### Sprint 2.1: Google Sign-In (Optional at First Launch)

**Tasks:**

- [ ] **TASK-008: Setup Google Sign-In**
  - Add Google Sign-In dependency
  - Create Firebase project (for OAuth client ID)
  - Add `google-services.json`
  - Configure OAuth consent screen
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-003

- [ ] **TASK-009: Create UserRepository with Login State Management** ⚠️ **UPDATED**
  - Implement Google One Tap sign-in
  - Handle sign-in result
  - Hash user ID (SHA-256) before storing
  - Store hashed user ID in encrypted SharedPreferences
  - Implement `isLoggedIn()` method
  - Implement `getUserId()` method
  - Implement `signOut()` method
  - **Estimate:** 5 hours
  - **Dependencies:** TASK-008

- [ ] **TASK-009a: Create UserPreferences with Welcome State** ⚠️ **NEW**
  - Implement `hasSeenWelcome()` method
  - Implement `markWelcomeSeen()` method
  - Store login status separately from user ID
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-009

- [ ] **TASK-010: Create Welcome Screen with Skip Option** ⚠️ **UPDATED**
  - Design welcome UI (logo, 3 features, 2 buttons)
  - Implement "Continue with Google" button (primary)
  - Implement "Skip for now" button (text-only)
  - Add explanation text: "Login helps restore purchases across devices"
  - Handle both sign-in and skip flows
  - **Estimate:** 5 hours
  - **Dependencies:** TASK-009a

- [ ] **TASK-010a: Create WelcomeViewModel** ⚠️ **NEW**
  - Handle sign-in flow
  - Handle skip flow (mark welcome seen, navigate to home)
  - Manage UI state (Idle, Loading, Success, Error)
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-010

- [ ] **TASK-011: Create Splash Screen** ⚠️ **UPDATED**
  - Implement splash screen (Android 12+ API)
  - Check if welcome screen has been seen
  - Navigate to Welcome (if not seen) or Home (if seen)
  - Do NOT check login status at splash
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-010a

### Sprint 2.2: Navigation

**Tasks:**

- [ ] **TASK-012: Setup Navigation**
  - Add Navigation Compose dependency
  - Create `Screen.kt` (sealed class for routes)
  - Create `NavGraph.kt`
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-003

- [ ] **TASK-013: Create Home Screen (Empty State)**
  - Create `HomeScreen.kt` composable
  - Add top bar with logo, settings, upgrade button
  - Add placeholder tool cards
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-012

- [ ] **TASK-014: Create ToolCard Component**
  - Reusable tool card composable
  - Icon, title, onClick handler
  - Material 3 styling
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-013

**Total Sprint 2.2:** ~9 hours

### Sprint 2.3: UI Framework & Core Screens (Jetpack Compose) ⚠️ **NEW**

**Tasks:**

- [ ] **TASK-014a: UI Design System & WindowSizeClass**
  - Implement `WindowSizeClass` calculation in MainActivity
  - Define `Dimens.kt` for responsive spacing (phone vs tablet)
  - Create `AppTopBar` and `PrimaryButton` components
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-005

- [ ] **TASK-014b: Create Generic Tool Screen Templates**
  - Create `BaseToolScreen` configurable composable
  - params: `content`, `bottomBar`, `previewContent`, `controlsContent`
  - Implement two-pane layout for Tablets (Landscape)
  - **Estimate:** 5 hours
  - **Dependencies:** TASK-014a

- [ ] **TASK-014c: Create Export Bottom Sheet UI**
  - Create `ExportBottomSheet` composable
  - Quality selection (720p/1080p)
  - Format selection (MP3/M4A/MP4)
  - "Watch Ad" option (Free users)
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-014a

- [ ] **TASK-014d: Create Pro Upgrade Screen UI**
  - Create `UpgradeScreen` composable
  - Feature comparison list (Free vs Pro)
  - Pricing cards (Lifetime/Yearly)
  - Purchase button (sticky bottom)
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-014a

- [ ] **TASK-014e: Create My Exports Screen UI**
  - Create `MyExportsScreen` composable
  - LazyGrid/LazyColumn for media items
  - Thumbnail generation placeholder
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-014a

**Total Sprint 2.3:** ~18 hours (~2-3 days)
**Total Phase 2:** ~49 hours (~1 week)

---

## PHASE 3: STORAGE & DATABASE (Week 2-3)

### Sprint 3.1: Database Setup

**Tasks:**

- [ ] **TASK-015: Create Room Database**
  - Create `ExportEntity.kt`
  - Create `ExportDao.kt`
  - Create `ExportDatabase.kt`
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-003

- [ ] **TASK-016: Create ExportRepository**
  - Implement CRUD operations
  - Expose Flow for exports list
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-015

- [ ] **TASK-017: Create MediaStoreManager**
  - Implement `saveAudioToMediaStore()`
  - Implement `saveVideoToMediaStore()`
  - Implement `deleteFromMediaStore()`
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-003

- [ ] **TASK-018: Create CacheManager**
  - Implement `getCacheSize()`
  - Implement `clearCache()`
  - Implement `clearTempFiles()`
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-003

**Total Sprint 3.1:** ~11 hours (~2 days)

---

## PHASE 4: FFMPEG INTEGRATION (Week 3)

### Sprint 4.1: FFmpeg Setup

**Tasks:**

- [ ] **TASK-019: Test FFmpeg Installation**
  - Create test screen
  - Run simple FFmpeg command (e.g., `-version`)
  - Verify output in logs
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-003

- [ ] **TASK-020: Create FFmpegCommandBuilder**
  - Implement `buildAudioCutCommand()`
  - Implement `buildVideoCompressCommand()`
  - Implement `buildImagesToVideoCommand()`
  - Add unit tests
  - **Estimate:** 6 hours
  - **Dependencies:** TASK-019

- [ ] **TASK-021: Create FFmpegExecutor**
  - Implement `execute()` with progress callback
  - Parse FFmpeg logs for progress
  - Handle errors
  - **Estimate:** 6 hours
  - **Dependencies:** TASK-020

- [ ] **TASK-022: Test Audio Cut Command**
  - Create test audio file
  - Run cut command
  - Verify output file
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-021

**Total Sprint 4.1:** ~16 hours (~2 days)

---

## PHASE 5: WORKMANAGER & BACKGROUND PROCESSING (Week 4)

### Sprint 5.1: WorkManager Setup

**Tasks:**

- [ ] **TASK-023: Create AudioProcessingWorker**
  - Implement `doWork()`
  - Create foreground notification
  - Update progress
  - Save to MediaStore on completion
  - **Estimate:** 6 hours
  - **Dependencies:** TASK-021, TASK-017

- [ ] **TASK-024: Create VideoProcessingWorker**
  - Similar to AudioProcessingWorker
  - Handle larger file sizes
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-023

- [ ] **TASK-025: Create Notification Channel**
  - Create "Export" notification channel
  - Handle Android 13+ notification permission
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-023

- [ ] **TASK-026: Test Background Processing**
  - Enqueue work
  - Kill app
  - Verify processing continues
  - Check notification updates
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-024

**Total Sprint 5.1:** ~14 hours (~2 days)

---

## PHASE 6: AUDIO TOOLS (Week 4-5) ⚠️ **UPDATED**

### Sprint 6.0: Audio Recorder + Fine-Tune ⚠️ **NEW**

**Tasks:**

- [ ] **TASK-026a: Request Microphone Permission** ⚠️ **NEW**
  - Add RECORD_AUDIO permission to manifest
  - Implement runtime permission request
  - Handle permission denied state
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-003

- [ ] **TASK-026b: Create AudioRecorder Module** ⚠️ **NEW**
  - Implement AudioRecorder class using MediaRecorder
  - Support pause/resume recording
  - Save recording to temp cache
  - Generate waveform data (live)
  - **Estimate:** 6 hours
  - **Dependencies:** TASK-026a

- [ ] **TASK-026c: Create AudioRecorderScreen UI** ⚠️ **NEW**
  - Record button (large, center)
  - Timer display
  - Live waveform visualization
  - Pause/Resume/Stop buttons
  - Cancel button
  - **Estimate:** 6 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-026d: Create AudioRecorderViewModel** ⚠️ **NEW**
  - Handle recording state (Idle, Recording, Paused, Stopped)
  - Update timer
  - Update waveform data
  - Save recording to temp
  - Navigate to Fine-Tune screen
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-026c

- [ ] **TASK-026e: Create FineTuneScreen UI** ⚠️ **NEW**
  - Waveform display (full recording)
  - Playback controls
  - Trim handles
  - Speed slider (0.5x - 2x)
  - Volume gain slider
  - Fade in/out toggles
  - Noise reduction toggle (Pro)
  - Silence removal toggle
  - Export button
  - **Estimate:** 8 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-026f: Implement Fine-Tune Filters** ⚠️ **UPDATED**
  - Build FFmpeg commands for:
    - Tempo adjustment (atempo filter)
    - Pitch adjustment (asetrate + aresample)
    - Independent tempo (Pro - atempo without pitch change)
    - Independent pitch (Pro - rubberband filter)
    - Vocal Focus (Pro - center-channel emphasis via pan filter)
    - Volume gain (volume filter)
    - Fade in/out (afade filter)
    - Noise reduction (Pro - afftdn filter)
    - Silence removal (silenceremove filter)
  - Add clear disclaimers for Vocal Focus (best-effort, not AI)
  - **Estimate:** 8 hours
  - **Dependencies:** TASK-021

- [ ] **TASK-026g: Create Export Presets (Pro)** ⚠️ **NEW**
  - Voice note preset (M4A, 64kbps, 22.05kHz)
  - Podcast preset (MP3, 128kbps, 44.1kHz)
  - Reels audio preset (MP3, 192kbps, 48kHz)
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-026f

- [ ] **TASK-026h: Implement Pro Feature Gating** ⚠️ **UPDATED**
  - Check Pro status for noise reduction
  - Check Pro status for independent tempo/pitch
  - Check Pro status for vocal focus
  - Check Pro status for export presets
  - Show upgrade dialog if not Pro
  - Add disclaimers for vocal focus (best-effort, not AI)
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-061

- [ ] **TASK-026i: Test Audio Recorder End-to-End** ⚠️ **UPDATED**
  - Record audio (30 seconds)
  - Pause and resume
  - Apply trim, tempo, pitch, volume, fade
  - Test Pro features (independent tempo/pitch, vocal focus, noise reduction, presets)
  - Verify vocal focus disclaimer is shown
  - Export and verify output
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-026h

**Total Sprint 6.0:** ~45 hours (~6 days)

### Sprint 6.1: Audio Cutter

**Tasks:**

- [ ] **TASK-027: Create AudioCutterScreen UI**
  - File picker button
  - Waveform placeholder
  - Trim handles (start/end)
  - Playback controls
  - Export button
  - **Estimate:** 6 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-028: Integrate Waveform Library**
  - Add Amplituda library (or similar)
  - Generate waveform from audio file
  - Display waveform
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-027

- [ ] **TASK-029: Implement Trim Handles**
  - Draggable start/end handles
  - Update selection on drag
  - Show selected duration
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-028

- [ ] **TASK-030: Create AudioCutterViewModel**
  - Handle file selection
  - Store trim positions
  - Call CutAudioUseCase
  - Observe WorkManager progress
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-029

- [ ] **TASK-031: Create CutAudioUseCase**
  - Build FFmpeg command
  - Enqueue WorkRequest
  - Return work ID
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-023

- [ ] **TASK-032: Test Audio Cutter End-to-End**
  - Select audio file
  - Trim
  - Export
  - Verify output
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-031

### Sprint 6.2: Audio Joiner

**Tasks:**

- [ ] **TASK-033: Create AudioJoinerScreen UI**
  - Multi-file picker
  - List of selected files (reorderable)
  - Export button
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-034: Implement Reorderable List**
  - Drag & drop to reorder
  - Delete file from list
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-033

- [ ] **TASK-035: Create JoinAudioUseCase**
  - Build FFmpeg concat command
  - Enqueue work
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-023

- [ ] **TASK-036: Test Audio Joiner**
  - Select 3 audio files
  - Reorder
  - Export
  - Verify output
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-035

**Total Sprint 6:** ~34 hours (~5 days)

---

## PHASE 7: VIDEO TOOLS (Week 5-6)

### Sprint 7.1: Video Cutter

**Tasks:**

- [ ] **TASK-037: Create VideoCutterScreen UI**
  - File picker
  - Video preview (thumbnail)
  - Timeline scrubber
  - Trim handles
  - Export button
  - **Estimate:** 6 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-038: Implement Video Preview**
  - Use ExoPlayer for preview
  - Show thumbnail
  - Playback controls
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-037

- [ ] **TASK-039: Create CutVideoUseCase**
  - Build FFmpeg command
  - Enqueue work
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-024

- [ ] **TASK-040: Test Video Cutter**
  - Select video
  - Trim
  - Export
  - Verify output
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-039

### Sprint 7.2: Video Size Reducer

**Tasks:**

- [ ] **TASK-041: Create VideoCompressorScreen UI**
  - File picker
  - Show original size/resolution
  - Preset buttons (WhatsApp, Medium, High)
  - Show estimated output size
  - Export button
  - **Estimate:** 5 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-042: Implement Size Estimation**
  - Calculate output size based on bitrate
  - Use MediaMetadataRetriever for input metadata
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-041

- [ ] **TASK-043: Create CompressVideoUseCase**
  - Build FFmpeg command with presets
  - Enqueue work
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-024

- [ ] **TASK-044: Test Video Compressor**
  - Select large video (>100MB)
  - Compress to WhatsApp preset
  - Verify output size <16MB
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-043

### Sprint 7.3: Video to Audio

**Tasks:**

- [ ] **TASK-045: Create VideoToAudioScreen UI**
  - File picker
  - Show video metadata
  - Format selector (MP3, AAC)
  - Export button
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-046: Create ExtractAudioUseCase**
  - Build FFmpeg command (`-vn -c:a copy`)
  - Enqueue work
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-023

- [ ] **TASK-047: Test Video to Audio**
  - Select video
  - Extract audio
  - Verify output
  - **Estimate:** 1 hour
  - **Dependencies:** TASK-046

**Total Sprint 7:** ~33 hours (~5 days)

---

## PHASE 8: CREATE TOOL (Week 6)

### Sprint 8.1: Images to Video

**Tasks:**

- [ ] **TASK-048: Create ImagesToVideoScreen UI**
  - Multi-image picker (3-30 images)
  - Grid view with reorder handles
  - Add audio button
  - Aspect ratio selector (9:16, 1:1, 16:9)
  - Transition selector (Fade, Slide)
  - Duration slider (2-10s per image)
  - Export button
  - **Estimate:** 8 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-049: Implement Image Reordering**
  - Drag & drop in grid
  - Delete image
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-048

- [ ] **TASK-050: Create CreateVideoFromImagesUseCase**
  - Build complex FFmpeg filter
  - Handle transitions
  - Add audio (optional)
  - Enqueue work
  - **Estimate:** 8 hours
  - **Dependencies:** TASK-024

- [ ] **TASK-051: Test Images to Video**
  - Select 5 images
  - Reorder
  - Add audio
  - Select 9:16 aspect ratio
  - Export
  - Verify output
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-050

**Total Sprint 8:** ~22 hours (~3 days)

---

## PHASE 9: MY EXPORTS & SETTINGS (Week 7)

### Sprint 9.1: My Exports

**Tasks:**

- [ ] **TASK-052: Create ExportsScreen UI**
  - List of exports (LazyColumn)
  - Thumbnail, filename, size, date
  - Long-press menu (Share, Rename, Delete)
  - Empty state
  - **Estimate:** 5 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-053: Create ExportsViewModel**
  - Fetch exports from database (Flow)
  - Handle delete
  - Handle rename
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-052

- [ ] **TASK-054: Create ExportDetailScreen**
  - Full preview (video/audio player)
  - Metadata display
  - Share, Rename, Delete buttons
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-052

- [ ] **TASK-055: Implement Share Functionality**
  - Create share intent
  - Share file via system share sheet
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-054

### Sprint 9.2: Settings

**Tasks:**

- [ ] **TASK-056: Create SettingsScreen UI**
  - Default quality dropdown
  - Cache size display
  - Clear cache button
  - User email display
  - Restore purchases button
  - Sign out button
  - Privacy policy link
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-057: Implement Clear Cache**
  - Call CacheManager
  - Show confirmation dialog
  - Update cache size display
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-056

- [ ] **TASK-058: Create Privacy Policy**
  - Write privacy policy (use template)
  - Host on GitHub Pages or website
  - Link from settings
  - **Estimate:** 3 hours
  - **Dependencies:** None

**Total Sprint 9:** ~23 hours (~3 days)

---

## PHASE 10: MONETIZATION (Week 7-8)

### Sprint 10.1: Google Play Billing

**Tasks:**

- [ ] **TASK-059: Setup Google Play Billing**
  - Add billing dependency
  - Create BillingRepository
  - Initialize BillingClient
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-003

- [ ] **TASK-060: Create In-App Products** ⚠️ **UPDATED**
  - Create products in Play Console
  - `pro_lifetime` (₹199) - Recommended
  - `pro_yearly` (₹299/year)
  - `pro_monthly` (₹49/month) - Optional, add later
  - **Estimate:** 2 hours
  - **Dependencies:** None

- [ ] **TASK-061: Implement Purchase Flow with Login Check** ⚠️ **UPDATED**
  - Check login status BEFORE launching billing
  - If not logged in, show login-required dialog
  - Query products
  - Launch billing flow (only if logged in)
  - Handle purchase result
  - Acknowledge purchase
  - Link purchase to user ID
  - Save Pro status (productId, purchaseToken, purchaseTime)
  - **Estimate:** 8 hours
  - **Dependencies:** TASK-059, TASK-060, TASK-009

- [ ] **TASK-061a: Create Login-Required Dialog** ⚠️ **NEW**
  - Design blocking dialog UI
  - Title: "Login Required"
  - Message: "To securely restore your purchase across devices, please sign in with Google."
  - Primary button: "Continue with Google"
  - Secondary button: "Cancel"
  - Handle sign-in success → resume purchase flow
  - Handle cancel → return to Upgrade screen
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-061

- [ ] **TASK-062: Implement Restore Purchases with Login Check** ⚠️ **UPDATED**
  - Check login status BEFORE restoring
  - If not logged in, show login-required dialog
  - Query existing purchases (using logged-in user ID)
  - Restore Pro status
  - Link purchase to user ID
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-061a

- [ ] **TASK-063: Create UpgradeScreen UI** ⚠️ **UPDATED**
  - List of Pro benefits (see FREE_VS_PRO_FINAL.md)
  - Pricing cards:
    - Lifetime (₹199) - "Recommended" badge
    - Yearly (₹299) - "Best Value" badge
  - Subscribe buttons
  - Restore purchases button
  - **Estimate:** 5 hours
  - **Dependencies:** TASK-013

- [ ] **TASK-063a: Implement UpgradeViewModel with Login Enforcement** ⚠️ **NEW**
  - Check login status on subscribe button click
  - Show login-required dialog if not logged in
  - Handle login success → resume purchase flow
  - Handle login cancel → show snackbar
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-063

- [ ] **TASK-063b: Implement Feature Gating System** ⚠️ **NEW**
  - Create Feature enum (see FREE_VS_PRO_FINAL.md)
  - Create ProStatusRepository
  - Implement isPro() check
  - Implement requiresProCheck(feature: Feature)
  - Store Pro status in SharedPreferences
  - Sync with Google Play Billing
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-061

- [ ] **TASK-063c: Add Pro Badges to UI** ⚠️ **NEW**
  - Add 👑 Pro badge to tool cards (top-right)
  - Add [PRO] label to advanced features
  - Gray out Pro features for free users
  - Add "Upgrade to Pro" prompt on Pro feature click
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-063b

- [ ] **TASK-063d: Implement Pro Upgrade Dialogs** ⚠️ **NEW**
  - Create reusable Pro upgrade dialog
  - Show feature-specific benefits
  - "Upgrade to Pro" button → Navigate to Upgrade screen
  - "Maybe Later" button → Dismiss
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-063c

- [ ] **TASK-064: Test Billing (Sandbox)** ⚠️ **UPDATED**
  - Create test account
  - Test purchase flow (Lifetime + Yearly)
  - Test restore purchases
  - Test feature gating (free vs Pro)
  - Test Pro badge visibility
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-063d

### Sprint 10.2: AdMob Integration ⚠️ **COMPREHENSIVE UPDATE**

**Tasks:**

- [ ] **TASK-065: Setup AdMob**
  - Create AdMob account
  - Create app in AdMob
  - Add AdMob dependency
  - Add AdMob app ID to manifest
  - Create ad units (Interstitial, Rewarded, Banner)
  - **Estimate:** 2 hours
  - **Dependencies:** None

- [ ] **TASK-066: Create AdManager with Pro Checks** ⚠️ **UPDATED**
  - Initialize AdMob (only for free users)
  - Create AdManager class
  - Implement Pro status check before any ad
  - Load interstitial ad
  - Load rewarded ad
  - Load banner ad
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-065, TASK-063b

- [ ] **TASK-066a: Implement Ad Throttling** ⚠️ **NEW**
  - Time-based throttling (max 1 ad per 3 minutes)
  - Export-based throttling (max 5 ads per session)
  - Store last ad time in SharedPreferences
  - Skip ads if export failed or cancelled
  - Skip ads if app just crashed
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-066

- [ ] **TASK-066b: Implement Interstitial Ads** ⚠️ **NEW**
  - Show ONLY after successful export
  - Check Pro status before showing
  - Check throttling before showing
  - Preload next ad after showing
  - Handle ad load failure gracefully
  - Navigate to Home after ad closes
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-066a

- [ ] **TASK-066c: Implement Rewarded Ads** ⚠️ **NEW**
  - Add "Watch Ad to Unlock" buttons
  - Show confirmation dialog before ad
  - Play rewarded ad only if user confirms
  - Grant rewards:
    - 1080p export (one-time)
    - Remove watermark (one export)
    - Unlock advanced feature (1 hour)
  - Track reward expiry
  - **Estimate:** 5 hours
  - **Dependencies:** TASK-066b

- [ ] **TASK-066d: Implement Banner Ads (Optional)** ⚠️ **NEW**
  - Add banner to Home screen (bottom)
  - Add banner to My Exports screen (bottom)
  - Check Pro status (hide for Pro users)
  - Ensure banner doesn't overlap content
  - Ensure banner doesn't appear near action buttons
  - **Estimate:** 3 hours
  - **Dependencies:** TASK-066

- [ ] **TASK-067: Test Ads Comprehensively** ⚠️ **UPDATED**
  - Use test ad unit IDs
  - Test interstitial after export (free users)
  - Test throttling (3 min interval)
  - Test Pro users see NO ads
  - Test rewarded ads (opt-in flow)
  - Test reward grants (1080p, no watermark)
  - Test banner ads (Home + Exports)
  - Test ad skip after 5 seconds
  - Test ad load failures
  - Test rapid exports (throttling)
  - Test failed export (no ad)
  - Test cancelled export (no ad)
  - **Estimate:** 5 hours
  - **Dependencies:** TASK-066d

- [ ] **TASK-067a: Verify Play Store Compliance** ⚠️ **NEW**
  - Verify no ads during editing/recording
  - Verify no ads on error screens
  - Verify no ads on permission screens
  - Verify no deceptive ad placements
  - Verify ads are clearly labeled
  - Verify rewarded ads are optional
  - Document ad placements for Play Store review
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-067

**Total Sprint 10:** ~56 hours (~7 days)

---

## PHASE 11: POLISH & TESTING (Week 8)

### Sprint 11.1: UI Polish

**Tasks:**

- [ ] **TASK-068: Add Loading States**
  - Show shimmer/skeleton while loading
  - Add progress indicators
  - **Estimate:** 3 hours
  - **Dependencies:** All UI tasks

- [ ] **TASK-069: Add Error Handling**
  - Show error dialogs
  - Add retry buttons
  - Handle edge cases
  - **Estimate:** 4 hours
  - **Dependencies:** All feature tasks

- [ ] **TASK-070: Add Animations**
  - Screen transitions
  - Button ripples
  - List item animations
  - **Estimate:** 3 hours
  - **Dependencies:** All UI tasks

- [ ] **TASK-071: Accessibility Improvements**
  - Add content descriptions
  - Test with TalkBack
  - Ensure minimum touch targets (48dp)
  - **Estimate:** 3 hours
  - **Dependencies:** All UI tasks

### Sprint 11.2: Testing

**Tasks:**

- [ ] **TASK-072: Manual Testing (All Features)**
  - Test all tools on real device
  - Test on low-end device (2GB RAM)
  - Test on Android 8, 10, 12, 14
  - **Estimate:** 8 hours
  - **Dependencies:** All feature tasks

- [ ] **TASK-073: Fix Critical Bugs**
  - Fix crashes
  - Fix UI issues
  - Fix export failures
  - **Estimate:** 8 hours
  - **Dependencies:** TASK-072

- [ ] **TASK-074: Performance Optimization**
  - Reduce APK size
  - Optimize FFmpeg commands
  - Reduce memory usage
  - **Estimate:** 4 hours
  - **Dependencies:** TASK-073

### Sprint 11.3: Play Store Preparation

**Tasks:**

- [ ] **TASK-075: Create App Icon**
  - Design adaptive icon (foreground + background)
  - Export all densities
  - **Estimate:** 2 hours
  - **Dependencies:** None

- [ ] **TASK-076: Create Screenshots**
  - Take screenshots of all major screens
  - 5-8 screenshots for Play Store
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-072

- [ ] **TASK-077: Write Play Store Listing**
  - App title (30 chars)
  - Short description (80 chars)
  - Full description (4000 chars)
  - **Estimate:** 2 hours
  - **Dependencies:** None

- [ ] **TASK-078: Generate Signed APK/AAB**
  - Create keystore
  - Configure signing in Gradle
  - Build release AAB
  - **Estimate:** 2 hours
  - **Dependencies:** TASK-074

- [ ] **TASK-079: Upload to Internal Testing**
  - Create internal testing track
  - Upload AAB
  - Invite testers (5-10 people)
  - **Estimate:** 1 hour
  - **Dependencies:** TASK-078

- [ ] **TASK-080: Fix Internal Testing Feedback**
  - Collect feedback
  - Fix bugs
  - Re-upload
  - **Estimate:** 6 hours
  - **Dependencies:** TASK-079

**Total Sprint 11:** ~48 hours (~6 days)

---

## PHASE 12: LAUNCH (Week 8+)

### Sprint 12.1: Production Release

**Tasks:**

- [ ] **TASK-081: Submit to Production**
  - Fill out Play Store content rating questionnaire
  - Submit for review
  - **Estimate:** 1 hour
  - **Dependencies:** TASK-080

- [ ] **TASK-082: Monitor Crash Reports**
  - Setup Firebase Crashlytics (optional)
  - Monitor Play Console crash reports
  - Fix critical crashes
  - **Estimate:** Ongoing
  - **Dependencies:** TASK-081

- [ ] **TASK-083: Respond to User Reviews**
  - Monitor Play Store reviews
  - Respond to feedback
  - **Estimate:** Ongoing
  - **Dependencies:** TASK-081

**Total Sprint 12:** ~1 hour + ongoing

---

## DEPENDENCY GRAPH

```
TASK-001 (Project Setup)
    ├─> TASK-002 (Version Catalog)
    │       ├─> TASK-003 (Dependencies)
    │       │       ├─> TASK-004 (Hilt)
    │       │       ├─> TASK-005 (Theme)
    │       │       ├─> TASK-008 (Google Sign-In)
    │       │       ├─> TASK-015 (Room)
    │       │       ├─> TASK-019 (FFmpeg)
    │       │       └─> TASK-059 (Billing)
    │       └─> TASK-006 (Module Structure)
    └─> TASK-007 (Git)

TASK-008 (Google Sign-In)
    └─> TASK-009 (UserRepository)
            └─> TASK-010 (Welcome Screen)
                    └─> TASK-011 (Splash Screen)

TASK-012 (Navigation)
    └─> TASK-013 (Home Screen)
            ├─> TASK-014 (ToolCard)
            ├─> TASK-027 (Audio Cutter UI)
            ├─> TASK-033 (Audio Joiner UI)
            ├─> TASK-037 (Video Cutter UI)
            ├─> TASK-041 (Video Compressor UI)
            ├─> TASK-045 (Video to Audio UI)
            ├─> TASK-048 (Images to Video UI)
            ├─> TASK-052 (Exports UI)
            ├─> TASK-056 (Settings UI)
            └─> TASK-063 (Upgrade UI)

TASK-019 (FFmpeg Test)
    └─> TASK-020 (CommandBuilder)
            └─> TASK-021 (FFmpegExecutor)
                    ├─> TASK-023 (AudioWorker)
                    │       ├─> TASK-031 (CutAudioUseCase)
                    │       ├─> TASK-035 (JoinAudioUseCase)
                    │       └─> TASK-046 (ExtractAudioUseCase)
                    └─> TASK-024 (VideoWorker)
                            ├─> TASK-039 (CutVideoUseCase)
                            ├─> TASK-043 (CompressVideoUseCase)
                            └─> TASK-050 (CreateVideoUseCase)
```

---

## JIRA/GITHUB ISSUES FORMAT

### Example Issue Template

```markdown
**Title:** [TASK-027] Create Audio Cutter Screen UI

**Type:** Feature

**Priority:** High

**Estimate:** 6 hours

**Description:**
Create the UI for the Audio Cutter screen with the following components:
- File picker button
- Waveform visualization placeholder
- Draggable trim handles (start/end)
- Playback controls (play/pause)
- Export button

**Acceptance Criteria:**
- [ ] User can tap "Select File" button
- [ ] Waveform is displayed after file selection
- [ ] Trim handles are draggable
- [ ] Selected duration is displayed
- [ ] Export button is enabled only when file is selected

**Dependencies:**
- TASK-013 (Home Screen)

**Labels:** UI, Audio, Phase-6
```

---

## RISK MITIGATION

| Risk | Mitigation | Contingency |
|------|------------|-------------|
| FFmpeg crashes on low-end devices | Test on 2GB RAM device early | Add device compatibility check, show warning |
| Large file processing (>500MB) | Warn user, use WorkManager | Add file size limit (e.g., 1GB max) |
| Play Store rejection | Follow all policies, test thoroughly | Address feedback, resubmit |
| Timeline slippage | Focus on MVP features only | Cut Phase-2 features (silence remover, etc.) |
| Billing integration issues | Test in sandbox early | Use test accounts, debug thoroughly |

---

## TESTING STRATEGY

### Manual Testing Checklist

**Audio Tools:**
- [ ] Audio Cutter: Select file, trim, export, verify output
- [ ] Audio Joiner: Select 3 files, reorder, export, verify output

**Video Tools:**
- [ ] Video Cutter: Select file, trim, export, verify output
- [ ] Video Compressor: Select large file, compress to WhatsApp preset, verify size <16MB
- [ ] Video to Audio: Select video, extract audio, verify output

**Create Tool:**
- [ ] Images to Video: Select 5 images, reorder, add audio, export, verify output

**Utility:**
- [ ] My Exports: View list, share, rename, delete
- [ ] Settings: Clear cache, restore purchases, sign out

**Monetization:**
- [ ] Purchase Pro (sandbox): Test all pricing options
- [ ] Restore Purchases: Test on new device
- [ ] Ads: Verify ads show for free users, not for Pro users

**Edge Cases:**
- [ ] No internet: Verify offline processing works
- [ ] Low storage: Verify error handling
- [ ] App killed during processing: Verify WorkManager continues
- [ ] Large files (>500MB): Verify performance

---

## LAUNCH CHECKLIST

- [ ] All MVP features implemented and tested
- [ ] No critical bugs
- [ ] App icon created
- [ ] Screenshots taken
- [ ] Play Store listing written
- [ ] Privacy policy published
- [ ] Signed AAB generated
- [ ] Internal testing completed (5+ testers)
- [ ] Crash reporting setup (Crashlytics)
- [ ] Analytics setup (Firebase Analytics)
- [ ] AdMob configured (production ad units)
- [ ] Billing configured (production products)
- [ ] Content rating completed
- [ ] Submitted to Play Store

---

## POST-LAUNCH ROADMAP

### Month 1-2 (Stabilization)
- Monitor crash reports
- Fix critical bugs
- Respond to user reviews
- A/B test pricing

### Month 3-4 (Feature Expansion)
- Add Silence Remover
- Add Volume Normalizer
- Add Speed Changer
- Add Mute/Replace Audio

### Month 5-6 (Advanced Features)
- Batch processing (Pro)
- Advanced filters (brightness, contrast)
- Text overlay on videos
- GIF converter

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-09  
**Status:** Ready for Development
