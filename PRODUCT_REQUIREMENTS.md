# PRODUCT REQUIREMENTS DOCUMENT
## Offline-First Media Utility Android App

---

## 1. PRODUCT OVERVIEW

**App Name:** MediaKit (working title)  
**Category:** Tools / Productivity  
**Target Market:** India-first, global expansion  
**Development Timeline:** 6-8 weeks (solo developer)  
**Monetization:** Freemium (Ads + Pro unlock)

---

## 2. CORE PRINCIPLES

✅ **100% Offline Processing** - No cloud uploads, no backend dependency  
✅ **User's Own Media Only** - No downloaders, no copyrighted content  
✅ **Task-Based Tools** - Simple, focused utilities  
✅ **Fast Adoption** - Solve real pain points (WhatsApp video size, audio editing)  
✅ **Play Store Safe** - No policy violations  

---

## 3. FEATURE SCOPE

### 3.1 MVP FEATURES (Phase 1 - Weeks 1-6)

#### AUDIO TOOLS ⚠️ **FINAL FREE vs PRO SPLIT**

| Feature | FREE Tier | PRO Tier | Priority |
|---------|-----------|----------|----------|
| **Audio Recorder** | Record, pause, resume, save | + Export presets (Voice, Podcast, Reels, Music) | P0 |
| **Audio Cutter** | Full trimming, 720p export | + 1080p export | P0 |
| **Audio Joiner** | Up to 2 files | Unlimited files | P0 |
| **Tempo/Speed** | 0.75x - 1.5x (pitch changes) | 0.5x - 2x (independent pitch control) | P0 |
| **Pitch** | ±2 semitones (tempo changes) | ±12 semitones (independent tempo control) | P0 |
| **Volume Gain** | Basic (+/- 6dB) | Advanced (+/- 12dB) | P0 |
| **Silence Remover** | Basic (medium strength) | Advanced (adjustable threshold) | P1 |
| **Vocal Focus** | ❌ Not available | ✅ Center-channel emphasis (best-effort) | P1 |
| **Noise Reduction** | ❌ Not available | ✅ Background noise removal | P1 |
| **Fade In/Out** | ✅ Available | ✅ Available | P0 |

**FREE Tier Summary:**
- ✅ All core audio editing tools available
- ✅ Can complete tasks (trim, join, adjust)
- ✅ Ads shown after export only
- ⚠️ Limited range for tempo/pitch
- ⚠️ Audio join limited to 2 files

**PRO Tier Summary:**
- ✅ Independent tempo/pitch control
- ✅ Full range (0.5x-2x tempo, ±12 semitones pitch)
- ✅ Vocal Focus & Noise Reduction
- ✅ Unlimited audio join
- ✅ Export presets
- ✅ No ads

#### VIDEO TOOLS ⚠️ **FINAL FREE vs PRO SPLIT**

| Feature | FREE Tier | PRO Tier | Priority |
|---------|-----------|----------|----------|
| **Video Cutter** | Full trimming, 720p export | + 1080p export | P0 |
| **Video Size Reducer** | WhatsApp & Medium presets | + Custom resolution/bitrate, size preview | P0 |
| **Video to Audio** | MP3 export | + M4A, AAC formats | P0 |
| **Mute Video** | ✅ Available | ✅ Available | P1 |
| **Video Speed** | ❌ Not available | ✅ 0.5x - 2x with pitch preservation | P1 |
| **Replace Audio** | ❌ Not available | ✅ With sync controls | P1 |

**FREE Tier Summary:**
- ✅ All core video editing tools available
- ✅ Can complete tasks (trim, compress, extract audio)
- ✅ WhatsApp-ready compression
- ✅ 720p export (suitable for social media)
- ✅ Ads shown after export only

**PRO Tier Summary:**
- ✅ 1080p (Full HD) export
- ✅ Custom compression settings
- ✅ Output size preview
- ✅ Video speed changer with pitch preservation
- ✅ Replace audio with sync
- ✅ No ads

#### CREATE TOOL ⚠️ **FINAL FREE vs PRO SPLIT**

