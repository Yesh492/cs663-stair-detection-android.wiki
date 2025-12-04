### Connect Android Device

#### Enable Developer Options
1. **Settings → About Phone**
2. Tap "Build Number" 7 times
3. Enter PIN/password if prompted
4. "Developer options" now appears in Settings

#### Enable USB Debugging
1. **Settings → System → Developer Options**
2. Toggle "USB Debugging" ON
3. Toggle "Stay Awake" ON (optional, keeps screen on)

#### Connect via USB
1. Plug device into computer via USB cable
2. On device: Allow USB debugging popup
3. Check "Always allow from this computer"
4. Click "Allow"

**Verify Connection:**
```bash
adb devices
# Expected output:
# List of devices attached
# ABC123456789    device
```

**If "unauthorized":**
- Unplug and replug USB
- Revoke USB debugging authorizations (Developer Options)
- Re-enable and reconnect

---

### Grant Permissions (First Run)

**Required Permissions:**
- **Camera**: For capturing video frames
- **Internet**: For Gemini AI (optional)
- **Vibrate**: For haptic feedback

**Permission Flow:**
1. App launches
2. Camera permission dialog appears
3. Tap "While using the app" or "Allow"
4. Camera starts automatically

**If Permission Denied:**
- Open device Settings → Apps → StairVision → Permissions
- Manually enable Camera permission
- Restart app

---

### Build & Run

#### Method A: Android Studio (GUI)
1. Select device from dropdown (top toolbar)
2. Click ▶️ green "Run" button
3. Build starts (first time: 2-4 minutes)
4. APK installs to device automatically
5. App launches on device

#### Method B: Command Line
```bash
# Build debug APK
./gradlew assembleDebug

# Install on device
adb install -r app/build/outputs/apk/debug/app-debug.apk

# Launch app
adb shell am start -n com.example.stairvision/.MainActivity
```

**Build Output Location:**
```
app/build/outputs/apk/debug/app-debug.apk
```

---

### Verify Installation

#### Checklist:
- [ ] App icon appears on device home screen
- [ ] App launches without crashing
- [ ] Camera permission granted
- [ ] Camera preview visible
- [ ] "Searching for stairs..." text displayed
- [ ] FPS counter updating (bottom right)

#### Test Detection:
1. Point camera at stairs (real or image)
2. Wait 1-2 seconds for detection
3. Verify:
   - [ ] Red "HAZARD DETECTED" banner appears
   - [ ] Stair type displayed (e.g., "⬆️ ASCENDING STAIRS")
   - [ ] Bounding box drawn on stairs (green)
   - [ ] Audio announces "Stairs detected"
   - [ ] Device vibrates (if enabled)

---

### Logcat Verification

**View Real-Time Logs:**
```bash
# Filter for StairVision logs
adb logcat | grep "StairVision\|MainActivity\|YoloDetector"

# Or view in Android Studio
# View → Tool Windows → Logcat
```

**Expected Log Output:**
```
StairVision: ✅ TTS test executed successfully
YoloDetector: Model loaded successfully
YoloDetector: Input shape: [1, 640, 640, 3]
YoloDetector: Output shape: [1, 5, 8400]
MainActivity: Camera started successfully
YoloDetector: Inference: 187ms | Max conf: 0.923 | Detections: 1
GeminiVisionAssistant: 🤖 Starting Gemini AI analysis...
GeminiVisionAssistant: ✅ Gemini guidance: I see a well-maintained...
```

**Common Errors:**
- `Camera permission denied` → Grant permission manually
- `Model not found` → Check assets folder contains .tflite
- `TFLite initialization failed` → Rebuild project
- `Gemini API error` → Check API key in local.properties

---

