# USER FLOWS
## Step-by-Step Interaction Flows

---

## FLOW 1: FIRST APP LAUNCH + OPTIONAL GOOGLE LOGIN ⚠️ **UPDATED**

### 1.1 Flow Diagram

```
App Launch
    ↓
Splash Screen (2 seconds)
    ↓
Check if user has seen welcome screen before (SharedPreferences)
    ├─ YES → Navigate to Home Screen (skip welcome)
    └─ NO → Continue below
    ↓
Welcome Screen
┌─────────────────────────────────────┐
│  📱 MediaKit                        │
│  Edit Audio & Video Offline         │
│                                     │
│  ✅ Cut & trim audio/video          │
│  ✅ Compress videos for WhatsApp    │
│  ✅ Create videos from images       │
│                                     │
│  [Continue with Google]  (primary)  │
│  [Skip for now]          (text-only)│
│                                     │
│  Login helps restore purchases      │
│  across devices                     │
│  [Privacy Policy]                   │
└─────────────────────────────────────┘
    ↓
User Choice:
    ├─ Taps "Continue with Google" → Continue below
    └─ Taps "Skip for now" → Mark welcome as seen → Home Screen (not logged in)
    ↓
Google One Tap Sign-In Sheet (native Android)
    ├─ User selects Google account
    └─ Grants basic profile permission (ID only)
    ↓
Sign-In Success
    ↓
Store Hashed User ID in SharedPreferences (encrypted)
    ↓
Store login status = true
    ↓
Mark welcome screen as seen
    ↓
Log analytics event: "user_signed_in"
    ↓
Navigate to Home Screen (logged in)
```

### 1.2 Detailed Steps

| Step | Screen | User Action | System Response |
|------|--------|-------------|-----------------|
| 1 | Splash | App opens | Show logo, check if welcome seen |
| 2 | Welcome | Views features | Display 3 key benefits + 2 buttons |
| 3a | Welcome | Taps "Continue with Google" | Trigger Google Sign-In |
| 3b | Welcome | Taps "Skip for now" | Mark welcome seen, go to Home |
| 4 | Google Sheet | Selects account | Request basic profile scope (ID only) |
| 5 | Google Sheet | Grants permission | Receive ID token |
| 6 | Loading | Waits | Hash user ID, store locally, mark logged in |
| 7 | Home | Views tools | Full access to all free features |

### 1.3 Error Handling

**Scenario 1: User cancels sign-in**
```
User taps "X" on Google sheet
    ↓
Return to Welcome Screen
    ↓
Show Snackbar: "Sign-in required to use the app"
    ↓
[Continue with Google] button remains
```

**Scenario 2: Network error**
```
Google Sign-In fails (no internet)
    ↓
Show error dialog:
    "No internet connection. Please try again."
    [Retry] [Cancel]
    ↓
User taps [Retry] → Retry sign-in
User taps [Cancel] → Return to Welcome Screen
```

**Scenario 3: Google Play Services not available**
```
Device doesn't have Google Play Services
    ↓
Show error dialog:
    "Google Play Services required. Please update."
    [Open Play Store] [Exit]
    ↓
User taps [Open Play Store] → Open Play Store app
User taps [Exit] → Close app
```

### 1.4 Code Implementation Notes

```kotlin
// WelcomeScreen.kt
@Composable
fun WelcomeScreen(navController: NavController) {
    val context = LocalContext.current
    val launcher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.StartIntentSenderForResult()
    ) { result ->
        if (result.resultCode == Activity.RESULT_OK) {
            // Handle sign-in success
            handleSignInResult(result.data, navController)
        }
    }
    
    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        // Logo, features, etc.
        
        Button(
            onClick = { initiateGoogleSignIn(context, launcher) },
            modifier = Modifier.fillMaxWidth(0.8f)
        ) {
            Icon(painter = painterResource(R.drawable.ic_google), ...)
            Text("Continue with Google")
        }
        
        Text(
            text = "Required for purchase restore & analytics",
            style = MaterialTheme.typography.bodySmall,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}
```

---

## FLOW 2: AUDIO CUTTER TOOL

### 2.1 Flow Diagram