| Feature | FREE Tier | PRO Tier | Priority |
|---------|-----------|----------|----------|
| **Images to Video** | Up to 10 images | Up to 30 images | P0 |
| - Duration | Fixed (5s per image) | Adjustable (2-10s per image) | P0 |
| - Transitions | Fade only | + Slide, Zoom | P0 |
| - Aspect Ratio | 16:9 only | 9:16, 1:1, 16:9 | P0 |
| - Audio | ✅ Add audio | ✅ Add audio | P0 |
| - Export Quality | 720p | 1080p | P0 |
| - Watermark | Small watermark (bottom-right) | No watermark | P0 |

**FREE Tier Summary:**
- ✅ Create slideshows (up to 10 images)
- ✅ Add background music
- ✅ Fade transitions
- ✅ 720p export
- ⚠️ Small watermark (non-intrusive)
- ⚠️ Fixed duration per image

**PRO Tier Summary:**
- ✅ Up to 30 images
- ✅ Adjustable duration per image
- ✅ Additional transitions (slide, zoom)
- ✅ All aspect ratios (9:16, 1:1, 16:9)
- ✅ 1080p export
- ✅ No watermark
- ✅ No ads

#### UTILITY
| Feature | Description | Priority |
|---------|-------------|----------|
| **My Exports** | List, preview, rename, share, delete | P0 |
| **Settings** | Clear cache, quality presets, restore Pro | P0 |

### 3.2 PHASE 2 FEATURES (Post-Launch)

- Batch processing (Pro users)
- Advanced filters (brightness, contrast, saturation)
- Text overlay on videos
- Audio effects (fade in/out, echo)
- GIF to video converter
- Video to GIF converter
- Background noise removal (audio)

---

## 4. GOOGLE SIGN-IN REQUIREMENT ⚠️ **UPDATED**

### 4.1 Login Policy (FINAL RULES)

**✅ OPTIONAL at First Launch:**
- Users can skip login and use ALL free features
- No forced registration wall
- Full access to all media tools without login

**✅ MANDATORY Before Purchase:**
- Login required when user taps:
  - "Go Pro"
  - "Remove Ads"
  - "Restore Purchase"
- Blocking dialog appears if not logged in
- Clear explanation: "Login required to securely restore your purchase"

### 4.2 Why Google Login is Acceptable

**Play Store Compliant Reasons:**
1. **Purchase Restoration** - Required to restore Pro purchases across devices
2. **Fraud Prevention** - Prevent abuse of free trials/offers
3. **Analytics Consistency** - Track user behavior across sessions
4. **NOT for Social Features** - We're NOT building a social network
5. **NOT for Data Collection** - We only store hashed User ID locally

**What Makes It Safe:**
- Google Sign-In is a standard OAuth flow
- We don't request sensitive scopes (only basic profile: ID)
- No backend storage of user data
- Transparent privacy policy
- App works fully without login (free tier)

### 4.3 First-Launch Login UX (Non-Intrusive) ⚠️ **UPDATED**

**Flow:**
```
App Launch
    ↓
Splash Screen (2s)
    ↓
Welcome Screen
    ├─ App logo + tagline: "Edit Audio & Video Offline"
    ├─ 3 feature highlights (icons + text)
    ├─ "Continue with Google" button (primary)
    ├─ "Skip for now" button (secondary, text-only)
    ├─ Small text: "Login helps restore purchases across devices"
    └─ "Privacy Policy" link
    ↓
User Choice:
    ├─ Taps "Continue with Google" → Google Sign-In Sheet → Home Screen (logged in)
    └─ Taps "Skip for now" → Home Screen (not logged in)
```

**Key UX Principles:**
- **✅ NO forced registration wall** - Skip option always visible
- **✅ Clear value proposition** - "Restore purchases across devices"
- **✅ One-tap sign-in** - Use Google's One Tap API
- **✅ No email/password** - Reduce friction
- **✅ Skip option** - YES (allows full free tier access)

### 4.4 Data Storage Strategy ⚠️ **UPDATED**

