## FLOW 2A: AUDIO RECORDER + FINE-TUNE ⚠️ **NEW**

### 2A.1 Flow Diagram

```
Home Screen
    ↓
User taps "Audio Recorder" card
    ↓
Navigate to Audio Recorder Screen
    ↓
Check microphone permission
    ├─ Granted → Continue
    └─ Not granted → Request permission → Continue or exit
    ↓
Show Recorder UI
    ├─ [🔴 Record] button (large, center)
    ├─ Timer: "00:00"
    ├─ Waveform visualization (live)
    └─ [Cancel] button
    ↓
User taps [Record]
    ↓
Start recording
    ├─ Button changes to [⏸ Pause]
    ├─ Timer starts: "00:01", "00:02"...
    ├─ Waveform animates (live audio levels)
    └─ [⏹ Stop] button appears
    ↓
User taps [Pause] (optional)
    ↓
Pause recording
    ├─ Button changes to [▶ Resume]
    ├─ Timer pauses
    └─ Waveform freezes
    ↓
User taps [Resume]
    ↓
Resume recording
    ↓
User taps [Stop]
    ↓
Stop recording
    ↓
Save recording to temp cache
    ↓
Navigate to Fine-Tune Screen (automatically)
    ↓
Show Fine-Tune UI
    ├─ Waveform (full recording)
    ├─ Playback controls
    ├─ Fine-tune tools (see below)
    └─ [Export] button
    ↓
User applies fine-tune adjustments:
    ├─ Trim (drag handles)
    ├─ Speed (0.5x - 2x slider)
    ├─ Volume gain (slider)
    ├─ Fade in/out (toggle)
    ├─ Noise reduction (Pro only)
    └─ Silence removal (toggle)
    ↓
User taps [Export]
    ↓
Show export options dialog
    ├─ Format: MP3 / M4A
    ├─ Preset: Voice note / Podcast / Reels (Pro only)
    ├─ Quality: Standard (free) / HD (Pro)
    └─ [Export] [Cancel]
    ↓
User taps [Export]
    ↓
Check Pro status for advanced features
    ├─ Free: Basic tempo, no noise reduction, no presets
    └─ Pro: Pitch-preserved tempo, noise reduction, presets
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
Save to MediaStore (Music/MediaKit/Recordings/)
    ↓
Show success dialog
    ├─ "Recording saved successfully!"
    ├─ [Share] [View in Exports] [Done]
    └─ Preview thumbnail
    ↓
Free user: Show interstitial ad
    ↓
User taps [Done]
    ↓
Return to Home Screen
```

### 2A.2 Detailed Steps

| Step | Screen | User Action | System Response |
|------|--------|-------------|-----------------|
| 1 | Home | Taps "Audio Recorder" | Navigate to AudioRecorderScreen |
| 2 | Recorder | Views UI | Show record button, request mic permission if needed |
| 3 | Recorder | Taps [Record] | Start recording, show live waveform |
| 4 | Recorder | Speaks into mic | Waveform animates, timer increments |
| 5 | Recorder | Taps [Pause] | Pause recording, timer stops |
| 6 | Recorder | Taps [Resume] | Resume recording |
| 7 | Recorder | Taps [Stop] | Stop recording, save to temp |
| 8 | Fine-Tune | Views waveform | Show full recording with playback controls |
| 9 | Fine-Tune | Drags trim handles | Update selection |
| 10 | Fine-Tune | Adjusts speed to 1.5x | Update preview |
| 11 | Fine-Tune | Increases volume gain | Update preview |
| 12 | Fine-Tune | Enables fade in/out | Update preview |
| 13 | Fine-Tune | Taps [Export] | Show export options dialog |
| 14 | Export Dialog | Selects MP3, Voice note preset (Pro) | Confirm selection |
| 15 | Export Dialog | Taps [Export] | Start FFmpeg processing |
| 16 | Processing | Waits | Show progress (0% → 100%) |
| 17 | Success Dialog | Views result | Show file size, duration |
| 18 | Success Dialog | Taps [Share] | Open system share sheet |

### 2A.3 Fine-Tune Tools (Detailed) ⚠️ **UPDATED**

