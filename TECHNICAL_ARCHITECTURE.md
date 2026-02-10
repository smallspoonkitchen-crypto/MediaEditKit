# TECHNICAL ARCHITECTURE
## System Design & Implementation Details

---

## 1. MODULE STRUCTURE

### 1.1 Project Architecture (Clean Architecture + MVVM)

```
app/
├── data/                           # Data Layer
│   ├── local/
│   │   ├── database/
│   │   │   ├── ExportDatabase.kt
│   │   │   ├── ExportDao.kt
│   │   │   └── ExportEntity.kt
│   │   ├── preferences/
│   │   │   ├── UserPreferences.kt
│   │   │   └── EncryptedPrefs.kt
│   │   └── storage/
│   │       ├── MediaStoreManager.kt
│   │       └── CacheManager.kt
│   ├── repository/
│   │   ├── ExportRepository.kt
│   │   ├── UserRepository.kt
│   │   └── BillingRepository.kt
│   └── worker/
│       ├── ExportWorker.kt
│       ├── AudioProcessingWorker.kt
│       └── VideoProcessingWorker.kt
│
├── domain/                         # Domain Layer
│   ├── model/
│   │   ├── Export.kt
│   │   ├── User.kt
│   │   ├── ProcessingConfig.kt
│   │   └── ProStatus.kt
│   ├── usecase/
│   │   ├── audio/
│   │   │   ├── CutAudioUseCase.kt
│   │   │   ├── JoinAudioUseCase.kt
│   │   │   ├── NormalizeVolumeUseCase.kt
│   │   │   └── RemoveSilenceUseCase.kt
│   │   ├── video/
│   │   │   ├── CutVideoUseCase.kt
│   │   │   ├── CompressVideoUseCase.kt
│   │   │   ├── ExtractAudioUseCase.kt
│   │   │   ├── MuteVideoUseCase.kt
│   │   │   └── ChangeSpeedUseCase.kt
│   │   ├── create/
│   │   │   └── CreateVideoFromImagesUseCase.kt
│   │   ├── export/
│   │   │   ├── GetExportsUseCase.kt
│   │   │   ├── DeleteExportUseCase.kt
│   │   │   └── ShareExportUseCase.kt
│   │   └── billing/
│   │       ├── PurchaseProUseCase.kt
│   │       └── RestorePurchaseUseCase.kt
│   └── repository/                 # Repository interfaces
│       ├── IExportRepository.kt
│       └── IBillingRepository.kt
│
├── presentation/                   # Presentation Layer
│   ├── ui/
│   │   ├── auth/
│   │   │   ├── WelcomeScreen.kt
│   │   │   └── WelcomeViewModel.kt
│   │   ├── home/
│   │   │   ├── HomeScreen.kt
│   │   │   ├── HomeViewModel.kt
│   │   │   └── components/
│   │   │       ├── ToolCard.kt
│   │   │       └── UpgradeCTA.kt
│   │   ├── audio/
│   │   │   ├── AudioCutterScreen.kt
│   │   │   ├── AudioCutterViewModel.kt
│   │   │   ├── AudioJoinerScreen.kt
│   │   │   └── components/
│   │   │       ├── WaveformView.kt
│   │   │       └── TrimHandles.kt
│   │   ├── video/
│   │   │   ├── VideoCutterScreen.kt
│   │   │   ├── VideoCompressorScreen.kt
│   │   │   └── components/
│   │   │       ├── VideoPreview.kt
│   │   │       └── TimelineView.kt
│   │   ├── create/
│   │   │   ├── ImagesToVideoScreen.kt
│   │   │   ├── ImagesToVideoViewModel.kt
│   │   │   └── components/
│   │   │       ├── ImageGrid.kt
│   │   │       └── AspectRatioSelector.kt
│   │   ├── exports/
│   │   │   ├── ExportsScreen.kt
│   │   │   ├── ExportDetailScreen.kt
│   │   │   └── ExportsViewModel.kt
│   │   ├── settings/
│   │   │   ├── SettingsScreen.kt
│   │   │   └── SettingsViewModel.kt
│   │   └── upgrade/
│   │       ├── UpgradeScreen.kt
│   │       └── UpgradeViewModel.kt
│   ├── navigation/
│   │   ├── NavGraph.kt
│   │   └── Screen.kt
│   └── theme/
│       ├── Color.kt
│       ├── Theme.kt
│       └── Type.kt
│
├── core/                           # Core utilities
│   ├── ffmpeg/
│   │   ├── FFmpegExecutor.kt
│   │   ├── FFmpegCommandBuilder.kt
│   │   └── FFmpegProgressParser.kt
│   ├── util/
│   │   ├── FileUtils.kt
│   │   ├── TimeUtils.kt
│   │   └── FormatUtils.kt
│   ├── analytics/
│   │   └── AnalyticsManager.kt
│   └── ads/
│       ├── AdManager.kt
│       └── InterstitialAdHelper.kt
│
└── di/                             # Dependency Injection
    ├── AppModule.kt
    ├── DatabaseModule.kt
    ├── RepositoryModule.kt
    └── UseCaseModule.kt
```

### 1.2 Gradle Module Structure

```
MediaKit/
├── app/                            # Main app module
├── buildSrc/                       # Build configuration
│   └── Dependencies.kt
└── gradle/
    └── libs.versions.toml          # Version catalog
```