```
Home Screen
    ↓
User taps "Cut Audio" card
    ↓
Navigate to Audio Cutter Screen
    ↓
Show file picker (system picker)
    ↓
User selects audio file
    ↓
Load audio file
    ├─ Show waveform visualization
    ├─ Show duration (e.g., "3:45")
    └─ Show playback controls
    ↓
User drags trim handles
    ├─ Start handle (green)
    └─ End handle (red)
    ↓
User previews selection (optional)
    ↓
User taps [Export] button
    ↓
Show export options dialog
    ├─ Format: MP3, AAC, WAV
    ├─ Quality: Standard (free) / HD (Pro)
    └─ [Export] [Cancel]
    ↓
User taps [Export]
    ↓
Check Pro status
    ├─ Free user → Show interstitial ad (after export)
    └─ Pro user → Skip ad
    ↓
Start FFmpeg processing (WorkManager)
    ↓
Show progress dialog
    ├─ Progress bar (0-100%)
    ├─ "Processing audio..."
    └─ [Cancel] button
    ↓
Processing complete
    ↓
Save to MediaStore (scoped storage)
    ↓
Show success dialog
    ├─ "Audio saved successfully!"
    ├─ [Share] [View in Exports] [Done]
    └─ Preview thumbnail
    ↓
Free user: Show interstitial ad
    ↓
User taps [Done]
    ↓
Return to Home Screen
```

### 2.2 Detailed Steps

| Step | Screen | User Action | System Response |
|------|--------|-------------|-----------------|
| 1 | Home | Taps "Cut Audio" | Navigate to AudioCutterScreen |
| 2 | Audio Cutter | Views empty state | Show "Select audio file" button |
| 3 | Audio Cutter | Taps "Select file" | Open system file picker |
| 4 | File Picker | Selects MP3 file | Load file, generate waveform |
| 5 | Audio Cutter | Views waveform | Show trim handles at 0% and 100% |
| 6 | Audio Cutter | Drags start handle to 10s | Update waveform highlight |
| 7 | Audio Cutter | Drags end handle to 30s | Update duration label "20s" |
| 8 | Audio Cutter | Taps play button | Play selected portion |
| 9 | Audio Cutter | Taps [Export] | Show export options dialog |
| 10 | Export Dialog | Selects MP3, Standard | Confirm selection |
| 11 | Export Dialog | Taps [Export] | Start FFmpeg processing |
| 12 | Processing | Waits | Show progress (0% → 100%) |
| 13 | Success Dialog | Views result | Show file size, duration |
| 14 | Success Dialog | Taps [Share] | Open system share sheet |

### 2.3 Edge Cases

**Scenario 1: User selects unsupported file**
```
User selects .txt file
    ↓
Show error Snackbar:
    "Unsupported file format. Please select audio."
    ↓
Return to file picker
```

**Scenario 2: User cancels during processing**
```
User taps [Cancel] in progress dialog
    ↓
Show confirmation dialog:
    "Cancel export? Progress will be lost."
    [Yes] [No]
    ↓
User taps [Yes]
    ↓
Stop FFmpeg process
    ↓
Delete partial file
    ↓
Return to Audio Cutter Screen
```

**Scenario 3: Export fails (disk full)**
```
FFmpeg fails with error
    ↓
Show error dialog:
    "Export failed. Not enough storage space."
    [Clear Cache] [OK]
    ↓
User taps [Clear Cache]
    ↓
Navigate to Settings → Clear Cache
```

---

## FLOW 3: VIDEO SIZE REDUCER

### 3.1 Flow Diagram