| Data Type | Storage Location | Purpose | Stored When |
|-----------|------------------|---------|-------------|
| **User ID (Google, hashed)** | SharedPreferences (encrypted) | Purchase restore, analytics | User logs in |
| **Login Status** | SharedPreferences | Check if user is logged in | User logs in/out |
| **Email** | NOT STORED | Not needed | Never |
| **Display Name** | NOT STORED | Not needed | Never |
| **Profile Picture** | NOT STORED | Not needed | Never |
| **Pro Status** | SharedPreferences + Play Billing cache | Unlock features | After purchase |
| **Export History** | Local SQLite DB | My Exports screen | After export |
| **Settings** | SharedPreferences | User preferences | Always |
| **Processed Files** | MediaStore (scoped storage) | User's media library | After export |

**What is NOT Stored:**
- No backend user database
- No cloud sync of user data
- No email address (even if user logs in)
- No social graph
- No user-generated content on servers

---

## 5. MONETIZATION STRATEGY ⚠️ **FINAL LOCKED SPLIT**

### 5.1 Free Tier (GENEROUS BUT LIMITED)

**What's Included:**
- ✅ **All core tools** - Audio, Video, Create
- ✅ **Full functionality** - Can complete tasks
- ✅ **720p export** - Suitable for social media
- ✅ **No login required** - Use all tools without signing in
- ✅ **Ads only after export** - No ads during editing

**Limitations:**
- ⚠️ Tempo: 0.75x - 1.5x (pitch changes with tempo)
- ⚠️ Pitch: ±2 semitones (tempo changes with pitch)
- ⚠️ Audio join: Up to 2 files only
- ⚠️ Images to Video: Up to 10 images, fixed duration, fade only
- ⚠️ Small watermark on Images to Video
- ⚠️ 720p max export quality
- ❌ No Vocal Focus or Noise Reduction
- ❌ No Video Speed Changer
- ❌ Ads after every export (Interstitial)

**Ad Strategy:** ⚠️ **SAFE & PLAY-STORE COMPLIANT**

**✅ ALLOWED Ad Placements:**

1. **Interstitial Ads (PRIMARY)**
   - Show ONLY after successful export
   - Max 1 ad per export
   - Skippable after 5 seconds
   - Throttled: Max 1 ad per 3 minutes
   - Skip if export failed or user cancelled

2. **Rewarded Ads (OPTIONAL, USER OPT-IN)**
   - User explicitly chooses to watch
   - Benefits:
     - Export in 1080p (one-time)
     - Remove watermark (one export)
     - Unlock advanced feature temporarily (1 hour)
   - Clear "Watch Ad" button, never auto-play

3. **Banner Ads (OPTIONAL, LIMITED)**
   - Home screen (bottom, non-intrusive)
   - My Exports screen (bottom, non-intrusive)
   - Must not overlap content
   - Must not appear near action buttons

**❌ FORBIDDEN Ad Placements:**
- ❌ App open ads
- ❌ Ads on app launch
- ❌ Ads before export
- ❌ Ads during editing, recording, or processing
- ❌ Ads on error screens
- ❌ Ads on permission screens
- ❌ Ads disguised as buttons

**Ad Frequency Rules:**
- Max 1 interstitial per 3 minutes
- Skip ads if user exports multiple times quickly
- No ads immediately after app crash or failed export
- No chaining of ads

**Pro User Rule:**
- Pro users NEVER see any ads (interstitial, rewarded, banner)
- Ads SDK fully disabled for Pro users

### 5.2 Pro Tier (PREMIUM EXPERIENCE)

**Benefits:**
- ✅ **No ads** - Clean experience
- ✅ **1080p (Full HD) exports** - Professional quality
- ✅ **Independent tempo/pitch** - Change speed without affecting pitch, or vice versa
- ✅ **Full range** - Tempo: 0.5x-2x, Pitch: ±12 semitones
- ✅ **Vocal Focus** - Center-channel emphasis (best-effort)
- ✅ **Noise reduction** - Remove background noise
- ✅ **Unlimited audio join** - Merge as many files as needed
- ✅ **Export presets** - Voice note, Podcast, Reels, Music
- ✅ **Video speed changer** - 0.5x-2x with pitch preservation
- ✅ **Replace audio** - With sync controls
- ✅ **Images to Video** - Up to 30 images, all transitions, all aspect ratios
- ✅ **No watermark** - Professional exports
- ✅ **Custom compression** - Control resolution/bitrate
- ✅ **Output size preview** - Know file size before exporting
- ✅ **Faster processing** - Priority queue (future)
- ✅ **All future features** - Unlock everything