**Rationale:** Single module for MVP. Multi-module can be added later if needed.

### 1.3 UI Layer Architecture (Jetpack Compose)
1.  **State Management:**
    - Each Screen has one `ViewModel`.
    - `ViewModel` exposes a single `UiState` StateFlow (sealed class).
    - `UiState` encapsulates all data (loading, success, error, empty).
    - User Actions (Events) are passed via callbacks or sealed Event classes to VM.

2.  **Navigation:**
    - **Single Activity:** `MainActivity` hosts `NavHost`.
    - **Type-Safe Arg Passing:** Using Jetpack Navigation Compose with Serializable arguments or Route strings.
    - **Deep Linking:** Supported for opening specific tools from intents (e.g., "Open With MediaKit").

3.  **Dependency Injection (Hilt):**
    - `ViewModel` injected with Hilt (`@HiltViewModel`).
    - UseCases injected into ViewModels.
    - Repositories injected into UseCases.

4.  **Components:**
    - `BaseScreen`: Common scaffold (top bar, loader handling).
    - `MediaPreview`: Composable for ExoPlayer / Audio playback.
    - `FilePicker`: Composable wrapper for `ActivityResultContracts`.

---

## 2. DATA FLOW

### 2.1 Audio Cutter Data Flow

```
User selects audio file
    ↓
AudioCutterScreen
    ↓
AudioCutterViewModel
    ├─ Validate file (format, size)
    ├─ Generate waveform (using Amplituda library)
    └─ Store trim positions (StateFlow)
    ↓
User adjusts trim handles
    ↓
ViewModel updates UI state
    ↓
User taps Export
    ↓
ViewModel calls CutAudioUseCase
    ↓
CutAudioUseCase
    ├─ Build FFmpeg command
    ├─ Create WorkRequest
    └─ Enqueue in WorkManager
    ↓
AudioProcessingWorker
    ├─ Execute FFmpeg command
    ├─ Monitor progress
    └─ Update notification
    ↓
FFmpegExecutor
    ├─ Run FFmpegKit.execute()
    ├─ Parse progress logs
    └─ Return result
    ↓
Worker completes
    ↓
Save to MediaStore
    ↓
Save metadata to Room database
    ↓
Update UI (success dialog)
    ↓
Show interstitial ad (free users)
```

### 2.2 Video Compression Data Flow

```
User selects video file
    ↓
VideoCompressorScreen
    ↓
VideoCompressorViewModel
    ├─ Extract metadata (MediaMetadataRetriever)
    ├─ Calculate estimated output size
    └─ Store preset selection (StateFlow)
    ↓
User selects preset (WhatsApp)
    ↓
ViewModel calculates compression params
    ├─ Target bitrate: 500 kbps
    ├─ Resolution: 720p
    └─ Estimated size: 12 MB
    ↓
User taps Export
    ↓
ViewModel calls CompressVideoUseCase
    ↓
CompressVideoUseCase
    ├─ Check Pro status
    ├─ Build FFmpeg command
    └─ Enqueue WorkRequest
    ↓
VideoProcessingWorker
    ├─ Execute FFmpeg with progress callback
    ├─ Update notification (0% → 100%)
    └─ Handle errors
    ↓
Save to MediaStore
    ↓
Save to database
    ↓
Show success dialog
```

### 2.3 Images to Video Data Flow

```
User selects images
    ↓
ImagesToVideoScreen
    ↓
ImagesToVideoViewModel
    ├─ Load images (Coil)
    ├─ Store order (MutableStateList)
    └─ Validate count (3-30)
    ↓
User reorders images (drag & drop)
    ↓
ViewModel updates image list
    ↓
User adds audio (optional)
    ↓
ViewModel stores audio path
    ↓
User selects aspect ratio (9:16)
    ↓
ViewModel updates preview
    ↓
User taps Export
    ↓
ViewModel calls CreateVideoFromImagesUseCase
    ↓
CreateVideoFromImagesUseCase
    ├─ Copy images to temp directory
    ├─ Build complex FFmpeg filter
    │   ├─ Scale images to aspect ratio
    │   ├─ Add transitions (fade/slide)
    │   └─ Concat images
    ├─ Add audio (if selected)
    └─ Enqueue WorkRequest
    ↓
VideoProcessingWorker
    ├─ Execute FFmpeg
    ├─ Monitor progress (per image)
    └─ Clean up temp files
    ↓
Save to MediaStore
    ↓
Show success dialog
```

---

## 3. FFMPEG INTEGRATION

### 3.1 FFmpeg Library

**Library:** `ffmpeg-kit-min` (mobile build)

```gradle
// app/build.gradle.kts
dependencies {
    implementation("com.arthenica:ffmpeg-kit-min:6.0-2")
}
```

**Why `min` variant?**
- Smaller APK size (~15 MB vs ~50 MB for full build)
- Includes essential codecs: H.264, AAC, MP3, PNG, JPEG
- No GPL codecs (Play Store safe)

### 3.2 FFmpeg Command Builder

