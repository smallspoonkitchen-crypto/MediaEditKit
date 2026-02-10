# ADS STRATEGY - SAFE & PLAY-STORE COMPLIANT
## Complete Implementation Guide

**Last Updated:** 2026-02-09  
**Status:** ✅ **FINAL - SAFE FOR PLAY STORE**

---

## 🎯 CORE PRINCIPLES (NON-NEGOTIABLE)

1. ✅ Ads must NEVER block core functionality
2. ✅ Ads must NEVER appear during editing, recording, or processing
3. ✅ Ads must feel like a natural pause, not an interruption
4. ✅ Pro users must NEVER see ads (any type)
5. ✅ Ads must comply fully with Google Play policies

---

## 📊 AD TYPES & PLACEMENTS

### 1. INTERSTITIAL ADS (PRIMARY MONETIZATION)

**When to Show:**
- ✅ ONLY after a successful export
- ✅ Max 1 interstitial per export
- ✅ Throttled: Max 1 ad per 3 minutes

**When NOT to Show:**
- ❌ Before export
- ❌ During editing, recording, or processing
- ❌ If export failed
- ❌ If user cancelled export
- ❌ If less than 3 minutes since last ad
- ❌ If user is Pro

**Implementation:**
```kotlin
fun onExportSuccess() {
    if (shouldShowInterstitialAd()) {
        showInterstitialAd()
    } else {
        navigateToHome()
    }
}

fun shouldShowInterstitialAd(): Boolean {
    // Check Pro status
    if (proStatusRepository.isPro()) return false
    
    // Check time throttle (3 minutes)
    val lastAdTime = sharedPreferences.getLong("last_ad_time", 0)
    val currentTime = System.currentTimeMillis()
    val timeSinceLastAd = currentTime - lastAdTime
    if (timeSinceLastAd < 3 * 60 * 1000) return false
    
    // Check if ad is loaded
    if (!interstitialAd.isLoaded()) return false
    
    return true
}

fun showInterstitialAd() {
    // Save current time
    sharedPreferences.edit()
        .putLong("last_ad_time", System.currentTimeMillis())
        .apply()
    
    // Show ad
    interstitialAd.show(activity)
}
```

**User Experience:**
```
Export completes successfully
    ↓
Show success dialog
    ├─ "Audio saved successfully!"
    ├─ [Share] [View in Exports] [Done]
    └─ Preview thumbnail
    ↓
User taps [Done]
    ↓
Check if should show ad
    ├─ Pro user → Skip ad, navigate to Home
    ├─ Free user + throttled → Skip ad, navigate to Home
    └─ Free user + not throttled → Show interstitial ad
    ↓
[IF AD SHOWN]
Interstitial ad appears
    ├─ Skippable after 5 seconds
    ├─ User watches or skips
    └─ Ad closes
    ↓
Navigate to Home Screen
```

---

### 2. REWARDED ADS (OPTIONAL, USER OPT-IN)

**Purpose:**
- Give free users a way to unlock Pro features temporarily
- User explicitly chooses to watch (never forced)

**Rewards:**
1. **Export in 1080p** (one-time)
2. **Remove watermark** (one export)
3. **Unlock advanced feature** (1 hour access)

**When to Offer:**
- ✅ On export dialog (optional button)
- ✅ On feature locked screen (optional button)
- ✅ Clear "Watch Ad to Unlock" button

**When NOT to Offer:**
- ❌ Never auto-play
- ❌ Never disguise as required action
- ❌ Never for Pro users

**Implementation:**
```kotlin
// Export Dialog (Free User)
@Composable
fun ExportDialog(isFreeUser: Boolean) {
    AlertDialog(
        title = { Text("Export Options") },
        text = {
            Column {
                RadioButton("720p (Free)")
                if (isFreeUser) {
                    Row {
                        RadioButton("1080p (Pro)")
                        Spacer()
                        TextButton(onClick = { showRewardedAd() }) {
                            Text("Watch Ad to Unlock")
                        }
                    }
                } else {
                    RadioButton("1080p")
                }
            }
        }
    )
}

fun showRewardedAd(reward: Reward) {
    rewardedAd.show(activity) { rewardItem ->
        // Grant reward
        when (reward) {
            Reward.HD_EXPORT -> grantHDExport()
            Reward.NO_WATERMARK -> grantNoWatermark()
            Reward.ADVANCED_FEATURE -> grantFeatureAccess(duration = 1.hours)
        }
    }
}
```