```
Home Screen
    ↓
User taps "Reduce Size" card
    ↓
Navigate to Video Size Reducer Screen
    ↓
Show file picker
    ↓
User selects video file (e.g., 150MB)
    ↓
Load video
    ├─ Show thumbnail
    ├─ Show original size: "150 MB"
    ├─ Show duration: "2:30"
    └─ Show resolution: "1920x1080"
    ↓
Show preset options
    ├─ 🟢 WhatsApp (16MB max) - Estimated: 12MB
    ├─ 🟡 Medium (50MB max) - Estimated: 45MB
    └─ 🔵 High (100MB max) - Estimated: 85MB
    ↓
User selects "WhatsApp" preset
    ↓
Show preview (optional)
    ├─ "Resolution: 720p"
    ├─ "Bitrate: 500 kbps"
    └─ "Estimated size: 12 MB"
    ↓
User taps [Export]
    ↓
Check Pro status
    ├─ Free user → Max 720p
    └─ Pro user → Full HD available
    ↓
Start FFmpeg processing
    ↓
Show progress dialog
    ├─ Progress bar (0-100%)
    ├─ "Compressing video..."
    ├─ Estimated time: "2 min remaining"
    └─ [Cancel] button
    ↓
Processing complete
    ↓
Save to MediaStore
    ↓
Show success dialog
    ├─ "Video compressed successfully!"
    ├─ "Original: 150 MB → New: 12 MB"
    ├─ "Saved 138 MB (92%)"
    └─ [Share] [View] [Done]
    ↓
Free user: Show interstitial ad
    ↓
Return to Home Screen
```

### 3.2 Preset Configurations

| Preset | Max Size | Resolution | Bitrate | Use Case |
|--------|----------|------------|---------|----------|
| WhatsApp | 16 MB | 720p | 500 kbps | Share on WhatsApp |
| Medium | 50 MB | 1080p (Pro) / 720p (Free) | 1500 kbps | Social media |
| High | 100 MB | 1080p (Pro) / 720p (Free) | 3000 kbps | Archive |

### 3.3 FFmpeg Commands

```bash
# WhatsApp preset
ffmpeg -i input.mp4 \
  -vf "scale=-2:720" \
  -c:v libx264 \
  -b:v 500k \
  -c:a aac \
  -b:a 96k \
  -movflags +faststart \
  output.mp4

# Medium preset
ffmpeg -i input.mp4 \
  -vf "scale=-2:1080" \
  -c:v libx264 \
  -b:v 1500k \
  -c:a aac \
  -b:a 128k \
  -movflags +faststart \
  output.mp4
```

---

## FLOW 4: IMAGES TO VIDEO

### 4.1 Flow Diagram

```
Home Screen
    ↓
User taps "Images to Video" card
    ↓
Navigate to Images to Video Screen
    ↓
Show empty state
    ├─ "Select 3-30 images"
    └─ [Select Images] button
    ↓
User taps [Select Images]
    ↓
Open system photo picker (multi-select)
    ↓
User selects 5 images
    ↓
Load images in grid view
    ├─ Show thumbnails
    ├─ Show reorder handles (drag icon)
    └─ Show delete button (X)
    ↓
User drags image 3 to position 1
    ↓
Update order
    ↓
User taps [Add Audio] button (optional)
    ↓
Open audio file picker
    ↓
User selects audio file
    ↓
Show audio waveform at bottom
    ↓
User selects aspect ratio
    ├─ 9:16 (Stories)
    ├─ 1:1 (Instagram)
    └─ 16:9 (YouTube)
    ↓
User selects transition
    ├─ Fade (default)
    └─ Slide
    ↓
User sets image duration (slider)
    ├─ 2s (min)
    └─ 10s (max)
    ↓
User taps [Preview] (optional)
    ↓
Show preview player
    ↓
User taps [Export]
    ↓
Show export options
    ├─ Quality: Standard / HD (Pro)
    └─ [Export] [Cancel]
    ↓
Start FFmpeg processing
    ↓
Show progress dialog
    ├─ "Creating video..."
    ├─ Progress: "Image 3/5"
    └─ [Cancel]
    ↓
Processing complete
    ↓
Save to MediaStore
    ↓
Show success dialog
    ├─ "Video created successfully!"
    ├─ Duration: "25s"
    └─ [Share] [View] [Done]
    ↓
Free user: Show interstitial ad
    ↓
Return to Home Screen
```

### 4.2 Detailed Steps

