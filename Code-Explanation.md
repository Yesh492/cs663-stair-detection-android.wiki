#### D. Frame Processing Pipeline (Lines 280-320)
```kotlin
private fun processFrame(imageProxy: ImageProxy) {
    try {
        // 1. Check if detection is paused
        if (detectionPaused) {
            imageProxy.close()  // Release immediately
            return
        }
        
        // 2. Update FPS counter
        updateFps()
        
        // 3. Convert ImageProxy (YUV) to Bitmap (RGB)
        val bitmap = imageProxyToBitmap(imageProxy)
        if (bitmap == null) {
            Log.w(TAG, "Failed to convert ImageProxy")
            return
        }
        
        // 4. Preprocess for YOLO (resize, normalize)
        val inputBuffer = preprocessImage(bitmap)
        
        // 5. Run YOLO inference
        var detections = yoloDetector.detect(inputBuffer, confidenceThreshold)
        
        // 6. Store bitmap for Gemini (separate from YOLO)
        currentFrameBitmap = bitmap
        
        // 7. Update UI on main thread
        runOnUiThread {
            updateProfessionalUI(detections)
            
            // 8. Trigger Gemini AI analysis (every 8 seconds)
            if (detect

ions.isNotEmpty()) {
                geminiVision.analyzeScene(bitmap, detections)
            }
        }
        
    } catch (e: Exception) {
        Log.e(TAG, "Error processing frame", e)
    } finally {
        imageProxy.close()  // ALWAYS close to prevent memory leak
    }
}
```

**Error Handling**: Every path closes ImageProxy to prevent resource leak

---

### 2. YoloDetector.kt (TFLite Engine)

**Purpose**: Encapsulates all YOLO detection logic

#### Key Algorithm (Lines 80-150)
```kotlin
fun detect(inputBuffer: ByteBuffer, confThreshold: Float = 0.6f): List<Detection> {
    inputBuffer.rewind()  // Ensure buffer at start
    
    // Allocate output array: [1][5][8400]
    val output = Array(1) { Array(5) { FloatArray(8400) } }
    
    // Run TFLite inference (~200ms)
    interpreter.run(inputBuffer, output)
    
    val detections = mutableListOf<Detection>()
    var maxConfidence = 0f
    
    // Process all 8400 predictions
    for (i in 0 until 8400) {
        val score = output[0][4][i]  // Confidence
        
        if (score > maxConfidence) maxConfidence = score
        
        if (score >= confThreshold) {
            val x = output[0][0][i]
            val y = output[0][1][i]
            val w = output[0][2][i]
            val h = output[0][3][i]
            
            // Validate coordinates (must be [0,1])
            if (x in 0f..1f && y in 0f..1f && w > 0 && h > 0) {
                val stairType = analyzeStairType(x, y, w, h)
                val distance = estimateDistance(y, h)
                
                detections.add(Detection(x, y, w, h, score, stairType, distance))
            }
        }
    }
    
    Log.d(TAG, "Max confidence: %.3f | Detections: %d".format(maxConfidence, detections.size))
    return detections
}
```

**Key Points**:
- Loops through all 8400 predictions
- Filters by confidence threshold
- Validates coordinates before creating Detection
- Logs performance metrics

---

### 3. GeminiVisionAssistant.kt (AI Integration)

**Purpose**: Sends frames to Gemini API for intelligent analysis

#### Core Logic (Lines 50-100)
```kotlin
fun analyzeScene(bitmap: Bitmap, detections: List<Detection>, force: Boolean = false) {
    val now = System.currentTimeMillis()
    
    // Rate limiting: only analyze every 8 seconds
    if (!force && (now - lastAnalysisTime) < ANALYSIS_INTERVAL_MS) {
        return
    }
    
    if (isAnalyzing) return  // Prevent concurrent requests
    
    lastAnalysisTime = now
    isAnalyzing = true
    
    CoroutineScope(Dispatchers.IO).launch {
        try {
            val prompt = buildIntelligentPrompt(detections)
            
            // Resize to 512x512 to reduce API cost
            val resizedBitmap = Bitmap.createScaledBitmap(bitmap, 512, 512, true)
            
            // Send to Gemini API
            val response = generativeModel.generateContent(
                content {
                    image(resizedBitmap)
                    text(prompt)
                }
            )
            
            // Speak the AI-generated guidance
            response.text?.let { guidance ->
                Log.d(TAG, "✅ Gemini: $guidance")
                audioAssistant.speakNow(guidance)
            }
            
        } catch (e: Exception) {
            Log.e(TAG, "❌ Gemini failed", e)
            // Fallback to basic TTS
            if (detections.isNotEmpty()) {
                val basic = "Stairs detected ahead."
                audioAssistant.speakNow(basic)
            }
        } finally {
            isAnalyzing = false
        }
    }
}
```