**User Experience:**
```
Free user on export dialog
    ↓
Sees 1080p option (grayed out)
    ↓
Sees "Watch Ad to Unlock 1080p" button
    ↓
User taps button (optional)
    ↓
Show confirmation:
    "Watch a short ad to export in 1080p for this export?"
    [Watch Ad] [Cancel]
    ↓
User taps [Watch Ad]
    ↓
Rewarded ad plays (15-30 seconds)
    ↓
User watches ad
    ↓
Ad completes
    ↓
Grant 1080p for this export
    ↓
Show success: "1080p unlocked for this export!"
    ↓
User exports in 1080p
```

---

### 3. BANNER ADS (OPTIONAL, LIMITED)

**Where to Show:**
- ✅ Home screen (bottom, non-intrusive)
- ✅ My Exports screen (bottom, non-intrusive)

**Where NOT to Show:**
- ❌ Editing screens
- ❌ Recording screens
- ❌ Processing screens
- ❌ Settings screens
- ❌ Upgrade screen
- ❌ Near action buttons

**Design Rules:**
- Must not overlap content
- Must not appear near action buttons
- Must be clearly labeled as "Ad"
- Must be dismissible (optional)

**Implementation:**
```kotlin
@Composable
fun HomeScreen(isPro: Boolean) {
    Scaffold(
        topBar = { HomeTopBar() },
        bottomBar = {
            if (!isPro) {
                BannerAdView(
                    modifier = Modifier
                        .fillMaxWidth()
                        .height(50.dp)
                )
            }
        }
    ) { padding ->
        // Content
    }
}
```

**User Experience:**
```
Home Screen (Free User)
┌─────────────────────────────────────┐
│  [☰]  MediaKit        [⚙️] [Upgrade]│
├─────────────────────────────────────┤
│                                     │
│  🎵 AUDIO TOOLS                     │
│  [Tool cards...]                    │
│                                     │
│  🎬 VIDEO TOOLS                     │
│  [Tool cards...]                    │
│                                     │
├─────────────────────────────────────┤
│  [Banner Ad - 320x50]               │  ← Non-intrusive
└─────────────────────────────────────┘
```

---

## 🚫 STRICTLY FORBIDDEN AD PLACEMENTS

### ❌ App Open Ads
- Never show ads when app launches
- Never show ads when app resumes from background
- Reason: Extremely intrusive, high uninstall rate

### ❌ Ads Before Export
- Never show ads before user starts export
- Never show ads during export processing
- Reason: Blocks core functionality

### ❌ Ads During Editing/Recording
- Never show ads while user is editing
- Never show ads while user is recording
- Never show ads while user is adjusting settings
- Reason: Interrupts workflow, terrible UX

### ❌ Ads on Error Screens
- Never show ads when export fails
- Never show ads when permission is denied
- Never show ads when app crashes
- Reason: Insensitive, user is already frustrated

### ❌ Ads Disguised as Content
- Never make ads look like buttons
- Never make ads look like features
- Never hide the fact that it's an ad
- Reason: Deceptive, violates Play Store policies

---

## ⏱️ AD FREQUENCY & THROTTLING

### Throttling Rules

**1. Time-Based Throttling**
```kotlin
const val MIN_AD_INTERVAL_MS = 3 * 60 * 1000  // 3 minutes

fun canShowAd(): Boolean {
    val lastAdTime = sharedPreferences.getLong("last_ad_time", 0)
    val currentTime = System.currentTimeMillis()
    return (currentTime - lastAdTime) >= MIN_AD_INTERVAL_MS
}
```

**2. Export-Based Throttling**
```kotlin
const val MAX_ADS_PER_SESSION = 5

fun canShowAd(): Boolean {
    val adsShownThisSession = sharedPreferences.getInt("ads_shown_session", 0)
    return adsShownThisSession < MAX_ADS_PER_SESSION
}
```

**3. Failure-Based Skip**
```kotlin
fun onExportFailed() {
    // Never show ad after failed export
    navigateToHome()
}

fun onExportCancelled() {
    // Never show ad after user cancels
    navigateToHome()
}
```

### Throttling Scenarios

| Scenario | Show Ad? | Reason |
|----------|----------|--------|
| Export success, 5 min since last ad | ✅ Yes | Normal flow |
| Export success, 2 min since last ad | ❌ No | Too soon (throttled) |
| Export success, Pro user | ❌ No | Pro users never see ads |
| Export failed | ❌ No | User is frustrated |
| Export cancelled | ❌ No | User didn't complete task |
| Multiple exports in 1 minute | ❌ No | Rapid exports (throttled) |
| App just crashed | ❌ No | User is frustrated |

