# PLAY STORE SAFETY CHECKLIST
## Compliance, Permissions & Policy Guidelines

---

## 1. PERMISSIONS AUDIT

### 1.1 Required Permissions

| Permission | Reason | Risk Level | Justification Required |
|------------|--------|------------|------------------------|
| `READ_MEDIA_IMAGES` (API 33+) | Select images for editing | ✅ Low | Yes - in privacy policy |
| `READ_MEDIA_VIDEO` (API 33+) | Select videos for editing | ✅ Low | Yes - in privacy policy |
| `READ_MEDIA_AUDIO` (API 33+) | Select audio for editing | ✅ Low | Yes - in privacy policy |
| `READ_EXTERNAL_STORAGE` (API < 33) | Select media files | ✅ Low | Yes - in privacy policy |
| `WRITE_EXTERNAL_STORAGE` (API < 29) | Save exports | ✅ Low | Yes - in privacy policy |
| `INTERNET` | Ads, Google Sign-In, Analytics | ✅ Low | Yes - in privacy policy |
| `ACCESS_NETWORK_STATE` | Check connectivity for ads | ✅ Low | No |
| `FOREGROUND_SERVICE` | Background processing notification | ✅ Low | Yes - in privacy policy |
| `WAKE_LOCK` | Prevent sleep during export | ⚠️ Medium | Yes - in privacy policy |
| `POST_NOTIFICATIONS` (API 33+) | Show export completion notification | ✅ Low | Yes - runtime permission |

### 1.2 Permissions NOT Needed (Avoid)

| Permission | Why NOT Needed | Risk if Added |
|------------|----------------|---------------|
| `CAMERA` | Not capturing media | High - suspicious for media editor |
| `RECORD_AUDIO` | Not recording audio | High - suspicious |
| `ACCESS_FINE_LOCATION` | Not location-based | High - privacy violation |
| `ACCESS_COARSE_LOCATION` | Not location-based | High - privacy violation |
| `READ_CONTACTS` | Not using contacts | High - privacy violation |
| `CALL_PHONE` | Not making calls | High - suspicious |
| `SEND_SMS` | Not sending SMS | High - fraud risk |
| `READ_PHONE_STATE` | Not needed | Medium - privacy concern |

### 1.3 AndroidManifest.xml (Correct Setup)

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    
    <!-- Media permissions (API 33+) -->
    <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
    <uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
    <uses-permission android:name="android.permission.READ_MEDIA_AUDIO" />
    
    <!-- Legacy storage permissions (API < 33) -->
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
        android:maxSdkVersion="32" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
        android:maxSdkVersion="28" />
    
    <!-- Network permissions -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    
    <!-- Foreground service for background processing -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    
    <!-- Notification permission (API 33+) -->
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    
    <application
        android:name=".MediaKitApp"
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/Theme.MediaKit">
        
        <!-- Activities, Services, etc. -->
        
    </application>
</manifest>
```

### 1.4 Runtime Permission Requests

**When to Request:**
- **Media Permissions:** When user taps tool card (e.g., "Cut Audio")
- **Notification Permission:** After first successful export

**How to Request:**

```kotlin
// Request media permissions
val launcher = rememberLauncherForActivityResult(
    contract = ActivityResultContracts.RequestPermission()
) { isGranted ->
    if (isGranted) {
        // Open file picker
    } else {
        // Show rationale dialog
    }
}

// Check and request
if (ContextCompat.checkSelfPermission(context, Manifest.permission.READ_MEDIA_AUDIO)
    != PackageManager.PERMISSION_GRANTED) {
    launcher.launch(Manifest.permission.READ_MEDIA_AUDIO)
} else {
    // Permission already granted
}
```

**Rationale Dialog:**

```kotlin
AlertDialog.Builder(context)
    .setTitle("Permission Required")
    .setMessage("MediaKit needs access to your audio files to edit them. No files are uploaded to the cloud.")
    .setPositiveButton("Grant") { _, _ ->
        launcher.launch(Manifest.permission.READ_MEDIA_AUDIO)
    }
    .setNegativeButton("Cancel", null)
    .show()