```kotlin
// core/ffmpeg/FFmpegCommandBuilder.kt

object FFmpegCommandBuilder {
    
    fun buildAudioCutCommand(
        inputPath: String,
        outputPath: String,
        startTime: Float,  // seconds
        endTime: Float
    ): String {
        return "-i \"$inputPath\" " +
               "-ss $startTime " +
               "-to $endTime " +
               "-c copy " +  // Copy codec (fast, no re-encoding)
               "-y " +       // Overwrite output
               "\"$outputPath\""
    }
    
    fun buildVideoCompressCommand(
        inputPath: String,
        outputPath: String,
        preset: CompressionPreset
    ): String {
        return "-i \"$inputPath\" " +
               "-vf \"scale=-2:${preset.resolution}\" " +
               "-c:v libx264 " +
               "-preset ${preset.speed} " +  // ultrafast, fast, medium
               "-b:v ${preset.videoBitrate}k " +
               "-c:a aac " +
               "-b:a ${preset.audioBitrate}k " +
               "-movflags +faststart " +  // Enable streaming
               "-y " +
               "\"$outputPath\""
    }
    
    fun buildImagesToVideoCommand(
        images: List<String>,
        audioPath: String?,
        outputPath: String,
        aspectRatio: AspectRatio,
        transition: Transition,
        imageDuration: Int  // seconds
    ): String {
        val resolution = when (aspectRatio) {
            AspectRatio.PORTRAIT_9_16 -> "1080:1920"
            AspectRatio.SQUARE_1_1 -> "1080:1080"
            AspectRatio.LANDSCAPE_16_9 -> "1920:1080"
        }
        
        // Build input files
        val inputs = images.joinToString(" ") { "-loop 1 -t $imageDuration -i \"$it\"" }
        
        // Build filter complex for transitions
        val filters = buildTransitionFilters(images.size, resolution, transition)
        
        // Add audio if provided
        val audioInput = audioPath?.let { "-i \"$it\"" } ?: ""
        val audioMap = audioPath?.let { "-map ${images.size}:a" } ?: ""
        
        return "$inputs $audioInput " +
               "-filter_complex \"$filters\" " +
               "-map \"[outv]\" $audioMap " +
               "-c:v libx264 " +
               "-c:a aac " +
               "-shortest " +  // Match shortest stream (audio or video)
               "-y " +
               "\"$outputPath\""
    }
    
    private fun buildTransitionFilters(
        imageCount: Int,
        resolution: String,
        transition: Transition
    ): String {
        val fadeDuration = 1.0  // 1 second fade
        
        return (0 until imageCount).joinToString("; ") { i ->
            val fadeOut = if (i < imageCount - 1) {
                "fade=t=out:st=${imageDuration - fadeDuration}:d=$fadeDuration"
            } else ""
            
            val fadeIn = if (i > 0) {
                "fade=t=in:st=0:d=$fadeDuration"
            } else ""
            
            val filters = listOfNotNull(
                "scale=$resolution",
                fadeIn.takeIf { it.isNotEmpty() },
                fadeOut.takeIf { it.isNotEmpty() }
            ).joinToString(",")
            
            "[$i:v]$filters[v$i]"
        } + "; " + (0 until imageCount).joinToString("") { "[v$it]" } +
        "concat=n=$imageCount:v=1:a=0[outv]"
    }
}
```

### 3.3 FFmpeg Executor

```kotlin
// core/ffmpeg/FFmpegExecutor.kt

class FFmpegExecutor {
    
    suspend fun execute(
        command: String,
        onProgress: (Float) -> Unit = {}
    ): FFmpegResult = withContext(Dispatchers.IO) {
        
        val session = FFmpegKit.executeAsync(command) { session ->
            val returnCode = session.returnCode
            
            if (ReturnCode.isSuccess(returnCode)) {
                Log.d("FFmpeg", "Success")
            } else {
                Log.e("FFmpeg", "Failed: ${session.failStackTrace}")
            }
        }
        
        // Monitor progress
        session.addLogCallback { log ->
            val progress = parseProgress(log.message)
            if (progress > 0) {
                onProgress(progress)
            }
        }
        
        // Wait for completion
        session.waitForCompletion()
        
        FFmpegResult(
            success = ReturnCode.isSuccess(session.returnCode),
            outputPath = extractOutputPath(command),
            error = session.failStackTrace
        )
    }
    
    private fun parseProgress(logMessage: String): Float {
        // Parse FFmpeg progress from logs
        // Example: "frame= 120 fps=30 time=00:00:04.00 ..."
        val timeRegex = "time=(\\d{2}):(\\d{2}):(\\d{2})\\.(\\d{2})".toRegex()
        val match = timeRegex.find(logMessage) ?: return -1f
        
        val (hours, minutes, seconds, _) = match.destructured
        val totalSeconds = hours.toInt() * 3600 + minutes.toInt() * 60 + seconds.toInt()
        
        // Calculate percentage (requires knowing total duration)
        // This is simplified; real implementation needs duration from metadata
        return totalSeconds.toFloat()
    }
}

data class FFmpegResult(
    val success: Boolean,
    val outputPath: String,
    val error: String?
)
```

### 3.4 Where FFmpeg is Used

| Feature | FFmpeg Command | Complexity |
|---------|----------------|------------|
| Audio Cutter | `-ss -to -c copy` | Low |
| Audio Joiner | `concat demuxer` | Low |
| Volume Normalizer | `loudnorm filter` | Medium |
| Silence Remover | `silencedetect + silenceremove` | High |
| Video Cutter | `-ss -to -c copy` | Low |
| Video Compressor | `scale + libx264` | Medium |
| Video to Audio | `-vn -c:a copy` | Low |
| Mute Video | `-an` | Low |
| Speed Changer | `setpts filter` | Medium |
| Images to Video | `concat + fade filters` | High |