---

## 👑 PRO USER RULE (CRITICAL)

### Complete Ad Removal for Pro Users

**1. Check Pro Status Before Any Ad**
```kotlin
class AdManager @Inject constructor(
    private val proStatusRepository: ProStatusRepository
) {
    fun showInterstitialAd() {
        if (proStatusRepository.isPro()) {
            // Skip ad completely
            return
        }
        
        // Show ad for free users
        interstitialAd?.show(activity)
    }
    
    fun loadBannerAd(): Boolean {
        if (proStatusRepository.isPro()) {
            // Don't even load banner
            return false
        }
        
        // Load banner for free users
        bannerAd?.loadAd(adRequest)
        return true
    }
}
```

**2. Hide Ad Views for Pro Users**
```kotlin
@Composable
fun HomeScreen(isPro: Boolean) {
    Scaffold(
        bottomBar = {
            if (!isPro) {  // Only show for free users
                BannerAdView()
            }
        }
    ) { /* content */ }
}
```

**3. Disable Ads SDK for Pro Users (Optional)**
```kotlin
fun initializeAds() {
    if (proStatusRepository.isPro()) {
        // Don't initialize AdMob at all
        return
    }
    
    // Initialize AdMob for free users
    MobileAds.initialize(context)
}
```

---

## 📱 USER EXPERIENCE FLOWS

### Flow 1: Free User Export (With Ad)

```
User completes editing
    ↓
Taps [Export]
    ↓
Show export options
    ↓
User taps [Export]
    ↓
Start FFmpeg processing
    ↓
Show progress dialog
    ↓
Processing complete
    ↓
Save to MediaStore
    ↓
Show success dialog
    ├─ "Audio saved successfully!"
    ├─ [Share] [View in Exports] [Done]
    └─ Preview thumbnail
    ↓
User taps [Done]
    ↓
Check if should show ad:
    ├─ Pro user? → No, skip ad
    ├─ Less than 3 min since last ad? → No, skip ad
    ├─ Ad not loaded? → No, skip ad
    └─ All checks pass? → Yes, show ad
    ↓
[IF SHOWING AD]
Interstitial ad appears
    ├─ "Ad will close in 5 seconds"
    ├─ User watches or skips after 5s
    └─ Ad closes
    ↓
Navigate to Home Screen
```

### Flow 2: Free User Rewarded Ad (Optional)

```
User on export dialog
    ↓
Sees 1080p option (grayed out)
    ↓
Sees "Watch Ad to Unlock 1080p" button
    ↓
User taps button (OPTIONAL)
    ↓
Show confirmation dialog:
┌─────────────────────────────────────┐
│  📺 Watch Ad to Unlock 1080p        │
│                                     │
│  Watch a short ad to export in     │
│  1080p for this export only.       │
│                                     │
│  [Watch Ad]          [Cancel]      │
└─────────────────────────────────────┘
    ↓
User taps [Watch Ad]
    ↓
Rewarded ad plays (15-30 seconds)
    ↓
User watches ad to completion
    ↓
Ad completes
    ↓
Grant reward
    ↓
Show success:
    "✅ 1080p unlocked for this export!"
    ↓
User exports in 1080p
    ↓
After export, show interstitial ad (if not throttled)
```

### Flow 3: Pro User Export (No Ads)

```
User completes editing
    ↓
Taps [Export]
    ↓
Show export options (all options available)
    ↓
User selects 1080p
    ↓
User taps [Export]
    ↓
Start FFmpeg processing
    ↓
Show progress dialog
    ↓
Processing complete
    ↓
Save to MediaStore
    ↓
Show success dialog
    ↓
User taps [Done]
    ↓
Check Pro status → User is Pro
    ↓
Skip all ads
    ↓
Navigate to Home Screen directly
    ↓
NO ADS SHOWN
```

---

## 🧪 TESTING CHECKLIST

### Interstitial Ads

**Free User:**
- [ ] Ad shows after successful export
- [ ] Ad is skippable after 5 seconds
- [ ] Ad does NOT show if less than 3 min since last ad
- [ ] Ad does NOT show if export failed
- [ ] Ad does NOT show if user cancelled export
- [ ] Ad does NOT show during editing
- [ ] Ad does NOT show during processing
- [ ] Ad closes properly and navigates to Home

**Pro User:**
- [ ] Ad NEVER shows after export
- [ ] Ad NEVER shows anywhere in app
- [ ] Banner ads are hidden
- [ ] Rewarded ads are not offered