| Step | Screen | User Action | System Response |
|------|--------|-------------|-----------------|
| 1 | Home | Taps "Images to Video" | Navigate to ImagesToVideoScreen |
| 2 | Images to Video | Views empty state | Show "Select Images" button |
| 3 | Images to Video | Taps "Select Images" | Open photo picker (multi-select) |
| 4 | Photo Picker | Selects 5 images | Load images, show grid |
| 5 | Images to Video | Views grid | Show reorder handles |
| 6 | Images to Video | Drags image 3 to position 1 | Reorder list |
| 7 | Images to Video | Taps "Add Audio" | Open audio picker |
| 8 | Audio Picker | Selects song.mp3 | Load audio, show waveform |
| 9 | Images to Video | Selects 9:16 aspect ratio | Update preview |
| 10 | Images to Video | Selects "Fade" transition | Update preview |
| 11 | Images to Video | Sets duration to 5s/image | Total duration: 25s |
| 12 | Images to Video | Taps [Preview] | Generate preview (low quality) |
| 13 | Preview Player | Watches preview | Show play/pause controls |
| 14 | Images to Video | Taps [Export] | Show export dialog |
| 15 | Export Dialog | Taps [Export] | Start FFmpeg processing |

### 4.3 FFmpeg Command (Simplified)

```bash
# Create video from images with fade transition
ffmpeg \
  -loop 1 -t 5 -i image1.jpg \
  -loop 1 -t 5 -i image2.jpg \
  -loop 1 -t 5 -i image3.jpg \
  -i audio.mp3 \
  -filter_complex \
    "[0:v]scale=1080:1920,fade=t=out:st=4:d=1[v0]; \
     [1:v]scale=1080:1920,fade=t=in:st=0:d=1,fade=t=out:st=4:d=1[v1]; \
     [2:v]scale=1080:1920,fade=t=in:st=0:d=1[v2]; \
     [v0][v1][v2]concat=n=3:v=1:a=0[outv]" \
  -map "[outv]" -map 3:a \
  -c:v libx264 -c:a aac \
  -shortest \
  output.mp4
```

---

## FLOW 5: MY EXPORTS

### 5.1 Flow Diagram

```
Home Screen
    ↓
User taps "My Exports" card
    ↓
Navigate to My Exports Screen
    ↓
Load exports from database
    ↓
Show list of exports (sorted by date, newest first)
    ├─ Thumbnail
    ├─ Filename
    ├─ File size
    ├─ Date created
    └─ [•••] menu button
    ↓
User taps export item
    ↓
Navigate to Export Detail Screen
    ├─ Full preview (video player / audio player)
    ├─ Metadata (size, duration, resolution)
    └─ Actions: [Share] [Rename] [Delete]
    ↓
User taps [Share]
    ↓
Open system share sheet
    ├─ WhatsApp
    ├─ Telegram
    ├─ Gmail
    └─ More...
    ↓
User selects WhatsApp
    ↓
Open WhatsApp with file attached
```

### 5.2 List Item Actions (Long Press Menu)

```
User long-presses export item
    ↓
Show bottom sheet menu
    ├─ 📤 Share
    ├─ ✏️ Rename
    ├─ 🗑️ Delete
    └─ ℹ️ Details
    ↓
User taps "Rename"
    ↓
Show rename dialog
    ├─ Text field (pre-filled with current name)
    └─ [Save] [Cancel]
    ↓
User enters new name
    ↓
User taps [Save]
    ↓
Update filename in MediaStore
    ↓
Update database
    ↓
Show Snackbar: "Renamed successfully"
    ↓
Refresh list
```

### 5.3 Delete Flow

```
User taps "Delete" in menu
    ↓
Show confirmation dialog
    ├─ "Delete this file?"
    ├─ "This action cannot be undone."
    └─ [Delete] [Cancel]
    ↓
User taps [Delete]
    ↓
Delete from MediaStore
    ↓
Delete from database
    ↓
Show Snackbar: "File deleted"
    ↓
Refresh list
```

---

## FLOW 6: PRO UPGRADE (WITH MANDATORY LOGIN) ⚠️ **UPDATED**

### 6.1 Flow Diagram

