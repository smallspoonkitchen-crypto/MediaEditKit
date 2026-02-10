# UI / UX DESIGN PLAN & IMPLEMENTATION GUIDE
## Jetpack Compose Implementation

**Last Updated:** 2026-02-09
**Status:** ✅ **APPROVED**

---

## 1. DESIGN SYSTEM (Material 3)

### 1.1 Color Palette (Dark Theme First)
We will use a modern, dark-themed palette to reduce eye strain and look professional.

| Color Token | Hex Code | Usage |
|-------------|----------|-------|
| `primary` | `#BB86FC` | Main action buttons (FABs, distinct actions) |
| `onPrimary` | `#000000` | Text on primary buttons |
| `primaryContainer` | `#3700B3` | Selected states, less prominent actions |
| `secondary` | `#03DAC6` | Accents, sliders, progress bars |
| `background` | `#121212` | App background |
| `surface` | `#1E1E1E` | Card backgrounds, dialogs, bottom sheets |
| `error` | `#CF6679` | Error messages, destructive actions |
| `onBackground` | `#FFFFFF` | Primary text |
| `onSurface` | `#E0E0E0` | Secondary text |

### 1.2 Typography (Roboto / Inter)
Standard Android typography scale.

- **Headline Large:** 32sp (Welcome titles)
- **Headline Medium:** 28sp (Screen titles)
- **Title Medium:** 16sp (Card titles)
- **Body Large:** 16sp (Main content)
- **Body Medium:** 14sp (Secondary text)
- **Label Large:** 14sp (Button text)

### 1.3 Spacing & Layout
- **Grid Unit:** 8dp
- **Screen Padding:** 16dp (standard), 24dp (tablet)
- **Card Corner Radius:** 16dp
- **Button Corner Radius:** 50% (Pill shape) of 8dp

---

## 2. RESPONSIVE LAYOUT STRATEGY

We will use `WindowSizeClass` to adapt layouts.

### 2.1 Compact Width (Phone Portrait)
- **Home Screen:** Single column vertical scroll or 2-column grid.
- **Tools:** Vertical stack (Preview on top, controls below).
- **Navigation:** None (Home is hub) or simple back stack.

### 2.2 Medium Width (Foldable / Large Phone Landscape)
- **Home Screen:** 3-column grid.
- **Tools:** Side-by-side (Preview left, controls right).

### 2.3 Expanded Width (Tablet)
- **Home Screen:** 4-column grid or masonry layout.
- **Tools:** Two-pane layout (List left, Details right) or Centered content with wide margins.

---

## 3. SCREEN SPECIFICATIONS (Jetpack Compose)

### 3.1 First Launch / Login Screen
*Goal: Onboard user without friction.*
- **Layout:** Vertical Column, centered content.
- **Components:**
  - `Image` (Logo)
  - `Text` (Welcome Title & "Offline Media Tools")
  - `Spacer` (weight 1f to push buttons down)
  - `Button` ("Continue with Google") - *Primary*
  - `TextButton` ("Skip for now") - *Secondary*

### 3.2 Home Screen
*Goal: Quick access to tools.*
- **Layout:** `LazyVerticalGrid`
- **Sections:**
  - **Header:** App Bar with Settings icon & Pro badge.
  - **Audio Tools:** Grid items (`Card` with `Icon` + `Text`).
  - **Video Tools:** Grid items.
  - **Create:** Featured card (wider width).
  - **My Exports:** Horizontal `LazyRow` or simple button to open list.
  - **Banner Ad:** Pinned to bottom (if free user).

### 3.3 Generic Audio Tool Screen
*Goal: Precise control.*
- **Layout:** `Scaffold` with TopBar.
- **Content:**
  - **File Picker:** Large box "Tap to Select Audio" (if no file).
  - **Waveform:** Custom Canvas or library view.
  - **Controls:** `Slider` for parameters (Speed, Pitch).
  - **Preview:** Play/Pause `IconButton`.
- **Bottom Bar:** "Export" button (Floating or fixed width).

### 3.4 Audio Recorder Screen
*Goal: Simple capture.*
- **Layout:** Box with centered visualization.
- **Components:**
  - **Timer:** Large text ("00:00").
  - **Visualizer:** Dynamic bars based on amplitude.
  - **Actions:** Row of buttons [Cancel] [Record/Pause] [Stop/Save].

### 3.5 Generic Video Tool Screen
*Goal: Visual feedback.*
- **Layout:** Column.
- **Components:**
  - **Preview:** `ExoPlayer` view (aspect ratio aware).
  - **Timeline:** Range slider for trimming.
  - **Options:** `FlowRow` of `FilterChip` (Quality presets) or `Slider` (Speed).
  - **Export:** Primary Button.

### 3.6 Image → Video Screen
*Goal: Story creation.*
- **Layout:** Column.
- **Components:**
  - **Grid:** `LazyVerticalGrid` of selected images (reorderable).
  - **Add Button:** "+" card.
  - **Settings:** Section for Duration (`Slider`) & Aspect Ratio (`SegmentedButton`).
  - **Audio:** "Add Music" row.

### 3.7 Export Bottom Sheet
*Goal: Finalize & Monetize.*
- **Implementation:** `ModalBottomSheet`.
- **Content:**
  - **Title:** "Export Settings".
  - **Format:** `RadioGroup` (MP3/M4A).
  - **Quality:** `RadioGroup` (Standard vs HD [Pro]).
  - **Ad Option:** "Watch Ad for HD" (if Free).
  - **Buttons:** [Cancel] [Export].

### 3.8 Pro Upgrade Screen
*Goal: Convert users.*
- **Layout:** Scrollable Column.
- **Content:**
  - **Hero:** "Unlock Pro" graphic.
  - **Feature List:** Rows with checkmarks (No Ads, HD, etc.).
  - **Pricing:** Cards for "Lifetime" and "Yearly".
  - **CTA:** "Purchase" sticky button.
  - **Restore:** Text button at bottom.

### 3.9 My Exports Screen
*Goal: File management.*
- **Layout:** `LazyColumn`.
- **Items:**
  - Thumbnail (Video/Image) or Icon (Audio).
  - Filename & Date.
  - Action menu (Share, Delete).
  - Empty State graphic.

### 3.10 Settings Screen
*Goal: Configuration.*
- **Layout:** `Column`.
- **Preferences:** "Clear Cache", "Default Quality".
- **Legal:** "Privacy Policy", "Terms".
- **Info:** App Version.

---

## 4. REUSABLE UI COMPONENTS

We will create a specific `components` package:
- `AppTopBar`: Standard navigation header.
- `PrimaryButton`: Styled action button.
- `ToolCard`: Standard grid item for tools.
- `LoadingDialog`: Non-blocking overlay with progress.
- `ExportSuccessDialog`: Standard result view with Share intent.
- `ProBadge`: Small icon/text for paid features.
- `AdBanner`: Wrapper that hides itself for Pro users.

---

## 5. UI IMPLEMENTATION STEPS

1.  **Theme Setup:** Define `Color.kt`, `Type.kt`, `Theme.kt`.
2.  **Navigation:** Setup `NavHost` and routes.
3.  **Core Components:** Build buttons, cards, app bars.
4.  **Screens (Order of Priority):**
    - Home
    - Generic Tool Template
    - First Tool (e.g., Audio Cutter)
    - Export Flow
    - Upgrade Screen
5.  **Refinement:** Add animations, dark mode tweaks, tablet layout checks.