**Pricing (India-Focused):** ⚠️ **UPDATED**
- **₹199 Lifetime** (~$2.40 USD) - One-time payment, own forever
- **₹299 Yearly** (~$3.60 USD) - Best value for active users
- **₹49/Month** (Optional, add later) - Flexible option

**Why This Pricing:**
- ₹199 lifetime is impulse-buy territory in India
- ₹299 yearly is less than ₹25/month (very affordable)
- Competitive with InShot (₹500+), VivaVideo (₹600+)
- Targets budget-conscious Indian users

### 5.3 Revenue Projections (Conservative) ⚠️ **UPDATED**

**Assumptions:**
- 10,000 MAU (Month 3)
- 3% conversion to Pro (300 users) - Higher due to generous free tier
- 60% choose lifetime, 40% choose yearly

**Monthly Revenue:**
- Lifetime: 180 × ₹199 = ₹35,820 (one-time, amortized over 12 months = ₹2,985/month)
- Yearly: 120 × ₹299/12 = ₹2,990/month
- **Total Pro:** ~₹6,000/month (~$72 USD)

**Ad Revenue (Free Users):**
- 9,700 free users × 5 exports/month × ₹2 CPM = ₹97,000/month (~$1,164 USD)

**Total Potential:** ~₹1.03 lakh/month (~$1,236 USD) by Month 3

**Note:** Ad revenue is primary monetization initially. Pro revenue grows over time as user base scales.

---

## 6. PLAY STORE SAFETY CHECKLIST

### 6.1 Permissions Required ⚠️ **UPDATED**

| Permission | Reason | Risk Level |
|------------|--------|------------|
| `READ_MEDIA_IMAGES` | Select images for editing | ✅ Low |
| `READ_MEDIA_VIDEO` | Select videos for editing | ✅ Low |
| `READ_MEDIA_AUDIO` | Select audio for editing | ✅ Low |
| `RECORD_AUDIO` ⚠️ **NEW** | Record audio using microphone | ⚠️ Medium |
| `WRITE_EXTERNAL_STORAGE` | (API < 29 only) Save exports | ✅ Low |
| `INTERNET` | Ads, Google Sign-In, Analytics | ✅ Low |
| `ACCESS_NETWORK_STATE` | Check connectivity for ads | ✅ Low |
| `FOREGROUND_SERVICE` | Background processing notification | ✅ Low |
| `WAKE_LOCK` | Prevent sleep during export | ⚠️ Medium |

**Permissions NOT Needed:**
- ❌ Camera (not capturing video)
- ❌ Location (not relevant)
- ❌ Contacts (not needed)

### 6.2 Policy Compliance

