# HOME SCREEN DESIGN
## Text-Based Wireframe & Navigation Structure

---

## 1. HOME SCREEN LAYOUT

```
┌─────────────────────────────────────────┐
│  [☰]  MediaKit            [⚙️] [👤Pro] │  ← Header
├─────────────────────────────────────────┤
│                                         │
│  🎵 AUDIO TOOLS                         │  ← Section Header
│  ┌─────────┬─────────┬─────────┐       │
│  │  🎙️     │  ✂️     │  🔗     │       │
│  │ Record  │  Cut    │  Join   │       │
│  │  Audio  │  Audio  │  Audio  │       │
│  └─────────┴─────────┴─────────┘       │
│  ┌─────────┬─────────┐                 │
│  │  📊     │  🔇     │                 │
│  │ Volume  │ Remove  │                 │
│  │ Boost   │ Silence │                 │
│  └─────────┴─────────┘                 │
│                                         │
│  🎬 VIDEO TOOLS                         │  ← Section Header
│  ┌─────────┬─────────┬─────────┐       │
│  │  ✂️     │  📦     │  🎵     │       │
│  │  Cut    │ Reduce  │ Extract │       │
│  │  Video  │  Size   │  Audio  │       │
│  └─────────┴─────────┴─────────┘       │
│  ┌─────────┬─────────┐                 │
│  │  🔇     │  ⚡     │                 │
│  │  Mute   │ Change  │                 │
│  │  Video  │  Speed  │                 │
│  └─────────┴─────────┘                 │
│                                         │
│  ✨ CREATE                              │  ← Section Header
│  ┌─────────────────────────────┐       │
│  │  🖼️ ➜ 🎬                    │       │
│  │  Images to Video            │       │
│  │  Add music & transitions    │       │
│  └─────────────────────────────┘       │
│                                         │
│  📂 MY EXPORTS                          │  ← Quick Access
│  ┌─────────────────────────────┐       │
│  │  📁 View all exports (12)   │       │
│  └─────────────────────────────┘       │
│                                         │
└─────────────────────────────────────────┘
```

---

## 2. HEADER COMPONENTS

### 2.1 Top Bar Elements

```
[☰ Menu]  MediaKit                    [⚙️ Settings] [👤 Upgrade]
```

**Left:**
- **Hamburger Menu (☰)** - Opens drawer (optional, can be removed for simplicity)

**Center:**
- **App Name** - "MediaKit" (or final name)

**Right:**
- **Settings Icon (⚙️)** - Opens settings screen
- **Pro Badge (👤)** - Shows "Pro" if unlocked, "Upgrade" if free user (tappable)

---

## 3. TOOL CARD DESIGN

### 3.1 Standard Tool Card

```
┌─────────────┐
│     🎵      │  ← Icon (48dp)
│             │
│   Cut Audio │  ← Tool Name (14sp, bold)
└─────────────┘
```

**Specifications:**
- Card size: 100dp × 100dp
- Corner radius: 12dp
- Elevation: 2dp (Material 3)
- Background: Surface color
- Icon size: 48dp
- Text: 14sp, Medium weight
- Padding: 12dp

### 3.2 Featured Tool Card (Images to Video)

```
┌─────────────────────────────────┐
│         🖼️ ➜ 🎬                 │  ← Icons (40dp each)
│                                 │
│      Images to Video            │  ← Title (16sp, bold)
│   Add music & transitions       │  ← Subtitle (12sp, gray)
└─────────────────────────────────┘
```

**Specifications:**
- Card size: Full width - 32dp margin
- Height: 120dp
- Corner radius: 16dp
- Elevation: 4dp
- Background: Gradient (primary to secondary)
- Text color: White

---

## 4. ICON NAMING CONVENTIONS

### 4.1 Audio Tools ⚠️ **UPDATED**

| Tool | Icon | Resource Name | Emoji Fallback |
|------|------|---------------|----------------|
| Audio Recorder ⚠️ **NEW** | Microphone | `ic_audio_recorder` | 🎙️ |
| Audio Cutter | Scissors | `ic_audio_cut` | ✂️ |
| Audio Joiner | Link/Chain | `ic_audio_join` | 🔗 |
| Volume Normalizer | Equalizer | `ic_volume_boost` | 📊 |
| Silence Remover | Mute | `ic_silence_remove` | 🔇 |

### 4.2 Video Tools

| Tool | Icon | Resource Name | Emoji Fallback |
|------|------|---------------|----------------|
| Video Cutter | Scissors | `ic_video_cut` | ✂️ |
| Size Reducer | Compress | `ic_video_compress` | 📦 |
| Video to Audio | Music Note | `ic_video_to_audio` | 🎵 |
| Mute Video | Mute | `ic_video_mute` | 🔇 |
| Speed Changer | Lightning | `ic_video_speed` | ⚡ |

