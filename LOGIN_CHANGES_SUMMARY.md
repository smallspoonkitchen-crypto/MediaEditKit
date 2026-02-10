# UPDATED REQUIREMENTS - LOGIN CHANGES SUMMARY
## Final Login Rules Implementation

**Last Updated:** 2026-02-09  
**Status:** ⚠️ **CRITICAL CHANGES APPLIED**

---

## 🔄 WHAT CHANGED

### Previous Requirement (REJECTED)
- ❌ **Mandatory login at first app launch**
- ❌ User must sign in with Google before using any features
- ❌ No skip option on welcome screen

### New Requirement (FINAL)
- ✅ **Optional login at first app launch**
- ✅ User can skip login and use ALL free features
- ✅ **Mandatory login ONLY before purchase actions**

---

## 📋 UPDATED SECTIONS

### 1. PRODUCT_REQUIREMENTS.md ⚠️ **UPDATED**

**Section 4: Google Sign-In Requirement**

**Changes:**
- Added "Login Policy (FINAL RULES)" section
- Clarified optional login at first launch
- Clarified mandatory login before purchase
- Updated welcome screen flow to include "Skip for now" button
- Updated data storage to store hashed user ID only (no email)
- Added "Login Status" to stored data

**Key Points:**
```markdown
✅ OPTIONAL at First Launch:
- Users can skip login and use ALL free features
- No forced registration wall
- Full access to all media tools without login

✅ MANDATORY Before Purchase:
- Login required when user taps: "Go Pro", "Remove Ads", "Restore Purchase"
- Blocking dialog appears if not logged in
- Clear explanation: "Login required to securely restore your purchase"
```

---

### 2. USER_FLOWS.md ⚠️ **UPDATED**

**Flow 1: First App Launch + Optional Google Login**

**Changes:**
- Welcome screen now has TWO buttons:
  - "Continue with Google" (primary)
  - "Skip for now" (text-only)
- Added flow for skip option → mark welcome seen → navigate to home (not logged in)
- Splash screen checks if welcome has been seen (not login status)
- User can access all free features without logging in

**Flow 6: Pro Upgrade (With Mandatory Login)**

**Changes:**
- Added login status check BEFORE billing
- Added blocking dialog if user not logged in
- Added detailed login-required dialog UI
- Added restore purchases flow with login check
- Added error handling for login cancel, login failure
- Added code examples for UpgradeViewModel and UpgradeScreen

**New Sections:**
- 6.2: Login-Required Dialog (Detailed)
- 6.3: Restore Purchases Flow (With Login Check)
- 6.4: Error Handling
- 6.5: Code Implementation Notes

---

### 3. TECHNICAL_ARCHITECTURE.md ⚠️ **UPDATED**

**Section 8: Google Sign-In Implementation**

**Changes:**
- Added `isLoggedIn()` method to UserRepository
- Added `getUserId()` method to UserRepository
- Added `signOut()` method to UserRepository
- Added `hashUserId()` method (SHA-256 hashing)
- User model now stores ONLY hashed ID (no email, no display name)
- UserPreferences now has:
  - `hasSeenWelcome()` method
  - `markWelcomeSeen()` method
  - Separate login status flag

**New Sections:**
- 8.3: Welcome Screen with Skip Option (NEW)
- 8.4: Welcome ViewModel (NEW)

**Code Examples:**
- Complete WelcomeScreen composable with skip button
- Complete WelcomeViewModel with skip flow
- Updated UserRepository with login state management
- Updated UserPreferences with welcome state

---

### 4. DEVELOPMENT_TASKS.md ⚠️ **UPDATED**

**Phase 2: Authentication & Navigation**

**Updated Tasks:**
- **TASK-009:** Now includes login state management (isLoggedIn, getUserId, signOut)
- **TASK-009a:** NEW - Create UserPreferences with welcome state
- **TASK-010:** Now includes skip button and both sign-in/skip flows
- **TASK-010a:** NEW - Create WelcomeViewModel
- **TASK-011:** Now checks welcome state (not login status)

**Phase 10: Monetization**

**Updated Tasks:**
- **TASK-061:** Now includes login check before billing
- **TASK-061a:** NEW - Create login-required dialog
- **TASK-062:** Now includes login check before restore
- **TASK-063a:** NEW - Implement UpgradeViewModel with login enforcement

**New Task Count:**
- Previous: 83 tasks
- New: **87 tasks** (+4 tasks)

**Time Estimates:**
- Phase 2: +6 hours (now ~28 hours)
- Phase 10: +7 hours (now ~36 hours)
- **Total: +13 hours** (still within 6-8 week timeline)

---

## 🔑 KEY IMPLEMENTATION POINTS

### 1. Welcome Screen Flow

```kotlin
// Two buttons:
Button(onClick = { signIn() }) {
    Text("Continue with Google")
}

TextButton(onClick = { skipLogin() }) {
    Text("Skip for now")
}
```