```
Home Screen (Free User)
    ↓
User taps [Upgrade] button in header
    OR
User tries to export in HD (blocked)
    ↓
Navigate to Upgrade Screen
    ↓
Show Pro benefits
    ├─ ✅ No ads
    ├─ ✅ HD exports (1080p)
    ├─ ✅ Batch processing
    ├─ ✅ Faster processing
    └─ ✅ All future features
    ↓
Show pricing options
    ├─ 💎 One-Time Purchase: ₹299
    ├─ 📅 Monthly: ₹49/month
    └─ 🏆 Yearly: ₹399/year (BEST VALUE)
    ↓
User selects "Yearly" option
    ↓
User taps [Subscribe] button
    ↓
⚠️ CHECK LOGIN STATUS ⚠️
    ├─ User IS logged in → Continue to billing
    └─ User NOT logged in → Show login-required dialog (see below)
    ↓
[IF NOT LOGGED IN]
Show Blocking Dialog:
┌─────────────────────────────────────┐
│  🔐 Login Required                  │
│                                     │
│  To securely restore your purchase  │
│  across devices, please sign in     │
│  with Google.                       │
│                                     │
│  [Continue with Google]  (primary)  │
│  [Cancel]                (secondary)│
└─────────────────────────────────────┘
    ↓
User Choice:
    ├─ Taps "Continue with Google" → Google Sign-In → Return to purchase flow
    └─ Taps "Cancel" → Return to Upgrade Screen
    ↓
[IF LOGGED IN OR AFTER LOGIN]
Trigger Google Play Billing
    ↓
Show Google Play payment sheet
    ↓
User confirms payment
    ↓
Payment successful
    ↓
Update Pro status in SharedPreferences
    ↓
Log analytics event: "purchase_completed"
    ↓
Show success dialog
    ├─ "🎉 Welcome to Pro!"
    ├─ "All features unlocked"
    └─ [Start Using Pro]
    ↓
Navigate to Home Screen
    ↓
Update header badge: "Upgrade" → "👑 Pro"
```

### 6.2 Login-Required Dialog (Detailed)

**Trigger Points:**
- User taps "Subscribe" on Upgrade screen (not logged in)
- User taps "Restore Purchases" (not logged in)
- User taps "Remove Ads" (not logged in)

**Dialog UI:**

```
┌─────────────────────────────────────────┐
│  [X]                                    │
│                                         │
│  🔐 Login Required                      │
│                                         │
│  To securely restore your purchase      │
│  across devices, please sign in with    │
│  Google.                                │
│                                         │
│  Your purchase will be linked to your   │
│  Google account for easy restoration.   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  [G] Continue with Google       │   │  ← Primary button
│  └─────────────────────────────────┘   │
│                                         │
│  [Cancel]                               │  ← Text button
│                                         │
└─────────────────────────────────────────┘
```

**User Actions:**

| Action | Result |
|--------|--------|
| Taps "Continue with Google" | Trigger Google Sign-In → Return to purchase flow |
| Taps "Cancel" | Dismiss dialog, return to Upgrade screen |
| Taps [X] or back button | Dismiss dialog, return to Upgrade screen |
| Sign-in succeeds | Automatically continue to billing |
| Sign-in fails | Show error, allow retry |

### 6.3 Restore Purchases Flow (With Login Check) ⚠️ **NEW**

```
User taps "Restore Purchases" (Settings or Upgrade screen)
    ↓
⚠️ CHECK LOGIN STATUS ⚠️
    ├─ User IS logged in → Continue to restore
    └─ User NOT logged in → Show login-required dialog
    ↓
[IF NOT LOGGED IN]
Show Blocking Dialog (same as above)
    ↓
User logs in
    ↓
[IF LOGGED IN]
Show loading indicator
    ↓
Query Google Play Billing (using logged-in user ID)
    ↓
Check for active purchases
    ├─ Found → Restore Pro status
    └─ Not found → Show error
    ↓
If found:
    ↓
Update Pro status in SharedPreferences
    ↓
Link purchase to user ID
    ↓
Show success Snackbar: "Pro status restored!"
    ↓
Navigate to Home Screen
    ↓
If not found:
    ↓
Show error dialog:
    "No purchases found for this account."
    [OK]
```

### 6.4 Error Handling

**Scenario 1: User cancels login dialog**
```
User taps "Cancel" in login-required dialog
    ↓
Dismiss dialog
    ↓
Return to Upgrade Screen
    ↓
Show Snackbar: "Login required to purchase Pro"
```