### 4.3 Create Tool

| Tool | Icon | Resource Name | Emoji Fallback |
|------|------|---------------|----------------|
| Images to Video | Image + Video | `ic_images_to_video` | 🖼️➜🎬 |

### 4.4 Utility

| Tool | Icon | Resource Name | Emoji Fallback |
|------|------|---------------|----------------|
| My Exports | Folder | `ic_my_exports` | 📁 |
| Settings | Gear | `ic_settings` | ⚙️ |
| Upgrade to Pro | Crown | `ic_upgrade_pro` | 👑 |

---

## 5. NAVIGATION STRUCTURE

### 5.1 Primary Navigation (Bottom Nav - OPTIONAL)

**Option A: No Bottom Nav (Recommended for MVP)**
- Simpler, less clutter
- All tools on home screen
- Settings in top-right

**Option B: Bottom Nav (If adding more sections later)**

```
┌─────────────────────────────────────────┐
│                                         │
│         [Main Content Area]             │
│                                         │
├─────────────────────────────────────────┤
│  🏠 Home  │  📂 Exports  │  ⚙️ Settings │
└─────────────────────────────────────────┘
```

**Verdict:** Skip bottom nav for MVP. Add only if user testing shows need.

### 5.2 Screen Hierarchy ⚠️ **UPDATED**

```
Home Screen
├── Audio Tools
│   ├── Audio Recorder Screen ⚠️ **NEW**
│   │   └── Fine-Tune Screen ⚠️ **NEW**
│   ├── Audio Cutter Screen
│   ├── Audio Joiner Screen
│   ├── Volume Normalizer Screen
│   └── Silence Remover Screen
├── Video Tools
│   ├── Video Cutter Screen
│   ├── Size Reducer Screen
│   ├── Video to Audio Screen
│   ├── Mute Video Screen
│   └── Speed Changer Screen
├── Create
│   └── Images to Video Screen
├── My Exports Screen
│   └── Export Detail Screen
├── Settings Screen
│   ├── Clear Cache
│   ├── Export Quality
│   ├── Restore Purchases
│   └── Privacy Policy
└── Upgrade to Pro Screen
```

---

## 6. HOME SCREEN STATES

### 6.1 First-Time User (After Login)

```
┌─────────────────────────────────────────┐
│  [☰]  MediaKit            [⚙️] [Upgrade]│
├─────────────────────────────────────────┤
│                                         │
│  👋 Welcome to MediaKit!                │
│  Edit audio, video, and create content │
│  100% offline, no cloud uploads needed  │
│                                         │
│  [Dismiss]                              │
│                                         │
│  🎵 AUDIO TOOLS                         │
│  [Tool cards...]                        │
└─────────────────────────────────────────┘
```

**Tooltip:** Show once, dismissible, stored in SharedPreferences.

### 6.2 Free User (Normal State)

```
┌─────────────────────────────────────────┐
│  [☰]  MediaKit            [⚙️] [Upgrade]│
├─────────────────────────────────────────┤
│                                         │
│  🎵 AUDIO TOOLS                         │
│  [Tool cards...]                        │
│                                         │
│  🎬 VIDEO TOOLS                         │
│  [Tool cards...]                        │
│                                         │
│  ✨ CREATE                              │
│  [Images to Video card]                 │
│                                         │
│  📂 MY EXPORTS (12)                     │
│  [View all button]                      │
│                                         │
│  ┌─────────────────────────────────┐   │
│  │  🎉 Upgrade to Pro              │   │  ← Upgrade CTA
│  │  Remove ads, HD exports & more  │   │
│  │  [Upgrade Now]                  │   │
│  └─────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

### 6.3 Pro User (Normal State)

```
┌─────────────────────────────────────────┐
│  [☰]  MediaKit              [⚙️] [👑Pro]│  ← Pro badge
├─────────────────────────────────────────┤
│                                         │
│  🎵 AUDIO TOOLS                         │
│  [Tool cards...]                        │
│                                         │
│  🎬 VIDEO TOOLS                         │
│  [Tool cards...]                        │
│                                         │
│  ✨ CREATE                              │
│  [Images to Video card]                 │
│                                         │
│  📂 MY EXPORTS (12)                     │
│  [View all button]                      │
│                                         │
│  [No upgrade CTA - more space for tools]│
└─────────────────────────────────────────┘
```

---

## 7. RESPONSIVE DESIGN

### 7.1 Phone (Portrait)

- **Grid:** 3 columns for tool cards
- **Spacing:** 16dp between cards
- **Margins:** 16dp left/right

### 7.2 Tablet (Landscape)

- **Grid:** 5 columns for tool cards
- **Spacing:** 20dp between cards
- **Margins:** 32dp left/right
- **Max width:** 1200dp (centered)

### 7.3 Small Phones (<360dp width)

- **Grid:** 2 columns for tool cards
- **Font size:** Reduce by 2sp
- **Icon size:** 40dp instead of 48dp

---

## 8. INTERACTION PATTERNS

### 8.1 Tool Card Tap

```
User taps "Cut Audio" card
    ↓