### Rewarded Ads

**Free User:**
- [ ] "Watch Ad" button appears on export dialog
- [ ] Button is clearly optional (not required)
- [ ] Confirmation dialog appears before ad
- [ ] User can cancel without watching
- [ ] Ad plays only if user confirms
- [ ] Reward is granted after ad completes
- [ ] Reward works as expected (1080p export)
- [ ] Reward is one-time (not permanent)

**Pro User:**
- [ ] "Watch Ad" button does NOT appear
- [ ] All Pro features available without ads

### Banner Ads

**Free User:**
- [ ] Banner appears on Home screen (bottom)
- [ ] Banner appears on My Exports screen (bottom)
- [ ] Banner does NOT overlap content
- [ ] Banner does NOT appear near action buttons
- [ ] Banner does NOT appear on editing screens

**Pro User:**
- [ ] Banner NEVER appears anywhere

### Ad Throttling

- [ ] Max 1 ad per 3 minutes enforced
- [ ] Rapid exports skip ads
- [ ] Failed exports skip ads
- [ ] Cancelled exports skip ads
- [ ] App crash recovery skips ads

---

## 📊 REVENUE ESTIMATION

### Ad Revenue (Free Users)

**Assumptions:**
- 10,000 MAU (Month 3)
- 9,700 free users (97%)
- 5 exports per user per month
- ₹2 CPM (conservative)

**Calculation:**
```
Total exports = 9,700 × 5 = 48,500
Ad impressions = 48,500 × 0.7 (throttling) = 33,950
Revenue = 33,950 × (₹2 / 1000) = ₹67.90 per month
```

**Wait, that's too low!**

**Revised with realistic CPM:**
- Interstitial CPM: ₹50-100 (India)
- Banner CPM: ₹5-10 (India)

**Revised Calculation (Interstitial Only):**
```
Ad impressions = 33,950
Revenue = 33,950 × (₹75 / 1000) = ₹2,546 per month
```

**With Banner Ads (Home + Exports):**
```
Banner impressions = 9,700 × 30 sessions × 2 screens = 582,000
Revenue = 582,000 × (₹7.5 / 1000) = ₹4,365 per month
```

**Total Ad Revenue (Month 3):**
- Interstitial: ₹2,546
- Banner: ₹4,365
- **Total: ₹6,911/month (~$83 USD)**

**Note:** This is conservative. Actual CPM can be higher with good ad placement and user engagement.

---

## 🚨 PLAY STORE COMPLIANCE

### ✅ COMPLIANT Practices

1. **Clear Ad Disclosure**
   - Ads are clearly labeled as "Ad"
   - Users know when they're watching an ad
   - Rewarded ads have clear opt-in

2. **Non-Intrusive Placement**
   - Ads only after export (natural pause)
   - No ads during core functionality
   - No ads on error screens

3. **User Control**
   - Rewarded ads are optional
   - Interstitial ads are skippable
   - Pro users can remove all ads

4. **Frequency Limits**
   - Throttled to max 1 per 3 minutes
   - No ad chaining
   - Respects user experience

### ❌ NON-COMPLIANT Practices (AVOID)

1. **Deceptive Ads**
   - Ads disguised as buttons
   - Fake close buttons
   - Misleading ad content

2. **Intrusive Ads**
   - App open ads
   - Ads during editing
   - Ads on error screens

3. **Excessive Frequency**
   - Ads every 30 seconds
   - Multiple ads in a row
   - No throttling

4. **Forced Ads**
   - Ads required to use features
   - Ads required to export
   - No way to skip or remove

---

## 🎯 IMPLEMENTATION PRIORITY

### Phase 1: Core Ads (Week 7)
1. ✅ Interstitial ads after export
2. ✅ Pro status check
3. ✅ Time-based throttling
4. ✅ Ad loading and caching

### Phase 2: Rewarded Ads (Week 7-8)
1. ✅ Rewarded ad integration
2. ✅ 1080p unlock reward
3. ✅ Watermark removal reward
4. ✅ Reward expiry logic

### Phase 3: Banner Ads (Week 8, Optional)
1. ✅ Banner on Home screen
2. ✅ Banner on My Exports screen
3. ✅ Pro status check

### Phase 4: Testing & Optimization (Week 8)
1. ✅ Test all ad scenarios
2. ✅ Verify Pro users see no ads
3. ✅ Verify throttling works
4. ✅ Optimize ad placement

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-09  
**Status:** ✅ FINAL - SAFE FOR PLAY STORE