### 2. Purchase Flow with Login Check

```kotlin
fun onSubscribeClicked(productId: String) {
    if (!userRepository.isLoggedIn()) {
        _uiState.value = UiState.ShowLoginRequired
        return
    }
    launchBillingFlow(productId)
}
```

### 3. Login-Required Dialog

```kotlin
AlertDialog(
    title = { Text("Login Required") },
    text = { Text("To securely restore your purchase...") },
    confirmButton = {
        Button(onClick = { signIn() }) {
            Text("Continue with Google")
        }
    },
    dismissButton = {
        TextButton(onClick = { dismiss() }) {
            Text("Cancel")
        }
    }
)
```

### 4. Data Storage (Hashed User ID Only)

```kotlin
// Store hashed user ID
val hashedUserId = hashUserId(credential.id)
preferences.saveUser(User(id = hashedUserId))

// Do NOT store email or display name
```

---

## ✅ PLAY STORE COMPLIANCE

### Why This Approach is Safe

**✅ App works without login:**
- All free features accessible without login
- No forced registration wall
- User can skip login indefinitely

**✅ Login is justified for purchase:**
- Required for purchase restoration across devices
- Required for fraud prevention
- Clear explanation shown to user

**✅ Minimal data collection:**
- Only hashed user ID stored
- No email, no display name
- No backend storage

**✅ Transparent to user:**
- Clear explanation: "Login helps restore purchases across devices"
- User chooses to login (not forced)
- Privacy policy explains data usage

---

## 📊 TESTING CHECKLIST

### Test Scenarios

**Scenario 1: First launch, skip login**
- [ ] Welcome screen shows with skip button
- [ ] Tap "Skip for now"
- [ ] Navigate to home screen (not logged in)
- [ ] All free tools work without login
- [ ] Ads show after export

**Scenario 2: First launch, sign in**
- [ ] Welcome screen shows with sign-in button
- [ ] Tap "Continue with Google"
- [ ] Google sign-in sheet appears
- [ ] Sign in successfully
- [ ] Navigate to home screen (logged in)
- [ ] All free tools work

**Scenario 3: Try to purchase without login**
- [ ] Skip login on welcome screen
- [ ] Navigate to Upgrade screen
- [ ] Tap "Subscribe"
- [ ] Login-required dialog appears
- [ ] Tap "Cancel" → return to Upgrade screen
- [ ] Tap "Subscribe" again
- [ ] Tap "Continue with Google" → sign in
- [ ] Billing flow launches after sign-in

**Scenario 4: Try to restore purchase without login**
- [ ] Skip login on welcome screen
- [ ] Navigate to Settings
- [ ] Tap "Restore Purchases"
- [ ] Login-required dialog appears
- [ ] Sign in successfully
- [ ] Restore purchases flow continues

**Scenario 5: Second app launch (already seen welcome)**
- [ ] App launches
- [ ] Splash screen shows
- [ ] Navigate directly to home screen (skip welcome)
- [ ] User can use app (logged in or not)

---

## 🚨 CRITICAL REMINDERS

### DO NOT:
- ❌ Force login at app launch
- ❌ Block free features if user not logged in
- ❌ Store email address (even if user logs in)
- ❌ Show login prompt for free features

### DO:
- ✅ Allow skip on welcome screen
- ✅ Check login status before purchase
- ✅ Show clear explanation in login-required dialog
- ✅ Hash user ID before storing
- ✅ Store login status separately

---

## 📝 NEXT STEPS

1. **Review all updated documents:**
   - PRODUCT_REQUIREMENTS.md
   - USER_FLOWS.md
   - TECHNICAL_ARCHITECTURE.md
   - DEVELOPMENT_TASKS.md

2. **Update implementation plan:**
   - Add 4 new tasks to Phase 2 and Phase 10
   - Allocate +13 hours to timeline

3. **Start development:**
   - Follow DEVELOPMENT_TASKS.md sequentially
   - Implement welcome screen with skip option first
   - Implement login-required dialog before billing integration

4. **Test thoroughly:**
   - Test all scenarios in testing checklist
   - Verify app works without login
   - Verify purchase requires login

---

## 📞 QUESTIONS?

**Q: Can users use the app forever without logging in?**  
A: Yes, as long as they only use free features.

**Q: What happens if user tries to purchase without login?**  
A: Blocking dialog appears requiring Google Sign-In.

**Q: What data is stored when user logs in?**  
A: Only hashed user ID (SHA-256). No email, no display name.

**Q: Can user sign out after logging in?**  
A: Yes, via Settings screen. But they'll need to sign in again to purchase.

**Q: Is this Play Store compliant?**  
A: Yes. App works without login, login is justified for purchase restoration, minimal data collection.

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-09  
**Status:** Ready for Implementation