Ripple effect animation
    ↓
Navigate to Audio Cutter Screen
    ↓
Show file picker
```

### 8.2 Long Press (Optional)

```
User long-presses tool card
    ↓
Show tooltip: "Cut and trim your audio files"
```

**Verdict:** Skip for MVP. Add if users request help.

### 8.3 Upgrade CTA Tap

```
User taps "Upgrade Now"
    ↓
Navigate to Upgrade Screen
    ↓
Show pricing options
```

---

## 9. ACCESSIBILITY

### 9.1 Content Descriptions

```kotlin
// Example for Audio Cutter card
contentDescription = "Audio Cutter. Trim and cut your audio files."
```

### 9.2 Minimum Touch Targets

- All cards: 48dp × 48dp minimum
- Buttons: 48dp height minimum

### 9.3 Color Contrast

- Text on background: 4.5:1 ratio (WCAG AA)
- Icons on background: 3:1 ratio

---

## 10. MATERIAL 3 DESIGN TOKENS

### 10.1 Colors

```kotlin
// Light Theme
val primaryColor = Color(0xFF6200EE)       // Purple
val secondaryColor = Color(0xFF03DAC6)     // Teal
val backgroundColor = Color(0xFFFFFBFE)    // Off-white
val surfaceColor = Color(0xFFFFFFFF)       // White
val errorColor = Color(0xFFB00020)         // Red

// Dark Theme
val primaryColor = Color(0xFFBB86FC)       // Light purple
val secondaryColor = Color(0xFF03DAC6)     // Teal
val backgroundColor = Color(0xFF121212)    // Dark gray
val surfaceColor = Color(0xFF1E1E1E)       // Lighter gray
val errorColor = Color(0xFFCF6679)         // Light red
```

### 10.2 Typography

```kotlin
// Material 3 Type Scale
displayLarge: 57sp, Regular
displayMedium: 45sp, Regular
displaySmall: 36sp, Regular
headlineLarge: 32sp, Regular
headlineMedium: 28sp, Regular
headlineSmall: 24sp, Regular
titleLarge: 22sp, Medium        ← Section headers
titleMedium: 16sp, Medium       ← Tool card titles
titleSmall: 14sp, Medium
bodyLarge: 16sp, Regular
bodyMedium: 14sp, Regular       ← Descriptions
bodySmall: 12sp, Regular
labelLarge: 14sp, Medium        ← Buttons
labelMedium: 12sp, Medium
labelSmall: 11sp, Medium
```

### 10.3 Elevation

```kotlin
// Card elevations
level0: 0dp     // Flat
level1: 1dp     // Slightly raised
level2: 3dp     // Standard cards
level3: 6dp     // Raised cards
level4: 8dp     // Dialogs
level5: 12dp    // Modals
```

---

## 11. IMPLEMENTATION NOTES

### 11.1 Home Screen Composable Structure

```kotlin
@Composable
fun HomeScreen() {
    Scaffold(
        topBar = { HomeTopBar() },
        content = { padding ->
            LazyColumn(modifier = Modifier.padding(padding)) {
                item { WelcomeBanner() }  // First-time only
                item { AudioToolsSection() }
                item { VideoToolsSection() }
                item { CreateToolSection() }
                item { MyExportsSection() }
                item { UpgradeCTA() }  // Free users only
            }
        }
    )
}
```

### 11.2 Tool Card Component

```kotlin
@Composable
fun ToolCard(
    icon: ImageVector,
    title: String,
    onClick: () -> Unit
) {
    Card(
        modifier = Modifier
            .size(100.dp)
            .clickable(onClick = onClick),
        elevation = CardDefaults.cardElevation(defaultElevation = 2.dp),
        shape = RoundedCornerShape(12.dp)
    ) {
        Column(
            modifier = Modifier.fillMaxSize(),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center
        ) {
            Icon(
                imageVector = icon,
                contentDescription = null,
                modifier = Modifier.size(48.dp)
            )
            Spacer(modifier = Modifier.height(8.dp))
            Text(
                text = title,
                style = MaterialTheme.typography.titleMedium,
                textAlign = TextAlign.Center
            )
        }
    }
}
```

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-09  
**Status:** Ready for UI Implementation