**✅ SAFE:**
- Editing user's own media (no copyright issues)
- Offline processing (no data collection concerns)
- Google Sign-In (standard OAuth)
- AdMob (Google's own ad network)
- Clear privacy policy

**❌ AVOID:**
- No YouTube/Instagram downloaders (DMCA violations)
- No "download from URL" features
- No pre-loaded copyrighted media
- No misleading ads ("Free Instagram followers")
- No background location tracking

### 6.3 Privacy Policy Requirements

**Must Include:**
1. What data we collect (User ID, email, device info)
2. Why we collect it (purchase restore, analytics, ads)
3. Third-party services (Google Sign-In, AdMob, Play Billing)
4. Data retention (local only, deleted on app uninstall)
5. User rights (delete account, export data)
6. Contact email for support

**Template:** Use Google's Privacy Policy Generator + customize

---

## 8. UI / UX DESIGN REQUIREMENTS ⚠️ **NEW SECTION**

### 8.1 Design Philosophy
- **Clean & Minimal:** Focus on content (media), minimize chrome.
- **Utility-First:** Large touch targets, clear labels, immediate feedback.
- **Material 3:** Follow Google's latest design guidelines (dynamic color optional, standard components mandatory).
- **Dark-Mode Friendly:** Primary interface is dark for media consumption.
- **Micro-Interactions:** Subtle haptics on success/error, progress indicators.

### 8.2 Responsive Design (Mandatory)
The UI must adapt to different screen sizes using Jetpack Compose `WindowSizeClass`.

| Screen Size | Layout Behavior | Navigation |
|-------------|-----------------|------------|
| **Compact (Phone)** | Single-column, vertical scroll | Bottom Bar (optional) or Grid Hub |
| **Medium (Foldable/Tablet)** | Two-column, side-by-side (List/Detail) | Rail Navigation |
| **Expanded (Desktop/Table)** | Three-column, dashboard style | Permanent Drawer |

**Key Adaptations:**
- **Grid Layouts:** 2 columns on phone -> 3/4 columns on tablet.
- **Dialogs:** Bottom sheet on phone -> Centered dialog on tablet.
- **Player Controls:** Stacked below on phone -> Side-by-side on tablet.

### 8.3 Required Screens
1.  **First Launch / Login:** Branding, value prop, Google Sign-In, Skip.
2.  **Home Screen:** Dashboard with tool categories (Audio, Video, Create).
3.  **Generic Audio Tool:** File picker, waveform, trim handles, playback controls.
4.  **Audio Recorder:** Large record button, timer, visualizer (bar graph).
5.  **Generic Video Tool:** Video player, timeline strip, compression/speed options.
6.  **Image → Video:** Grid of selected images, reorder drag-drop, duration slider.
7.  **Export Bottom Sheet:** Format (MP3/M4A/MP4), Quality (720p/1080p), Ad options.
8.  **Pro Upgrade:** Feature comparison list, pricing cards, restore purchase.
9.  **My Exports:** Gallery view of generated content, share/delete actions.
10. **Settings:** Cache management, policy links, version info.

### 7.3 Month 3 (Growth Phase)

- 10,000 installs
- 30% D30 retention
- 5 exports per user
- 2% Pro conversion
- 4.0+ Play Store rating

---

## 8. MVP SCOPE DEFINITION

**IN SCOPE (Must Have):**
- Audio Cutter, Joiner
- Video Cutter, Size Reducer, to Audio
- Images to Video (basic)
- My Exports
- Google Sign-In
- Pro unlock (one-time purchase only)
- Interstitial ads

**OUT OF SCOPE (Phase 2):**
- Silence Remover (complex algorithm)
- Volume Normalizer (nice-to-have)
- Speed Changer (can add later)
- Mute/Replace Audio (can add later)
- Subscription billing (add after validating one-time sales)
- Batch processing

**Rationale:** Ship fast, validate core value, iterate based on user feedback.

---

## 9. COMPETITIVE ANALYSIS

**Existing Apps:**
- **InShot** (100M+ downloads) - Feature-rich but cluttered UI
- **VivaVideo** (500M+ downloads) - Heavy, slow, aggressive ads
- **Video Converter** (10M+ downloads) - Outdated UI, limited features

**Our Differentiation:**
- ✅ Faster (native FFmpeg, no bloat)
- ✅ Cleaner UI (Material 3 design)
- ✅ India pricing (₹299 vs ₹500+)
- ✅ Offline-first (no cloud dependency)
- ✅ No watermarks on free tier

---

## 10. RISK MITIGATION

| Risk | Impact | Mitigation |
|------|--------|------------|
| FFmpeg crashes on low-end devices | High | Test on Android 8+ devices, add crash reporting |
| Large file processing (>500MB) | High | Warn user, use WorkManager for background processing |
| Play Store rejection | Critical | Follow all policies, clear privacy policy, no downloaders |
| Low conversion rate | Medium | A/B test pricing, add rewarded ads for HD unlock |
| User churn after 1 use | Medium | Push notifications for new features, tips |

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-09  
**Status:** Ready for Development