**Scenario 2: Login fails during purchase flow**
```
Google Sign-In fails (network error, user cancels)
    ↓
Show error dialog:
    "Sign-in failed. Please try again."
    [Retry] [Cancel]
    ↓
User taps [Retry] → Retry Google Sign-In
User taps [Cancel] → Return to Upgrade Screen
```

**Scenario 3: Payment succeeds but user not logged in (edge case)**
```
Payment completes but login state lost
    ↓
Show warning dialog:
    "Purchase successful! Please sign in to activate Pro."
    [Sign In]
    ↓
User signs in
    ↓
Verify purchase with Google Play Billing
    ↓
Activate Pro status
```

### 6.5 Code Implementation Notes

```kotlin
// UpgradeViewModel.kt

fun onSubscribeClicked(productId: String) {
    viewModelScope.launch {
        // Check login status BEFORE billing
        if (!userRepository.isLoggedIn()) {
            _uiState.value = UiState.ShowLoginRequired
            return@launch
        }
        
        // User is logged in, proceed to billing
        launchBillingFlow(productId)
    }
}

fun onLoginRequiredDialogConfirmed() {
    viewModelScope.launch {
        // Trigger Google Sign-In
        _uiState.value = UiState.TriggerGoogleSignIn
    }
}

fun onGoogleSignInSuccess(userId: String) {
    viewModelScope.launch {
        // Store user ID
        userRepository.saveUser(userId)
        
        // Resume purchase flow
        _uiState.value = UiState.ResumePurchaseFlow
    }
}
```

```kotlin
// UpgradeScreen.kt

@Composable
fun UpgradeScreen(viewModel: UpgradeViewModel) {
    val uiState by viewModel.uiState.collectAsState()
    
    // Login-required dialog
    if (uiState is UiState.ShowLoginRequired) {
        AlertDialog(
            onDismissRequest = { viewModel.onLoginDialogDismissed() },
            icon = { Icon(Icons.Default.Lock, contentDescription = null) },
            title = { Text("Login Required") },
            text = {
                Text("To securely restore your purchase across devices, please sign in with Google.")
            },
            confirmButton = {
                Button(onClick = { viewModel.onLoginRequiredDialogConfirmed() }) {
                    Icon(painter = painterResource(R.drawable.ic_google), ...)
                    Text("Continue with Google")
                }
            },
            dismissButton = {
                TextButton(onClick = { viewModel.onLoginDialogDismissed() }) {
                    Text("Cancel")
                }
            }
        )
    }
}
```


### 6.2 Pricing Screen Layout

```
┌─────────────────────────────────────────┐
│  [←]  Upgrade to Pro                    │
├─────────────────────────────────────────┤
│                                         │
│  🚀 Unlock All Features                 │
│                                         │
│  ✅ Remove all ads                      │
│  ✅ Export in Full HD (1080p)           │
│  ✅ Batch processing (10 files)         │
│  ✅ Faster processing priority          │
│  ✅ All future features included        │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  🏆 BEST VALUE                  │   │
│  │  Yearly Plan                    │   │
│  │  ₹399/year                      │   │
│  │  Save 33% vs monthly            │   │
│  │  [Subscribe]                    │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  Monthly Plan                   │   │
│  │  ₹49/month                      │   │
│  │  [Subscribe]                    │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  One-Time Purchase              │   │
│  │  ₹299 (lifetime)                │   │
│  │  [Buy Now]                      │   │
│  └─────────────────────────────────┘   │
│                                         │
│  [Restore Purchases]                    │
│                                         │
└─────────────────────────────────────────┘
```

### 6.3 Restore Purchases Flow

```
User taps "Restore Purchases"
    ↓
Show loading indicator
    ↓
Query Google Play Billing
    ↓
Check for active purchases
    ├─ Found → Restore Pro status
    └─ Not found → Show error
    ↓
If found:
    ↓
Update Pro status in SharedPreferences
    ↓
Show success Snackbar: "Pro status restored!"
    ↓
Navigate to Home Screen
    ↓
If not found:
    ↓
Show error dialog:
    "No purchases found for this account."
    [OK]
```

### 6.4 Error Handling