**Why Coroutines**: Network calls must not block UI thread

---

### 4. OverlayView.kt (Canvas Drawing)

**Purpose**: Draws bounding boxes over camera preview

#### Render Logic (Lines 30-80)
```kotlin
override fun onDraw(canvas: Canvas) {
    super.onDraw(canvas)
    
    detections.forEach { detection ->
        // Convert normalized [0,1] coordinates to screen pixels
        val left = detection.x * width - (detection.w * width / 2)
        val top = detection.y * height - (detection.h * height / 2)
        val right = detection.x * width + (detection.w * width / 2)
        val bottom = detection.y * height + (detection.h * height / 2)
        
        // Draw green rectangle
        boxPaint.color = Color.GREEN
        boxPaint.strokeWidth = 8f
        boxPaint.style = Paint.Style.STROKE
        
        canvas.drawRect(left, top, right, bottom, boxPaint)
        
        // Draw confidence text
        val confText = "${(detection.score * 100).toInt()}%"
        textPaint.color = Color.WHITE
        textPaint.textSize = 40f
        
        canvas.drawText(confText, left, top - 10, textPaint)
    }
}

fun setDetections(newDetections: List<Detection>) {
    detections = newDetections
    invalidate()  // Trigger redraw
}
```

**Coordinate Conversion**: Normalized → Screen pixels

---

### 5. HapticFeedbackManager.kt

**Purpose**: Provides distance-based vibration feedback

#### Pattern Generation (Lines 20-60)
```kotlin
fun alertForDistance(distance: YoloDetector.Distance) {
    if (!isEnabled) return
    
    val pattern = when (distance) {
        Distance.VERY_CLOSE -> longArrayOf(0, 200, 100, 200)  // Aggressive
        Distance.CLOSE      -> longArrayOf(0, 150, 200, 150)  // Warning
        Distance.MEDIUM     -> longArrayOf(0, 100, 300, 100)  // Gentle
        Distance.FAR        -> return  // No vibration
    }
    
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        vibrator.vibrate(
            VibrationEffect.createWaveform(pattern, -1)  // No repeat
        )
    } else {
        @Suppress("DEPRECATION")
        vibrator.vibrate(pattern, -1)
    }
}

fun lateralGuidance(active: Boolean, isLeft: Boolean) {
    if (!isEnabled || !active) return
    
    // Directional pattern: left vs right feel different
    val pattern = if (isLeft) {
        longArrayOf(0, 50, 50, 100)  // Short-short-long
    } else {
        longArrayOf(0, 100, 50, 50)  // Long-short-short
    }
    
    vibrator.vibrate(VibrationEffect.createWaveform(pattern, -1))
}
```

**Pattern Design**: Different rhythms convey different information

---

### 6. DetectionConfig.kt (Configuration)

**Purpose**: Centralized configuration constants

```kotlin
object DetectionConfig {
    // Feature toggles
    const val ENABLE_AUDIO_FEEDBACK = true
    const val ENABLE_DEMO_MODE = false  // Simulated detections
    const val SHOW_BOUNDING_BOXES = true
    const val SHOW_FPS = true
    
    // Model parameters
    const val CONFIDENCE_THRESHOLD = 0.6f
    const val CAMERA_ROTATION = 90  // OnePlus 9 Pro specific
    
    // Performance
    const val TARGET_FPS = 5
    const val MAX_DETECTION_AGE_MS = 5000L
    
    // Gemini AI
    const val GEMINI_ANALYSIS_INTERVAL_MS = 8000L
}
```

**Why Object**: Singleton pattern, globally accessible

---

### How Files Work Together

**Detection Flow**:
```
MainActivity.processFrame()
    ↓
YoloDetector.detect()
    ↓
MainActivity.updateProfessionalUI()
    ↓
├── OverlayView.setDetections() [Visual]
├── GeminiAudioAssistant.speak() [Audio]
├── HapticFeedbackManager.alert() [Haptic]
└── GeminiVisionAssistant.analyzeScene() [AI]
```

**Dependency Graph**:
```
MainActivity
├── YoloDetector (TFLite inference)
├── GeminiVisionAssistant
│   └── GeminiAudioAssistant (TTS)
├── HapticFeedbackManager
└── OverlayView
```

---