---

## 4. BACKGROUND PROCESSING (WORKMANAGER)

### 4.1 Why WorkManager?

✅ **Survives app kill** - Processing continues even if user closes app  
✅ **Battery-aware** - Respects Doze mode, battery saver  
✅ **Constraint-based** - Can require Wi-Fi, charging, storage  
✅ **Guaranteed execution** - Retries on failure  
✅ **Foreground service** - Shows persistent notification  

### 4.2 Worker Implementation

```kotlin
// data/worker/AudioProcessingWorker.kt

class AudioProcessingWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {
    
    private val notificationManager = context.getSystemService<NotificationManager>()!!
    private val ffmpegExecutor = FFmpegExecutor()
    
    override suspend fun doWork(): Result {
        val inputPath = inputData.getString(KEY_INPUT_PATH) ?: return Result.failure()
        val outputPath = inputData.getString(KEY_OUTPUT_PATH) ?: return Result.failure()
        val command = inputData.getString(KEY_COMMAND) ?: return Result.failure()
        
        // Show foreground notification
        setForeground(createForegroundInfo(0f))
        
        return try {
            val result = ffmpegExecutor.execute(command) { progress ->
                // Update notification progress
                setForegroundAsync(createForegroundInfo(progress))
            }
            
            if (result.success) {
                // Save to MediaStore
                val uri = saveToMediaStore(outputPath)
                
                // Save to database
                saveToDatabase(uri, outputPath)
                
                // Show completion notification
                showCompletionNotification(outputPath)
                
                Result.success(workDataOf(KEY_OUTPUT_URI to uri.toString()))
            } else {
                Result.failure(workDataOf(KEY_ERROR to result.error))
            }
        } catch (e: Exception) {
            Log.e("Worker", "Processing failed", e)
            Result.failure(workDataOf(KEY_ERROR to e.message))
        }
    }
    
    private fun createForegroundInfo(progress: Float): ForegroundInfo {
        val notification = NotificationCompat.Builder(applicationContext, CHANNEL_ID)
            .setContentTitle("Processing audio")
            .setContentText("${(progress * 100).toInt()}% complete")
            .setProgress(100, (progress * 100).toInt(), false)
            .setSmallIcon(R.drawable.ic_notification)
            .setOngoing(true)
            .addAction(
                R.drawable.ic_cancel,
                "Cancel",
                WorkManager.getInstance(applicationContext)
                    .createCancelPendingIntent(id)
            )
            .build()
        
        return ForegroundInfo(NOTIFICATION_ID, notification)
    }
    
    private fun showCompletionNotification(outputPath: String) {
        val intent = Intent(applicationContext, MainActivity::class.java).apply {
            putExtra("open_export", outputPath)
        }
        
        val pendingIntent = PendingIntent.getActivity(
            applicationContext,
            0,
            intent,
            PendingIntent.FLAG_IMMUTABLE
        )
        
        val notification = NotificationCompat.Builder(applicationContext, CHANNEL_ID)
            .setContentTitle("Export complete!")
            .setContentText("Tap to view")
            .setSmallIcon(R.drawable.ic_notification)
            .setContentIntent(pendingIntent)
            .setAutoCancel(true)
            .addAction(R.drawable.ic_share, "Share", createShareIntent(outputPath))
            .build()
        
        notificationManager.notify(COMPLETION_NOTIFICATION_ID, notification)
    }
    
    companion object {
        const val KEY_INPUT_PATH = "input_path"
        const val KEY_OUTPUT_PATH = "output_path"
        const val KEY_COMMAND = "command"
        const val KEY_OUTPUT_URI = "output_uri"
        const val KEY_ERROR = "error"
        const val CHANNEL_ID = "export_channel"
        const val NOTIFICATION_ID = 1001
        const val COMPLETION_NOTIFICATION_ID = 1002
    }
}
```

### 4.3 Enqueuing Work

```kotlin
// domain/usecase/audio/CutAudioUseCase.kt

class CutAudioUseCase(
    private val workManager: WorkManager,
    private val commandBuilder: FFmpegCommandBuilder
) {
    operator fun invoke(
        inputPath: String,
        startTime: Float,
        endTime: Float
    ): UUID {
        val outputPath = generateOutputPath("cut_audio")
        
        val command = commandBuilder.buildAudioCutCommand(
            inputPath, outputPath, startTime, endTime
        )
        
        val workRequest = OneTimeWorkRequestBuilder<AudioProcessingWorker>()
            .setInputData(workDataOf(
                AudioProcessingWorker.KEY_INPUT_PATH to inputPath,
                AudioProcessingWorker.KEY_OUTPUT_PATH to outputPath,
                AudioProcessingWorker.KEY_COMMAND to command
            ))
            .setConstraints(Constraints.Builder()
                .setRequiredNetworkType(NetworkType.NOT_REQUIRED)
                .setRequiresBatteryNotLow(true)
                .setRequiresStorageNotLow(true)
                .build()
            )
            .build()
        
        workManager.enqueue(workRequest)
        
        return workRequest.id
    }
}
```

### 4.4 Observing Work Progress