```

---

## 2. GOOGLE PLAY POLICY COMPLIANCE

### 2.1 User Data Policy

**✅ COMPLIANT:**
- Only collect user ID and email (via Google Sign-In)
- Store data locally (encrypted SharedPreferences)
- No backend user database initially
- Clear privacy policy explaining data usage
- No sensitive data collection (location, contacts, etc.)

**❌ NON-COMPLIANT (Avoid):**
- Collecting data without disclosure
- Sharing user data with third parties (except Google, AdMob)
- Accessing data not needed for app functionality
- No privacy policy

### 2.2 Permissions Policy

**✅ COMPLIANT:**
- Request permissions at runtime (not all at once)
- Provide clear rationale before requesting
- Only request permissions needed for features
- Gracefully handle permission denial

**❌ NON-COMPLIANT (Avoid):**
- Requesting all permissions on app launch
- No rationale for sensitive permissions
- Requesting permissions not used by app
- Crashing if permission denied

### 2.3 Deceptive Behavior Policy

**✅ COMPLIANT:**
- Clear app description (media editor, not downloader)
- Accurate screenshots (show actual app UI)
- No misleading claims ("Free Instagram followers")
- No fake reviews or ratings

**❌ NON-COMPLIANT (Avoid):**
- Misleading app name/description
- Fake screenshots or features
- Impersonating other apps
- Manipulating ratings

### 2.4 Intellectual Property Policy

**✅ COMPLIANT:**
- User edits their own media files
- No pre-loaded copyrighted content
- No YouTube/Instagram downloaders
- No trademark infringement (app name, icon)

**❌ NON-COMPLIANT (Avoid):**
- Downloading copyrighted content
- Using trademarked names/logos
- Providing access to pirated content
- Circumventing DRM

### 2.5 Monetization Policy

**✅ COMPLIANT:**
- Using Google Play Billing for in-app purchases
- Using AdMob for ads
- Clear pricing (no hidden fees)
- Restore purchases functionality

**❌ NON-COMPLIANT (Avoid):**
- Using third-party payment processors
- Misleading pricing
- No restore purchases option
- Aggressive ad placement (blocking UI)

---

## 3. DATA SAFETY SECTION (PLAY CONSOLE)

### 3.1 Data Collection Disclosure

**Question:** Does your app collect or share user data?  
**Answer:** Yes

**Data Types Collected:**

| Data Type | Collected? | Shared? | Purpose | Retention |
|-----------|------------|---------|---------|-----------|
| **Email address** | ✅ Yes | ❌ No | Account management, purchase restore | Until user deletes account |
| **User ID** | ✅ Yes | ❌ No | Purchase restore, analytics | Until user deletes account |
| **Device ID** | ✅ Yes | ✅ Yes (Google Analytics) | Analytics, fraud prevention | 90 days |
| **App interactions** | ✅ Yes | ✅ Yes (Google Analytics) | Analytics | 90 days |
| **Crash logs** | ✅ Yes | ✅ Yes (Crashlytics) | Bug fixing | 90 days |
| **Purchase history** | ✅ Yes | ❌ No | Restore purchases | Until user deletes account |

**Data NOT Collected:**

| Data Type | Why NOT Collected |
|-----------|-------------------|
| Location | Not needed for app functionality |
| Contacts | Not needed |
| Photos/Videos (content) | Processed locally, not uploaded |
| Microphone | Not recording audio |
| Camera | Not capturing media |

### 3.2 Data Safety Form Answers

**Q: Is all of the user data collected by your app encrypted in transit?**  
A: Yes (HTTPS for Google Sign-In, AdMob, Analytics)

**Q: Do you provide a way for users to request that their data is deleted?**  
A: Yes (Sign Out button in Settings deletes local data)

**Q: Is data collection optional?**  
A: No (Google Sign-In required for purchase restore)

**Q: Is data used for purposes other than app functionality?**  
A: Yes (Analytics for product improvement)

---

## 4. PRIVACY POLICY REQUIREMENTS

### 4.1 Required Sections

**1. Information We Collect**
- User ID (Google Sign-In)
- Email address (Google Sign-In)
- Device information (OS version, model)
- App usage data (features used, export count)
- Crash logs

**2. How We Use Information**
- Purchase restoration across devices
- Analytics for product improvement
- Fraud prevention
- Customer support

**3. Third-Party Services**
- Google Sign-In (authentication)
- Google Play Billing (payments)
- AdMob (advertising)
- Firebase Analytics (analytics)
- Crashlytics (crash reporting)

**4. Data Storage**
- Stored locally on device (encrypted)
- No cloud storage of user media files
- Data deleted when app is uninstalled

**5. Data Sharing**
- Not shared with third parties (except Google services)
- No selling of user data

**6. User Rights**
- Right to delete account (Sign Out)
- Right to export data (not applicable, local only)
- Right to opt-out of analytics (not currently supported)

**7. Children's Privacy**
- App not directed at children under 13
- No knowingly collecting data from children

**8. Changes to Policy**
- Will notify users of policy changes
- Last updated date

**9. Contact Information**
- Email: support@mediakit.app (or your email)

### 4.2 Privacy Policy Template

```markdown
# Privacy Policy for MediaKit

