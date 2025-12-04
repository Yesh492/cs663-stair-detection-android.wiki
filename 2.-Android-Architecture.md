### Component Architecture

#### 1. MainActivity.kt
**Role**: Central coordinator and UI controller

**Responsibilities**:
- Manages app lifecycle (onCreate, onResume, onPause, onDestroy)
- Initializes all subsystems (YOLO, Gemini, Haptic, Audio)
- Handles CameraX setup and permissions
- Processes camera frames through detection pipeline
- Updates UI based on detection results
- Coordinates multi-modal feedback (visual, audio, haptic)
- Manages user interactions (emergency stop, settings)

**Key Methods**:
- `startCamera()`: Initializes CameraX with ImageAnalysis
- `processFrame(ImageProxy)`: Main detection pipeline entry point
- `updateProfessionalUI(detections)`: Updates all UI elements
- `showHazardState(detections)`: Displays stair detection results
- `preprocessImage(Bitmap)`: Converts images for YOLO input

#### 2. YoloDetector.kt
**Role**: TFLite inference engine

**Responsibilities**:
- Loads and initializes TFLite model from assets
- Performs object detection inference
- Filters detections by confidence threshold
- Classifies stair types (ascending/descending/side)
- Estimates distances (very close/close/medium/far)
- Returns structured Detection objects

**Key Components**:
- `Interpreter`: TFLite inference runtime
- `detect()`: Main inference method
- `analyzeStairType()`: Heuristic classification
- `estimateDistance()`: Distance calculation
- `Detection` data class: Structured output

#### 3. GeminiVisionAssistant.kt
**Role**: AI-powered scene analysis

**Responsibilities**:
- Manages Gemini API client
- Builds context-aware prompts from detection data
- Sends camera frames + prompts to Gemini
- Handles API responses and errors
- Throttles requests (rate limiting: every 8 seconds)
- Falls back to basic TTS on errors

**Key Components**:
- `GenerativeModel`: Gemini 1.5 Flash client
- `analyzeScene()`: Main AI analysis method
- `buildIntelligentPrompt()`: Prompt engineering
- `answerQuestion()`: Interactive Q&A (future feature)

#### 4. GeminiAudioAssistant.kt
**Role**: Text-to-speech audio feedback

**Responsibilities**:
- Initializes Android TTS engine
- Manages speech queue
- Provides basic stair announcements
- Handles Gemini-generated guidance
- Implements speak rate and pitch control

#### 5. HapticFeedbackManager.kt
**Role**: Vibration feedback controller

**Responsibilities**:
- Manages device vibrator
- Provides distance-based vibration patterns
- Lateral guidance vibrations
- Emergency pulse signals
- Respects user preferences (can be disabled)

**Key Features**:
- Pattern-based vibration (VibrationEffect API)
- Distance-aware intensity
- Directional pulses for handrail guidance

#### 6. OverlayView.kt
**Role**: Custom view for drawing bounding boxes

**Responsibilities**:
- Draws green rectangles around detected stairs
- Displays confidence scores on boxes
- Scales normalized coordinates to screen dimensions
- Updates in real-time with new detections

**Rendering**:
- Canvas-based drawing
- Hardware-accelerated (Android View system)
- Minimal performance impact

#### 7. DetectionConfig.kt
**Role**: Global configuration singleton

**Configurable Parameters**:
```kotlin
object DetectionConfig {
    const val ENABLE_AUDIO_FEEDBACK = true
    const val ENABLE_DEMO_MODE = false
    const val SHOW_BOUNDING_BOXES = true
    const val SHOW_FPS = true
    const val CAMERA_ROTATION = 90
    const val CONFIDENCE_THRESHOLD = 0.6f
}
```

### Threading Model

```mermaid
graph LR
    A[Main UI Thread] -->|Camera Init| B[UI Executor]
    B -->|Launch Camera| C[CameraX Internal]
    C -->|Frame Ready| D[Background Executor]
    D -->|Process Frame| E[YOLO Inference]
    E -->|Results| F[runOnUiThread]
    F -->|Update UI| A
    
    D -->|Gemini Request| G[Coroutine IO]
    G -->|API Response| H[Audio TTS]
    H -->|Speak| I[TTS Thread]
```

**Thread Responsibilities**:

1. **Main/UI Thread**:
   - Handles all UI updates
   - Manages user interactions
   - Updates overlay, text views, buttons
   - **Never blocks**: Quick operations only

2. **CameraX Executor** (Single thread):
   - ImageProxy processing
   - Bitmap conversion
   - YOLO preprocessing
   - Inference execution
   - **Blocking allowed**: Heavy computation here

3. **Coroutine IO Dispatcher**:
   - Gemini API calls
   - Network operations
   - Asynchronous operations
   - **Non-blocking**: Returns to main via callbacks

4. **TTS Engine Thread**:
   - Managed by Android TTS
   - Speech synthesis
   - Audio playback
   - **Automatic**: No manual management needed

### Real-Time Inference Pipeline

```mermaid
sequenceDiagram
    participant C as Camera
    participant E as Executor
    participant Y as YOLO
    participant M as MainActivity
    participant U as UI
    participant G as Gemini
    participant A as Audio
    
    C->>E: ImageProxy (30 FPS)
    E->>E: Convert to Bitmap
    E->>E: Resize to 640×640
    E->>E: Normalize pixels
    E->>Y: ByteBuffer input
    Y->>Y: TFLite inference (200ms)
    Y->>E: Detections array
    E->>M: runOnUiThread(detections)
    M->>U: Update visual elements
    M->>A: Speak TTS (if needed)
    M->>G: Analyze scene (every 8s)
    Note over G: Async API call
    G-->>A: AI guidance (2-3s later)
```

**Performance Characteristics**:
- **Frame Processing**: 150-250ms (YOLO inference)
- **UI Update**: <5ms (main thread)
- **Total Latency**: ~200-300ms (camera to display)
- **FPS**: 3-5 (limited by inference time)
- **Gemini Latency**: 2-3 seconds (network + API)