```kotlin
// presentation/ui/audio/AudioCutterViewModel.kt

class AudioCutterViewModel(
    private val cutAudioUseCase: CutAudioUseCase,
    private val workManager: WorkManager
) : ViewModel() {
    
    private val _exportState = MutableStateFlow<ExportState>(ExportState.Idle)
    val exportState: StateFlow<ExportState> = _exportState
    
    fun exportAudio(inputPath: String, startTime: Float, endTime: Float) {
        val workId = cutAudioUseCase(inputPath, startTime, endTime)
        
        // Observe work progress
        workManager.getWorkInfoByIdLiveData(workId).observeForever { workInfo ->
            when (workInfo.state) {
                WorkInfo.State.RUNNING -> {
                    _exportState.value = ExportState.Processing(workInfo.progress)
                }
                WorkInfo.State.SUCCEEDED -> {
                    val outputUri = workInfo.outputData.getString(KEY_OUTPUT_URI)
                    _exportState.value = ExportState.Success(outputUri)
                }
                WorkInfo.State.FAILED -> {
                    val error = workInfo.outputData.getString(KEY_ERROR)
                    _exportState.value = ExportState.Error(error)
                }
                else -> {}
            }
        }
    }
}

sealed class ExportState {
    object Idle : ExportState()
    data class Processing(val progress: Float) : ExportState()
    data class Success(val outputUri: String?) : ExportState()
    data class Error(val message: String?) : ExportState()
}
```

---

## 5. STORAGE STRATEGY

### 5.1 Scoped Storage (Android 10+)

**Principle:** Apps can only access their own files + user-selected files via SAF (Storage Access Framework).

```kotlin
// data/local/storage/MediaStoreManager.kt

class MediaStoreManager(private val context: Context) {
    
    fun saveAudioToMediaStore(
        filePath: String,
        displayName: String
    ): Uri? {
        val contentValues = ContentValues().apply {
            put(MediaStore.Audio.Media.DISPLAY_NAME, displayName)
            put(MediaStore.Audio.Media.MIME_TYPE, "audio/mpeg")
            put(MediaStore.Audio.Media.RELATIVE_PATH, Environment.DIRECTORY_MUSIC + "/MediaKit")
        }
        
        val resolver = context.contentResolver
        val uri = resolver.insert(MediaStore.Audio.Media.EXTERNAL_CONTENT_URI, contentValues)
        
        uri?.let {
            resolver.openOutputStream(it)?.use { outputStream ->
                File(filePath).inputStream().use { inputStream ->
                    inputStream.copyTo(outputStream)
                }
            }
        }
        
        return uri
    }
    
    fun saveVideoToMediaStore(
        filePath: String,
        displayName: String
    ): Uri? {
        val contentValues = ContentValues().apply {
            put(MediaStore.Video.Media.DISPLAY_NAME, displayName)
            put(MediaStore.Video.Media.MIME_TYPE, "video/mp4")
            put(MediaStore.Video.Media.RELATIVE_PATH, Environment.DIRECTORY_MOVIES + "/MediaKit")
        }
        
        val resolver = context.contentResolver
        val uri = resolver.insert(MediaStore.Video.Media.EXTERNAL_CONTENT_URI, contentValues)
        
        uri?.let {
            resolver.openOutputStream(it)?.use { outputStream ->
                File(filePath).inputStream().use { inputStream ->
                    inputStream.copyTo(outputStream)
                }
            }
        }
        
        return uri
    }
    
    fun deleteFromMediaStore(uri: Uri): Boolean {
        return try {
            context.contentResolver.delete(uri, null, null) > 0
        } catch (e: Exception) {
            false
        }
    }
}
```

### 5.2 File Paths

| Type | Location | Example |
|------|----------|---------|
| **Input Files** | User-selected via SAF | `content://media/external/audio/media/123` |
| **Temp Processing** | App cache directory | `/data/data/com.app/cache/ffmpeg_temp/` |
| **Output Files** | MediaStore (Music/Movies) | `/storage/emulated/0/Music/MediaKit/` |
| **Thumbnails** | App cache | `/data/data/com.app/cache/thumbnails/` |
| **Database** | App internal storage | `/data/data/com.app/databases/exports.db` |

### 5.3 Cache Management

```kotlin
// data/local/storage/CacheManager.kt

class CacheManager(private val context: Context) {
    
    fun getCacheSize(): Long {
        val cacheDir = context.cacheDir
        return cacheDir.walkTopDown().filter { it.isFile }.map { it.length() }.sum()
    }
    
    fun clearCache() {
        context.cacheDir.deleteRecursively()
        context.cacheDir.mkdir()
    }
    
    fun clearTempFiles() {
        File(context.cacheDir, "ffmpeg_temp").deleteRecursively()
    }
    
    fun clearThumbnails() {
        File(context.cacheDir, "thumbnails").deleteRecursively()
    }
}
```

---

## 6. DATABASE SCHEMA

### 6.1 Room Database