**Scenario 1: Payment cancelled**
```
User cancels payment sheet
    ↓
Return to Upgrade Screen
    ↓
Show Snackbar: "Payment cancelled"
```

**Scenario 2: Payment failed**
```
Payment fails (card declined, etc.)
    ↓
Show error dialog:
    "Payment failed. Please try again."
    [Retry] [Cancel]
```

**Scenario 3: Network error**
```
No internet during billing
    ↓
Show error dialog:
    "No internet connection. Please try again."
    [Retry] [Cancel]
```

---

## FLOW 7: SETTINGS

### 7.1 Settings Screen Layout

```
┌─────────────────────────────────────────┐
│  [←]  Settings                          │
├─────────────────────────────────────────┤
│                                         │
│  EXPORT SETTINGS                        │
│  ┌─────────────────────────────────┐   │
│  │  Default Quality                │   │
│  │  Standard ▼                     │   │
│  └─────────────────────────────────┘   │
│                                         │
│  STORAGE                                │
│  ┌─────────────────────────────────┐   │
│  │  Cache Size: 245 MB             │   │
│  │  [Clear Cache]                  │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ACCOUNT                                │
│  ┌─────────────────────────────────┐   │
│  │  user@gmail.com                 │   │
│  │  [Restore Purchases]            │   │
│  │  [Sign Out]                     │   │
│  └─────────────────────────────────┘   │
│                                         │
│  ABOUT                                  │
│  ┌─────────────────────────────────┐   │
│  │  Version 1.0.0                  │   │
│  │  [Privacy Policy]               │   │
│  │  [Terms of Service]             │   │
│  │  [Contact Support]              │   │
│  └─────────────────────────────────┘   │
│                                         │
└─────────────────────────────────────────┘
```

### 7.2 Clear Cache Flow

```
User taps "Clear Cache"
    ↓
Show confirmation dialog
    ├─ "Clear cache?"
    ├─ "This will free up 245 MB"
    └─ [Clear] [Cancel]
    ↓
User taps [Clear]
    ↓
Delete temporary files
    ├─ /cache/ffmpeg_temp/
    ├─ /cache/thumbnails/
    └─ /cache/previews/
    ↓
Show success Snackbar: "Cache cleared (245 MB freed)"
    ↓
Update cache size display: "0 MB"
```

---

## FLOW 8: BACKGROUND PROCESSING (WORKMANAGER)

### 8.1 Flow Diagram

```
User taps [Export]
    ↓
Create WorkRequest
    ├─ Input data: file path, output format, quality
    └─ Constraints: battery not low, storage available
    ↓
Enqueue work in WorkManager
    ↓
Show foreground notification
    ├─ "Processing audio..."
    ├─ Progress bar (0%)
    └─ [Cancel] action
    ↓
User navigates away (app goes to background)
    ↓
WorkManager continues processing
    ↓
Update notification progress (25% → 50% → 75% → 100%)
    ↓
Processing complete
    ↓
Update notification
    ├─ "Export complete!"
    ├─ [Share] [View]
    └─ Tap to open app
    ↓
User taps notification
    ↓
Open app → Navigate to Export Detail Screen
```

### 8.2 WorkManager Implementation

```kotlin
class ExportWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {
    
    override suspend fun doWork(): Result {
        val inputPath = inputData.getString("input_path") ?: return Result.failure()
        val outputPath = inputData.getString("output_path") ?: return Result.failure()
        
        setForeground(createForegroundInfo())
        
        return try {
            // Run FFmpeg
            val result = FFmpegKit.execute(command)
            
            if (result.returnCode.isValueSuccess) {
                // Save to database
                saveExport(outputPath)
                Result.success()
            } else {
                Result.failure()
            }
        } catch (e: Exception) {
            Result.failure()
        }
    }
    
    private fun createForegroundInfo(): ForegroundInfo {
        val notification = NotificationCompat.Builder(applicationContext, CHANNEL_ID)
            .setContentTitle("Processing audio")
            .setProgress(100, 0, false)
            .setSmallIcon(R.drawable.ic_notification)
            .build()
        
        return ForegroundInfo(NOTIFICATION_ID, notification)
    }
}
```

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-09  
**Status:** Ready for Implementation