**Free Tier:**
- ✅ Trim (start/end)
- ✅ Tempo adjustment (0.5x - 2x, basic speed change)
- ✅ Pitch adjustment (+/- 6 semitones, basic)
- ✅ Volume gain (+/- 12dB)
- ✅ Fade in/out (1-3 seconds)
- ✅ Silence removal

**Pro Tier:**
- ✅ **Independent tempo/pitch** (change speed without affecting pitch, or vice versa)
- ✅ **Vocal Focus** (center-channel emphasis, best-effort isolation)
- ✅ **Noise reduction** (background noise removal)
- ✅ **Export presets** (Voice note, Podcast, Reels)

**Important Notes:**
- Vocal Focus uses center-channel emphasis (works best on stereo recordings)
- NOT full AI-based instrument separation
- Results vary based on source audio quality
- Clearly communicated as "best-effort" to users

### 2A.4 Export Presets (Pro Only)

| Preset | Format | Bitrate | Sample Rate | Use Case |
|--------|--------|---------|-------------|----------|
| Voice note | M4A | 64 kbps | 22.05 kHz | WhatsApp voice messages |
| Podcast | MP3 | 128 kbps | 44.1 kHz | Podcast episodes |
| Reels audio | MP3 | 192 kbps | 48 kHz | Instagram/YouTube Reels |

### 2A.5 FFmpeg Commands ⚠️ **UPDATED**

**Basic trim + tempo:**
```bash
ffmpeg -i input.m4a \
  -ss 10 -to 30 \
  -filter:a "atempo=1.5" \
  -c:a aac \
  output.m4a
```

**Basic pitch adjustment (Free):**
```bash
# Shift pitch by +2 semitones
ffmpeg -i input.m4a \
  -af "asetrate=44100*1.122,aresample=44100" \
  -c:a aac \
  output.m4a
```

**Independent tempo (Pro - change speed, preserve pitch):**
```bash
# Speed up 1.5x without changing pitch
ffmpeg -i input.m4a \
  -filter:a "atempo=1.5" \
  -c:a aac \
  output.m4a
```

**Independent pitch (Pro - change pitch, preserve tempo):**
```bash
# Shift pitch +2 semitones, maintain tempo
ffmpeg -i input.m4a \
  -af "rubberband=pitch=2" \
  -c:a aac \
  output.m4a
# Note: Requires rubberband filter (available in ffmpeg-kit)
```

**Vocal Focus (Pro - center-channel emphasis):**
```bash
# Emphasize center channel (where vocals typically are)
ffmpeg -i input.m4a \
  -af "pan=stereo|c0=c0+0.7*c1|c1=c1+0.7*c0,highpass=f=80,lowpass=f=12000" \
  -c:a aac \
  output.m4a
# Works best on stereo recordings
# NOT AI-based separation, best-effort only
```

**Reduce Background Music (Pro - alternative approach):**
```bash
# Reduce side channels (where music typically is)
ffmpeg -i input.m4a \
  -af "stereotools=mlev=0.5" \
  -c:a aac \
  output.m4a
# Limited effectiveness, clearly communicated to users
```

**Volume gain + fade:**
```bash
ffmpeg -i input.m4a \
  -filter:a "volume=6dB,afade=t=in:st=0:d=2,afade=t=out:st=28:d=2" \
  -c:a aac \
  output.m4a
```

**Noise reduction (Pro):**
```bash
ffmpeg -i input.m4a \
  -af "afftdn=nf=-25" \
  -c:a aac \
  output.m4a
```

**Silence removal:**
```bash
ffmpeg -i input.m4a \
  -af "silenceremove=stop_periods=-1:stop_duration=1:stop_threshold=-50dB" \
  -c:a aac \
  output.m4a
```

**Combined filters (Pro - Vocal Focus + Noise Reduction):**
```bash
ffmpeg -i input.m4a \
  -af "afftdn=nf=-25,pan=stereo|c0=c0+0.7*c1|c1=c1+0.7*c0,highpass=f=80,lowpass=f=12000" \
  -c:a aac \
  output.m4a
```

### 2A.6 Error Handling

**Scenario 1: Microphone permission denied**
```
User denies microphone permission
    ↓
Show error dialog:
    "Microphone access required to record audio."
    [Open Settings] [Cancel]
    ↓
User taps [Open Settings] → Open app settings
User taps [Cancel] → Return to Home Screen
```