```kotlin
// data/local/database/ExportEntity.kt

@Entity(tableName = "exports")
data class ExportEntity(
    @PrimaryKey(autoGenerate = true)
    val id: Long = 0,
    
    val uri: String,                    // MediaStore URI
    val displayName: String,            // Filename
    val mimeType: String,               // audio/mpeg, video/mp4
    val fileSize: Long,                 // Bytes
    val duration: Long,                 // Milliseconds
    val resolution: String?,            // "1920x1080" (video only)
    val toolUsed: String,               // "audio_cutter", "video_compressor"
    val createdAt: Long,                // Timestamp
    val thumbnailPath: String?          // Local thumbnail path
)

// data/local/database/ExportDao.kt

@Dao
interface ExportDao {
    
    @Query("SELECT * FROM exports ORDER BY createdAt DESC")
    fun getAllExports(): Flow<List<ExportEntity>>
    
    @Query("SELECT * FROM exports WHERE id = :id")
    suspend fun getExportById(id: Long): ExportEntity?
    
    @Insert
    suspend fun insertExport(export: ExportEntity): Long
    
    @Update
    suspend fun updateExport(export: ExportEntity)
    
    @Delete
    suspend fun deleteExport(export: ExportEntity)
    
    @Query("DELETE FROM exports WHERE uri = :uri")
    suspend fun deleteByUri(uri: String)
    
    @Query("SELECT COUNT(*) FROM exports")
    suspend fun getExportCount(): Int
}

// data/local/database/ExportDatabase.kt

@Database(
    entities = [ExportEntity::class],
    version = 1,
    exportSchema = false
)
abstract class ExportDatabase : RoomDatabase() {
    abstract fun exportDao(): ExportDao
}
```

---

## 7. DEPENDENCY INJECTION (HILT)

### 7.1 App Module

```kotlin
// di/AppModule.kt

@Module
@InstallIn(SingletonComponent::class)
object AppModule {
    
    @Provides
    @Singleton
    fun provideContext(@ApplicationContext context: Context): Context = context
    
    @Provides
    @Singleton
    fun provideWorkManager(context: Context): WorkManager {
        return WorkManager.getInstance(context)
    }
    
    @Provides
    @Singleton
    fun provideFFmpegExecutor(): FFmpegExecutor = FFmpegExecutor()
    
    @Provides
    @Singleton
    fun provideMediaStoreManager(context: Context): MediaStoreManager {
        return MediaStoreManager(context)
    }
    
    @Provides
    @Singleton
    fun provideCacheManager(context: Context): CacheManager {
        return CacheManager(context)
    }
}
```

### 7.2 Database Module

```kotlin
// di/DatabaseModule.kt

@Module
@InstallIn(SingletonComponent::class)
object DatabaseModule {
    
    @Provides
    @Singleton
    fun provideExportDatabase(context: Context): ExportDatabase {
        return Room.databaseBuilder(
            context,
            ExportDatabase::class.java,
            "exports.db"
        ).build()
    }
    
    @Provides
    fun provideExportDao(database: ExportDatabase): ExportDao {
        return database.exportDao()
    }
}
```

---

## 8. GOOGLE SIGN-IN IMPLEMENTATION ⚠️ **UPDATED**

### 8.1 Setup

```kotlin
// data/repository/UserRepository.kt

class UserRepository(
    private val context: Context,
    private val preferences: UserPreferences
) {
    private val oneTapClient = Identity.getSignInClient(context)
    
    /**
     * Check if user is currently logged in
     */
    fun isLoggedIn(): Boolean {
        return preferences.isLoggedIn()
    }
    
    /**
     * Get current user ID (hashed)
     */
    fun getUserId(): String? {
        return preferences.getUserId()
    }
    
    /**
     * Initiate Google Sign-In (optional at first launch, mandatory before purchase)
     */
    suspend fun signIn(activityResultLauncher: ActivityResultLauncher<IntentSenderRequest>) {
        val signInRequest = BeginSignInRequest.builder()
            .setGoogleIdTokenRequestOptions(
                BeginSignInRequest.GoogleIdTokenRequestOptions.builder()
                    .setSupported(true)
                    .setServerClientId(BuildConfig.WEB_CLIENT_ID)
                    .setFilterByAuthorizedAccounts(false)
                    .build()
            )
            .build()
        
        try {
            val result = oneTapClient.beginSignIn(signInRequest).await()
            val intentSenderRequest = IntentSenderRequest.Builder(result.pendingIntent).build()
            activityResultLauncher.launch(intentSenderRequest)
        } catch (e: Exception) {
            Log.e("SignIn", "Failed", e)
        }
    }
    
    /**
     * Handle sign-in result and store user ID (hashed)
     */
    fun handleSignInResult(data: Intent?): User? {
        return try {
            val credential = oneTapClient.getSignInCredentialFromIntent(data)
            val idToken = credential.googleIdToken
            
            if (idToken != null) {
                // Hash the user ID for privacy
                val hashedUserId = hashUserId(credential.id)
                
                val user = User(
                    id = hashedUserId,
                    // Do NOT store email or display name
                )
                preferences.saveUser(user)
                user
            } else {
                null
            }
        } catch (e: Exception) {
            Log.e("SignIn", "Failed to handle result", e)
            null
        }
    }
    
    /**
     * Sign out user
     */
    suspend fun signOut() {
        try {
            oneTapClient.signOut().await()
            preferences.clearUser()
        } catch (e: Exception) {
            Log.e("SignOut", "Failed", e)
        }
    }
    
    /**
     * Hash user ID for privacy (SHA-256)
     */
    private fun hashUserId(userId: String): String {
        val bytes = MessageDigest.getInstance("SHA-256").digest(userId.toByteArray())
        return bytes.joinToString("") { "%02x".format(it) }
    }
}

data class User(
    val id: String  // Hashed user ID only
)
```

### 8.2 Encrypted Preferences ⚠️ **UPDATED**