**Last Updated:** February 9, 2026

## 1. Information We Collect

MediaKit collects the following information:

- **Google Account Information:** When you sign in with Google, we collect your User ID and email address.
- **Device Information:** OS version, device model, and app version.
- **Usage Data:** Features used, export count, and app interactions.
- **Crash Logs:** Error logs to help us fix bugs.

**We do NOT collect:**
- Your media files (photos, videos, audio) - these are processed locally on your device.
- Location data
- Contacts
- Any data not listed above

## 2. How We Use Your Information

We use your information for:

- **Purchase Restoration:** Restore Pro purchases across devices.
- **Analytics:** Understand how users interact with the app to improve it.
- **Fraud Prevention:** Prevent abuse of free trials and offers.
- **Customer Support:** Respond to your queries.

## 3. Third-Party Services

MediaKit uses the following third-party services:

- **Google Sign-In:** For authentication ([Privacy Policy](https://policies.google.com/privacy))
- **Google Play Billing:** For in-app purchases ([Privacy Policy](https://policies.google.com/privacy))
- **AdMob:** For advertising ([Privacy Policy](https://policies.google.com/privacy))
- **Firebase Analytics:** For usage analytics ([Privacy Policy](https://firebase.google.com/support/privacy))

## 4. Data Storage

- All user data is stored **locally on your device** in encrypted form.
- Your media files are **never uploaded to the cloud**.
- Data is deleted when you uninstall the app.

## 5. Data Sharing

- We do **NOT share** your data with third parties (except Google services listed above).
- We do **NOT sell** your data.

## 6. Your Rights

- **Delete Account:** Sign out in Settings to delete local data.
- **Contact Us:** Email support@mediakit.app for data requests.

## 7. Children's Privacy

MediaKit is not directed at children under 13. We do not knowingly collect data from children.

## 8. Changes to This Policy

We may update this policy. We will notify you of changes by updating the "Last Updated" date.

## 9. Contact Us

Email: support@mediakit.app
```

### 4.3 Where to Host Privacy Policy

**Options:**
1. **GitHub Pages** (Free, easy)
   - Create `privacy-policy.md` in repo
   - Enable GitHub Pages
   - URL: `https://yourusername.github.io/mediakit/privacy-policy.html`

2. **Google Sites** (Free, no coding)
   - Create simple page
   - URL: `https://sites.google.com/view/mediakit-privacy`

3. **Your Website** (If you have one)
   - URL: `https://mediakit.app/privacy-policy`

**Recommendation:** Use GitHub Pages for MVP.

---

## 5. CONTENT RATING

### 5.1 Play Console Content Rating Questionnaire

**Category:** Tools / Productivity

**Questions & Answers:**

| Question | Answer | Explanation |
|----------|--------|-------------|
| Does your app contain violence? | No | Media editor, no violent content |
| Does your app contain sexual content? | No | No sexual content |
| Does your app contain profanity? | No | No profanity |
| Does your app contain drugs/alcohol? | No | No drug/alcohol content |
| Does your app contain gambling? | No | No gambling |
| Does your app allow user-generated content? | No | Users edit their own files, not shared |
| Does your app share user location? | No | No location tracking |

**Expected Rating:** Everyone (all ages)

---

## 6. THINGS TO AVOID (HIGH RISK)

### 6.1 Downloader Features ❌

**Why Risky:**
- DMCA violations (downloading copyrighted content)
- YouTube/Instagram TOS violations
- Play Store "Deceptive Behavior" policy

**Examples to AVOID:**
- "Download YouTube videos"
- "Download Instagram Reels"
- "Download TikTok videos"
- "Download from URL"

**Safe Alternative:**
- "Edit your own videos"
- "Import from gallery"

### 6.2 Social Media Integration ❌

**Why Risky:**
- Requires backend (out of scope)
- Privacy concerns (sharing user data)
- Moderation requirements (user-generated content)

**Examples to AVOID:**
- "Share to feed"
- "Follow users"
- "Comment on videos"

**Safe Alternative:**
- "Share via system share sheet" (WhatsApp, Telegram, etc.)

### 6.3 Misleading Ads ❌

**Why Risky:**
- "Deceptive Behavior" policy violation
- User complaints → low ratings

**Examples to AVOID:**
- "Get 1000 Instagram followers"
- "Download any video for free"
- "Unlock all features for free" (if not true)

**Safe Alternative:**
- "Edit audio & video offline"
- "Compress videos for WhatsApp"

### 6.4 Aggressive Ad Placement ❌

**Why Risky:**
- Poor user experience
- "Disruptive Ads" policy violation

**Examples to AVOID:**
- Ads that block UI
- Ads every 30 seconds
- Ads during processing
- Fake "X" buttons

**Safe Alternative:**
- Interstitial ad after export completes
- Banner ad on non-critical screens (My Exports)
- Rewarded ad for HD unlock (optional)

### 6.5 Hidden Subscriptions ❌

**Why Risky:**
- "Deceptive Behavior" policy violation
- Chargebacks → account suspension

**Examples to AVOID:**
- Auto-renewing subscription without clear disclosure
- "Free trial" that auto-charges without warning
- No cancel option

**Safe Alternative:**
- Clear pricing on Upgrade screen
- "Cancel anytime" text
- Restore purchases option

---

## 7. PRE-LAUNCH CHECKLIST

### 7.1 Code Review

- [ ] No hardcoded API keys (use `BuildConfig` or `local.properties`)
- [ ] No sensitive data in logs (remove `Log.d()` in production)
- [ ] ProGuard/R8 enabled for release build
- [ ] No unused permissions in manifest
- [ ] All strings in `strings.xml` (not hardcoded)

### 7.2 Testing

- [ ] Test on Android 8, 10, 12, 14
- [ ] Test on low-end device (2GB RAM)
- [ ] Test on high-end device (8GB+ RAM)
- [ ] Test with no internet (offline processing)
- [ ] Test with low storage (error handling)
- [ ] Test all permissions (grant/deny scenarios)
- [ ] Test all tools (end-to-end)
- [ ] Test billing (sandbox mode)
- [ ] Test ads (test mode)

### 7.3 Play Console Setup

- [ ] App icon uploaded (512x512 PNG)
- [ ] Feature graphic uploaded (1024x500 PNG)
- [ ] Screenshots uploaded (5-8 screenshots)
- [ ] App title (30 chars max)
- [ ] Short description (80 chars max)
- [ ] Full description (4000 chars max)
- [ ] Privacy policy URL added
- [ ] Content rating completed
- [ ] Data safety section filled
- [ ] Pricing & distribution set (India + global)
- [ ] In-app products created (Pro lifetime, monthly, yearly)
- [ ] AdMob app linked

### 7.4 Legal

- [ ] Privacy policy published
- [ ] Terms of service (optional, recommended)
- [ ] Support email set up (support@mediakit.app)
- [ ] DMCA agent registered (if applicable)

---

## 8. POST-LAUNCH MONITORING

### 8.1 Crash Monitoring

**Tools:**
- Play Console crash reports (built-in)
- Firebase Crashlytics (optional, recommended)

**Action Items:**
- Check crash reports daily (first week)
- Fix critical crashes within 24 hours
- Release hotfix if crash rate >1%

### 8.2 Review Monitoring

**Action Items:**
- Respond to all reviews (especially negative)
- Fix bugs mentioned in reviews
- Thank users for positive reviews

**Response Template:**

```
Positive Review:
"Thank you for your feedback! We're glad you're enjoying MediaKit. 🎉"

Negative Review (Bug):
"Sorry for the issue! We've identified the bug and will fix it in the next update. Please email support@mediakit.app if you need help."

Negative Review (Feature Request):
"Thanks for the suggestion! We'll consider adding this feature in a future update."
```

### 8.3 Policy Compliance Monitoring

**Action Items:**
- Check Play Console for policy warnings
- Update privacy policy if data collection changes
- Update app if Google Play policies change

---

## 9. COMMON REJECTION REASONS & FIXES

| Rejection Reason | Fix |
|------------------|-----|
| **Missing privacy policy** | Add privacy policy URL in Play Console |
| **Permissions not disclosed** | Update Data Safety section |
| **Misleading description** | Rewrite description to be accurate |
| **Deceptive ads** | Remove misleading ad copy |
| **Sensitive permissions** | Remove unnecessary permissions (location, contacts) |
| **Copyrighted content** | Remove downloader features |
| **Billing issues** | Ensure "Restore Purchases" works |
| **Crash on launch** | Fix critical bugs, test thoroughly |

---

## 10. EMERGENCY CONTACTS

**Google Play Support:**
- Play Console → Help & Feedback
- Response time: 24-48 hours

**AdMob Support:**
- AdMob Console → Help
- Response time: 24-48 hours

**Billing Support:**
- Play Console → Billing
- Response time: 24-48 hours

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-09  
**Status:** Ready for Compliance Review