**Scenario 2: Recording fails (low storage)**
```
Recording fails due to low storage
    ↓
Stop recording
    ↓
Show error dialog:
    "Not enough storage space. Please free up space."
    [Clear Cache] [OK]
    ↓
User taps [Clear Cache] → Navigate to Settings
```

**Scenario 3: User cancels during recording**
```
User taps [Cancel] during recording
    ↓
Show confirmation dialog:
    "Discard recording?"
    [Discard] [Keep Recording]
    ↓
User taps [Discard]
    ↓
Delete temp recording
    ↓
Return to Home Screen
```

**Scenario 4: User cancels during fine-tuning**
```
User taps [Back] on Fine-Tune screen
    ↓
Show confirmation dialog:
    "Discard changes?"
    [Discard] [Keep Editing]
    ↓
User taps [Discard]
    ↓
Delete temp recording
    ↓
Return to Home Screen
```

### 2A.7 Pro Feature Gating

**When user tries to use Pro feature (not subscribed):**
```
User enables "Noise Reduction" toggle
    ↓
Check Pro status
    ├─ Pro user → Enable feature
    └─ Free user → Show upgrade prompt
    ↓
Show upgrade dialog:
┌─────────────────────────────────────┐
│  👑 Pro Feature                     │
│                                     │
│  Noise reduction is available in   │
│  Pro version.                       │
│                                     │
│  [Upgrade to Pro]        (primary)  │
│  [Cancel]                (secondary)│
└─────────────────────────────────────┘
    ↓
User taps [Upgrade to Pro]
    ↓
Navigate to Upgrade Screen
```

### 2A.8 Code Implementation Notes

```kotlin
// AudioRecorderViewModel.kt

class AudioRecorderViewModel @Inject constructor(
    private val audioRecorder: AudioRecorder,
    private val proStatusRepository: ProStatusRepository
) : ViewModel() {
    
    private val _recordingState = MutableStateFlow<RecordingState>(RecordingState.Idle)
    val recordingState: StateFlow<RecordingState> = _recordingState
    
    fun startRecording() {
        viewModelScope.launch {
            audioRecorder.start()
            _recordingState.value = RecordingState.Recording
        }
    }
    
    fun pauseRecording() {
        audioRecorder.pause()
        _recordingState.value = RecordingState.Paused
    }
    
    fun stopRecording() {
        val filePath = audioRecorder.stop()
        _recordingState.value = RecordingState.Stopped(filePath)
    }
    
    fun applyNoiseReduction(): Boolean {
        return if (proStatusRepository.isPro()) {
            // Enable noise reduction
            true
        } else {
            // Show upgrade prompt
            _uiState.value = UiState.ShowProUpgrade("Noise Reduction")
            false
        }
    }
}

sealed class RecordingState {
    object Idle : RecordingState()
    object Recording : RecordingState()
    object Paused : RecordingState()
    data class Stopped(val filePath: String) : RecordingState()
}
```

```kotlin
// AudioRecorder.kt (using MediaRecorder)

class AudioRecorder(private val context: Context) {
    
    private var mediaRecorder: MediaRecorder? = null
    private var outputFile: File? = null
    
    fun start() {
        outputFile = File(context.cacheDir, "recording_${System.currentTimeMillis()}.m4a")
        
        mediaRecorder = MediaRecorder().apply {
            setAudioSource(MediaRecorder.AudioSource.MIC)
            setOutputFormat(MediaRecorder.OutputFormat.MPEG_4)
            setAudioEncoder(MediaRecorder.AudioEncoder.AAC)
            setAudioSamplingRate(44100)
            setAudioEncodingBitRate(128000)
            setOutputFile(outputFile!!.absolutePath)
            prepare()
            start()
        }
    }
    
    fun pause() {
        mediaRecorder?.pause()
    }
    
    fun resume() {
        mediaRecorder?.resume()
    }
    
    fun stop(): String {
        mediaRecorder?.apply {
            stop()
            release()
        }
        mediaRecorder = null
        return outputFile?.absolutePath ?: ""
    }
}
```

---