```kotlin
// data/local/preferences/EncryptedPrefs.kt

class UserPreferences(context: Context) {
    
    private val sharedPreferences = EncryptedSharedPreferences.create(
        context,
        "user_prefs",
        MasterKey.Builder(context)
            .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
            .build(),
        EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
        EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
    )
    
    fun saveUser(user: User) {
        sharedPreferences.edit {
            putString("user_id", user.id)  // Hashed ID
            putBoolean("is_logged_in", true)
        }
    }
    
    fun getUserId(): String? {
        return sharedPreferences.getString("user_id", null)
    }
    
    fun isLoggedIn(): Boolean {
        return sharedPreferences.getBoolean("is_logged_in", false)
    }
    
    fun clearUser() {
        sharedPreferences.edit { 
            remove("user_id")
            putBoolean("is_logged_in", false)
        }
    }
    
    fun hasSeenWelcome(): Boolean {
        return sharedPreferences.getBoolean("has_seen_welcome", false)
    }
    
    fun markWelcomeSeen() {
        sharedPreferences.edit {
            putBoolean("has_seen_welcome", true)
        }
    }
}
```

### 8.3 Welcome Screen with Skip Option ⚠️ **NEW**

```kotlin
// presentation/ui/auth/WelcomeScreen.kt

@Composable
fun WelcomeScreen(
    navController: NavController,
    viewModel: WelcomeViewModel = hiltViewModel()
) {
    val context = LocalContext.current
    val uiState by viewModel.uiState.collectAsState()
    
    val launcher = rememberLauncherForActivityResult(
        contract = ActivityResultContracts.StartIntentSenderForResult()
    ) { result ->
        if (result.resultCode == Activity.RESULT_OK) {
            viewModel.handleSignInResult(result.data)
        }
    }
    
    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        // App logo
        Icon(
            painter = painterResource(R.drawable.ic_app_logo),
            contentDescription = null,
            modifier = Modifier.size(120.dp),
            tint = MaterialTheme.colorScheme.primary
        )
        
        Spacer(modifier = Modifier.height(24.dp))
        
        // Tagline
        Text(
            text = "Edit Audio & Video Offline",
            style = MaterialTheme.typography.headlineSmall,
            textAlign = TextAlign.Center
        )
        
        Spacer(modifier = Modifier.height(48.dp))
        
        // Feature highlights
        FeatureItem(icon = Icons.Default.ContentCut, text = "Cut & trim audio/video")
        FeatureItem(icon = Icons.Default.Compress, text = "Compress videos for WhatsApp")
        FeatureItem(icon = Icons.Default.VideoLibrary, text = "Create videos from images")
        
        Spacer(modifier = Modifier.height(48.dp))
        
        // Continue with Google button
        Button(
            onClick = { viewModel.signIn(launcher) },
            modifier = Modifier.fillMaxWidth()
        ) {
            Icon(
                painter = painterResource(R.drawable.ic_google),
                contentDescription = null,
                modifier = Modifier.size(20.dp)
            )
            Spacer(modifier = Modifier.width(8.dp))
            Text("Continue with Google")
        }
        
        Spacer(modifier = Modifier.height(16.dp))
        
        // Skip button (text-only)
        TextButton(
            onClick = { viewModel.skipLogin(navController) },
            modifier = Modifier.fillMaxWidth()
        ) {
            Text("Skip for now")
        }
        
        Spacer(modifier = Modifier.height(24.dp))
        
        // Explanation text
        Text(
            text = "Login helps restore purchases across devices",
            style = MaterialTheme.typography.bodySmall,
            color = MaterialTheme.colorScheme.onSurfaceVariant,
            textAlign = TextAlign.Center
        )
        
        Spacer(modifier = Modifier.height(8.dp))
        
        // Privacy policy link
        TextButton(onClick = { /* Open privacy policy */ }) {
            Text("Privacy Policy", style = MaterialTheme.typography.bodySmall)
        }
    }
    
    // Handle UI state
    when (uiState) {
        is WelcomeUiState.SignInSuccess -> {
            LaunchedEffect(Unit) {
                navController.navigate("home") {
                    popUpTo("welcome") { inclusive = true }
                }
            }
        }
        is WelcomeUiState.Error -> {
            // Show error snackbar
        }
        else -> {}
    }
}

@Composable
fun FeatureItem(icon: ImageVector, text: String) {
    Row(
        modifier = Modifier
            .fillMaxWidth()
            .padding(vertical = 8.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Icon(
            imageVector = icon,
            contentDescription = null,
            tint = MaterialTheme.colorScheme.primary
        )
        Spacer(modifier = Modifier.width(16.dp))
        Text(text = text, style = MaterialTheme.typography.bodyLarge)
    }
}
```

### 8.4 Welcome ViewModel ⚠️ **NEW**

```kotlin
// presentation/ui/auth/WelcomeViewModel.kt

@HiltViewModel
class WelcomeViewModel @Inject constructor(
    private val userRepository: UserRepository,
    private val preferences: UserPreferences
) : ViewModel() {
    
    private val _uiState = MutableStateFlow<WelcomeUiState>(WelcomeUiState.Idle)
    val uiState: StateFlow<WelcomeUiState> = _uiState
    
    fun signIn(launcher: ActivityResultLauncher<IntentSenderRequest>) {
        viewModelScope.launch {
            _uiState.value = WelcomeUiState.Loading
            userRepository.signIn(launcher)
        }
    }
    
    fun handleSignInResult(data: Intent?) {
        viewModelScope.launch {
            val user = userRepository.handleSignInResult(data)
            if (user != null) {
                preferences.markWelcomeSeen()
                _uiState.value = WelcomeUiState.SignInSuccess
            } else {
                _uiState.value = WelcomeUiState.Error("Sign-in failed")
            }
        }
    }
    
    fun skipLogin(navController: NavController) {
        // Mark welcome as seen, navigate to home without login
        preferences.markWelcomeSeen()
        navController.navigate("home") {
            popUpTo("welcome") { inclusive = true }
        }
    }
}

sealed class WelcomeUiState {
    object Idle : WelcomeUiState()
    object Loading : WelcomeUiState()
    object SignInSuccess : WelcomeUiState()
    data class Error(val message: String) : WelcomeUiState()
}
```

---

## 9. BILLING INTEGRATION

### 9.1 Billing Repository

```kotlin
// data/repository/BillingRepository.kt

class BillingRepository(private val context: Context) {
    
    private val billingClient = BillingClient.newBuilder(context)
        .setListener { billingResult, purchases ->
            if (billingResult.responseCode == BillingClient.BillingResponseCode.OK && purchases != null) {
                for (purchase in purchases) {
                    handlePurchase(purchase)
                }
            }
        }
        .enablePendingPurchases()
        .build()
    
    init {
        billingClient.startConnection(object : BillingClientStateListener {
            override fun onBillingSetupFinished(billingResult: BillingResult) {
                if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
                    Log.d("Billing", "Setup complete")
                }
            }
            
            override fun onBillingServiceDisconnected() {
                Log.d("Billing", "Disconnected")
            }
        })
    }
    
    suspend fun queryProducts(): List<ProductDetails> {
        val productList = listOf(
            QueryProductDetailsParams.Product.newBuilder()
                .setProductId("pro_lifetime")
                .setProductType(BillingClient.ProductType.INAPP)
                .build(),
            QueryProductDetailsParams.Product.newBuilder()
                .setProductId("pro_monthly")
                .setProductType(BillingClient.ProductType.SUBS)
                .build(),
            QueryProductDetailsParams.Product.newBuilder()
                .setProductId("pro_yearly")
                .setProductType(BillingClient.ProductType.SUBS)
                .build()
        )
        
        val params = QueryProductDetailsParams.newBuilder()
            .setProductList(productList)
            .build()
        
        val result = billingClient.queryProductDetails(params)
        return result.productDetailsList ?: emptyList()
    }
    
    fun launchPurchaseFlow(activity: Activity, productDetails: ProductDetails) {
        val flowParams = BillingFlowParams.newBuilder()
            .setProductDetailsParamsList(
                listOf(
                    BillingFlowParams.ProductDetailsParams.newBuilder()
                        .setProductDetails(productDetails)
                        .build()
                )
            )
            .build()
        
        billingClient.launchBillingFlow(activity, flowParams)
    }
    
    private fun handlePurchase(purchase: Purchase) {
        if (purchase.purchaseState == Purchase.PurchaseState.PURCHASED) {
            // Grant Pro access
            saveProStatus(true)
            
            // Acknowledge purchase
            if (!purchase.isAcknowledged) {
                val params = AcknowledgePurchaseParams.newBuilder()
                    .setPurchaseToken(purchase.purchaseToken)
                    .build()
                
                billingClient.acknowledgePurchase(params) { billingResult ->
                    if (billingResult.responseCode == BillingClient.BillingResponseCode.OK) {
                        Log.d("Billing", "Purchase acknowledged")
                    }
                }
            }
        }
    }
    
    suspend fun restorePurchases(): Boolean {
        val params = QueryPurchasesParams.newBuilder()
            .setProductType(BillingClient.ProductType.INAPP)
            .build()
        
        val result = billingClient.queryPurchasesAsync(params)
        
        return if (result.purchasesList.isNotEmpty()) {
            saveProStatus(true)
            true
        } else {
            false
        }
    }
}
```

---

## 10. ANALYTICS

### 10.1 Analytics Manager

```kotlin
// core/analytics/AnalyticsManager.kt

class AnalyticsManager(private val context: Context) {
    
    // Using Firebase Analytics (lightweight)
    private val analytics = FirebaseAnalytics.getInstance(context)
    
    fun logEvent(eventName: String, params: Map<String, Any> = emptyMap()) {
        val bundle = Bundle().apply {
            params.forEach { (key, value) ->
                when (value) {
                    is String -> putString(key, value)
                    is Int -> putInt(key, value)
                    is Long -> putLong(key, value)
                    is Double -> putDouble(key, value)
                    is Boolean -> putBoolean(key, value)
                }
            }
        }
        analytics.logEvent(eventName, bundle)
    }
    
    // Predefined events
    fun logToolUsed(toolName: String) {
        logEvent("tool_used", mapOf("tool_name" to toolName))
    }
    
    fun logExportCompleted(toolName: String, fileSize: Long, duration: Long) {
        logEvent("export_completed", mapOf(
            "tool_name" to toolName,
            "file_size" to fileSize,
            "duration_ms" to duration
        ))
    }
    
    fun logPurchaseCompleted(productId: String, price: Double) {
        logEvent("purchase_completed", mapOf(
            "product_id" to productId,
            "price" to price
        ))
    }
}
```

---

**Document Version:** 1.0  
**Last Updated:** 2026-02-09  
**Status:** Ready for Implementation
