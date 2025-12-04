# StairVision User Interface Documentation
## Complete GUI Reference Guide

This document provides comprehensive documentation of StairVision's user interface, explaining each visual element, its purpose, and how users interact with the app.

---

## Table of Contents

1. [Main Detection Screen](#main-detection-screen)
2. [Hazard Detection State](#hazard-detection-state)
3. [Safe State](#safe-state)
4. [Settings Screen](#settings-screen)
5. [Visual Overlays](#visual-overlays)
6. [Status Indicators](#status-indicators)

---

## Main Detection Screen

### Overview

The main screen provides real-time camera preview with AI-powered stair detection and multi-layered visual feedback.

### Screen Layout

```
┌─────────────────────────────────────────────┐
│  Status Bar (Time, Battery, etc.)           │
├─────────────────────────────────────────────┤
│  🚨 HAZARD DETECTED  [⚙️ Settings]          │ ← Top Banner
├─────────────────────────────────────────────┤
│                                              │
│                                              │
│         📷 CAMERA PREVIEW                    │
│      with Visual Overlays:                   │
│      • Red bounding boxes                    │
│      • Blue guidance lines                   │
│      • Orange edge indicators                │
│      • Green first-step marker               │
│                                              │
│                                    [START]   │ ← Emergency Stop
│                                  or[STOP]    │
│                                              │
├─────────────────────────────────────────────┤
│  🔴 FPS: 3 | Detections: 1 | Accuracy: 97% │ ← Performance Stats
├─────────────────────────────────────────────┤
│  🚨 ⬇️ DESCENDING STAIRS (3)               │ ← Detection Panel
│  0m away              Confidence: 84%        │
│  descending stairs | 15-20 steps | Conf: 84%│
│  First step: 0.5-1m                          │
│  ✅ CENTERED                                │
│  Handrails available both sides              │
└─────────────────────────────────────────────┘
```

---

## Hazard Detection State

When stairs are detected, the UI enters **Hazard Mode** with comprehensive visual and informational feedback.

### Top Banner
#### HAZARD DETECTED Banner
- **Location**: Top of screen, full width
- **Color**: Bright red (#E53935)
- **Text**: "HAZARD DETECTED" in white, bold text
- **Purpose**: Immediate visual alert that stairs have been detected
- **Behavior**: Appears instantly when YOLO detects stairs
- **Icon**: ⚙️ Settings icon on right side

**Visual Impact**: High-contrast red banner ensures visibility even in peripheral vision

---

### Detection Information Panel (Bottom)

The bottom panel displays comprehensive detection details in a dark semi-transparent overlay.

#### 1. Alert Icon & Stair Type

![Screenshot_2025-12-04-12-01-57-50_87fd94483f2a26039e052ebb7094a6c1](https://github.com/user-attachments/assets/67b78259-b417-481e-86ed-f759e971c0ea)


![Screenshot_2025-12-04-12-08-14-88_92460851df6f172a4592fca41cc2d2e6](https://github.com/user-attachments/assets/ab8fd20e-d9eb-4954-b144-6dc44663c05f)

```
🚨 ⬇️ DESCENDING STAIRS (3)
```
- **Alert Icon**: 🚨 Red siren icon
- **Direction Icon**: 
  - ⬆️ for Ascending stairs
  - ⬇️ for Descending stairs
  - ↔️ for Side view
- **Stair Type**: ASCENDING/DESCENDING/SIDE VIEW in white text
- **Detection Count**: Number in parentheses (e.g., "(3)" means 3 stairs detected)

#### 2. Distance & Confidence Row
```
0m away              Confidence: 84%
```
- **Left Side**: Distance in meters (0m, 1m, 2m, 3m, etc.)
- **Right Side**: AI confidence percentage (75-100%)
- **Color Coding**:
  - Very Close (0-1m): Red text, urgent
  - Close (1-2m): Orange text, caution
  - Medium (2-3m): Yellow text, prepare
  - Far (3-5m): White text, informational

#### 3. Detailed Statistics
```
descending stairs | 15-20 steps | Conf: 84%    FPS: 3
```
- **Type Description**: Full text description
- **Step Count**: Estimated number of steps (e.g., "15-20 steps")
- **Confidence**: Percentage value
- **FPS**: Current frame processing rate

#### 4. First Step Distance
```
First step: 0.5-1m
```
- **Color**: Green text (#4CAF50)
- **Purpose**: Precise distance to first step for safe navigation
- **Visibility**: Only shown when stairs are CLOSE or VERY_CLOSE
- **Distance Ranges**:
  - Very Close: "0.5-1m"
  - Close: "1-2m"
  - Medium: "2-3m"
  - Far: "3-5m"

#### 5. Lateral Guidance
```
✅ CENTERED
Handrails available both sides
```
OR
```
⬅️ HANDRAIL ON RIGHT
Use right arm for support
```
OR
```
➡️ HANDRAIL ON LEFT
Use left arm for support
```

- **Color**: Yellow-orange (#FFA726)
- **Purpose**: Directional guidance for handrail usage
- **Three States**:
  1. **CENTERED**: Stairs directly ahead, handrails on both sides
  2. **HANDRAIL ON RIGHT**: User should use right arm
  3. **HANDRAIL ON LEFT**: User should use left arm
- **Behavior**: Updates based on stair position in frame

---

## Safe State

When no stairs are detected, the UI displays a reassuring safe state.

### No Hazards Screen

<img width="422" height="886" alt="Screenshot 2025-12-04 at 12 18 26 PM" src="https://github.com/user-attachments/assets/9b2f7c60-62d7-4546-aed1-3194d00f7a2d" />


#### Top Section
- **Banner**: Hidden or shows neutral state
- **Stop Button**: Still available for pausing detection

#### Bottom Panel
```
✅ NO HAZARDS DETECTED
Path clear              Keep scanning...
Searching for stairs                 FPS: 2
```

- **Icon**: ✅ Green checkmark
- **Message**: "NO HAZARDS DETECTED" in white
- **Left Status**: "Path clear"
- **Right Status**: "Keep scanning..."
- **Details**: "Searching for stairs"
- **FPS Counter**: Shows current processing rate

**Visual Design**: Dark semi-transparent panel, calm and reassuring

---

## Visual Overlays

### Bounding Boxes
- **Color**: Red (#F44336)
- **Style**: 3px thick lines
- **Purpose**: Show exact detected stair location
- **Shape**: Rectangular box around stairs
- **Behavior**: Follows stairs in real-time as camera moves

### Guidance Lines
- **Color**: Blue (#2196F3)
- **Style**: Dashed vertical lines
- **Purpose**: Show recommended path direction
- **Location**: Center of detected stairs
- **Function**: Visual alignment aid for users

### Edge Indicators
- **Color**: Orange-yellow (#FFA726)
- **Style**: Solid vertical lines
- **Purpose**: Mark stair edges and boundaries
- **Location**: Left and right edges of staircase
- **Function**: Width perception aid

### First Step Edge
- **Color**: Green (#4CAF50)
- **Style**: Thick horizontal line at bottom of stairs
- **Purpose**: Show exact location of first step
- **Visibility**: Only when stairs are VERY_CLOSE or CLOSE
- **Label**: "FIRST STEP EDGE" in green text

---

## Emergency Stop Button

### Location
Top-right corner of camera preview

### Two States:

#### START Button (Paused State)
- **Text**: "START"
- **Color**: Green background (#4CAF50)
- **Size**: Large, easily tappable (~120×120dp)
- **Function**: Resume detection after pause
- **Audio**: "Detection resumed" when pressed

#### STOP Button (Active State)
- **Text**: "STOP"
- **Color**: Red background (#F44336)
- **Size**: Large, easily tappable (~120×120dp)
- **Function**: Pause all detection and alerts
- **Audio**: "Detection paused" when pressed

### Behavior
- **Toggle**: Single tap switches between START/STOP
- **Haptic**: Single pulse feedback on press
- **State Memory**: Remembers pause state
- **Emergency Use**: Quick way to silence alerts in meetings/quiet areas

---

## Settings Screen

Access via ⚙️ icon in top-right of main screen.

### Screen Layout

![Screenshot_2025-12-04-12-20-21-09_87fd94483f2a26039e052ebb7094a6c1](https://github.com/user-attachments/assets/42bd0d75-b1e4-4436-846f-c46a93d81f5f)


### Setting 1: Haptic Feedback

#### Title
"Haptic Feedback"

#### Control
Toggle switch: "Enable Vibration Alerts"

#### States
- **ON** (Teal toggle): Vibration enabled
- **OFF** (Gray toggle): Vibration disabled

#### Function
Controls whether the app provides haptic (vibration) feedback for different distance zones:
- **Very Close**: Strong continuous vibration
- **Close**: Medium pulsing pattern
- **Medium**: Light single pulse
- **Far**: No vibration

#### Default
ON (enabled)

---

### Setting 2: Lateral Guidance

#### Title
"Lateral Guidance"

#### Control
Toggle switch: "Show Directional Arrows"

#### States
- **ON** (Teal toggle): Shows handrail guidance
- **OFF** (Gray toggle): Hides handrail guidance

#### Function
Controls whether the app displays lateral guidance messages:
- "HANDRAIL ON RIGHT - Use right arm for support"
- "HANDRAIL ON LEFT - Use left arm for support"
- "CENTERED - Handrails available both sides"

#### Default
ON (enabled)

---

### Setting 3: Audio Alert Proximity

#### Title
"Audio Alert Proximity"

#### Subtitle
"Distance for Initial TTS Warning"

#### Control
Slider with value display

#### Range
- **Minimum**: 1.0m (closest alert distance)
- **Maximum**: 5.0m (farthest alert distance)
- **Current Value**: Displayed on right (e.g., "4.9m")

#### Function
Sets the distance threshold at which audio (Text-to-Speech) alerts begin:
- If set to 4.9m: Alert when stairs detected within 4.9 meters
- Lower values = User gets closer before alert
- Higher values = Earlier warnings

#### Color
Teal slider track (#009688)

#### Default
4.9m (early warning for maximum safety)

---

### Setting 4: Detection Sensitivity

#### Title
"Detection Sensitivity"

#### Subtitle
"Confidence Threshold"

#### Control
Slider with percentage display

#### Range
- **Minimum**: 30% (More detections, may include false positives)
- **Maximum**: 90% (Fewer false positives, may miss some stairs)
- **Current Value**: Displayed on right (e.g., "75%")

#### Labels
- **Left**: "30% (More detections)"
- **Right**: "90% (Fewer false positives)"

#### Function
Sets the AI confidence threshold for accepting detections:
- **Low (30-50%)**: Detects more stairs but may have false positives
- **Medium (60-75%)**: Balanced accuracy and detection rate
- **High (80-90%)**: Only very confident detections, fewer false alarms

#### Color
Teal slider track (#009688)

#### Recommended Values
- **Busy environments**: 70-80% (reduce false positives)
- **Testing/Demo**: 60-70% (balanced)
- **Maximum safety**: 50-60% (catch all stairs, even uncertain)

#### Default
75% (balanced for real-world use)

---

### Back Button

#### Location
Bottom of settings screen

#### Design
- **Color**: Blue background (#2196F3)
- **Text**: "← BACK TO CAMERA" in white
- **Size**: Full-width button
- **Style**: Bold, prominent

#### Function
- Returns user to main camera/detection screen
- Saves all settings automatically
- No confirmation needed

---

## Status Indicators

### FPS Counter
```
🔴 FPS: 3 | Detections: 1 | Accuracy: 97%
```

#### Location
Bottom-left corner of camera preview

#### Components

1. **Red Dot**: 🔴 Recording/processing indicator
2. **FPS**: Frames Per Second (processing speed)
   - 4-5 FPS = Good performance
   - 2-3 FPS = Acceptable
   - 0-1 FPS = Processing issue
3. **Detections**: Current number of detected stairs
   - 0 = No stairs
   - 1-3 = Normal range
   - 3+ = Multiple staircases visible
4. **Accuracy**: Model confidence
   - 90-100% = Excellent
   - 80-90% = Good
   - Below 80% = Lower confidence

#### Color
White text on semi-transparent black background

#### Purpose
Transparency for developers/testers to monitor system performance

---

## Color Coding System

### Alert Levels

#### 🔴 Red (Critical)
- **Use**: HAZARD DETECTED banner, bounding boxes, STOP button
- **Meaning**: Immediate danger, stairs very close
- **HEX**: #F44336

#### 🟠 Orange (Warning)
- **Use**: Edge indicators, medium-distance warnings
- **Meaning**: Caution, stairs approaching
- **HEX**: #FFA726

#### 🟡 Yellow (Attention)
- **Use**: Lateral guidance text
- **Meaning**: Directional information, attention needed
- **HEX**: #FFC107

#### 🟢 Green (Safe/Positive)
- **Use**: First step marker, START button, safe state checkmark
- **Meaning**: Safety confirmation, positive feedback
- **HEX**: #4CAF50

#### 🔵 Blue (Guidance)
- **Use**: Center guidance lines, BACK button
- **Meaning**: Directional guidance, navigation aid
- **HEX**: #2196F3

#### ⚪ White (Primary Text)
- **Use**: Main text, labels, headings
- **Meaning**: Primary information
- **HEX**: #FFFFFF

#### ⚫ Black/Dark (Background)
- **Use**: Info panels, overlays
- **Meaning**: Contrast background
- **HEX**: #000000 (50% transparent)

---

## Typography

### Font Hierarchy

#### Primary Headings
- **Example**: "HAZARD DETECTED", "DESCENDING STAIRS"
- **Size**: 24-28sp
- **Weight**: Bold
- **Color**: White
- **Use**: Main alerts, screen titles

#### Secondary Text
- **Example**: Distance, Confidence, Step count
- **Size**: 18-20sp
- **Weight**: Medium
- **Color**: White/Gray
- **Use**: Supporting information

#### Tertiary Text
- **Example**: Settings descriptions, FPS counter
- **Size**: 14-16sp
- **Weight**: Regular
- **Color**: Gray
- **Use**: Detailed info, helper text

#### Monospace (Stats)
- **Example**: FPS counter, coordinates
- **Size**: 14sp
- **Weight**: Regular
- **Font**: Monospace
- **Use**: Technical data

---

## Interactive Elements

### Tap Targets

#### Minimum Size
All interactive elements meet accessibility standards:
- **Buttons**: 48×48dp minimum
- **Toggles**: 56×56dp minimum  
- **Sliders**: Full width, 48dp height minimum

#### Visual Feedback
- **Tap**: Material ripple effect
- **Toggle**: Smooth slide animation
- **Slider**: Real-time value update
- **Button**: Press state + haptic pulse

---

## Accessibility Features

### Visual Accessibility

1. **High Contrast**
   - Red hazard banner on light/dark backgrounds
   - White text on dark overlays
   - Minimum 4.5:1 contrast ratio

2. **Large Text**
   - Primary alerts: 24-28sp
   - Supports system font scaling
   - No text smaller than 14sp

3. **Icon Redundancy**
   - Icons + text labels (🚨 "HAZARD DETECTED")
   - Color + shape coding
   - Multiple visual cues

### Audio Accessibility

1. **Text-to-Speech**
   - All visual alerts have audio equivalents
   - YOLO: "Ascending stairs detected"
   - Gemini: Detailed scene description

2. **Configurable Alerts**
   - Adjustable alert distance (1-5m)
   - Enable/disable audio in settings

### Haptic Accessibility

1. **Vibration Patterns**
   - Distance-based intensity
   - Lateral direction pulses
   - Emergency stop confirmation

2. **Toggle Control**
   - Can disable haptics in settings
   - Useful in quiet/professional settings

---

## UI States Summary

| State | Top Banner | Bottom Panel | Overlays | Stop Button |
|-------|------------|--------------|----------|-------------|
| **Hazard (Close)** | Red "HAZARD DETECTED" | Full details with guidance | All overlays visible | STOP (red) |
| **Hazard (Far)** | Red "HAZARD DETECTED" | Basic details | Bounding boxes only | STOP (red) |
| **Safe** | Hidden | "NO HAZARDS DETECTED" | None | STOP (red) |
| **Paused** | Hidden | "DETECTION PAUSED" | None | START (green) |
| **Settings** | N/A | N/A | N/A | N/A |

---

## Design Philosophy

### 1. Safety First
- **Red hazard banner**: Impossible to miss
- **Multiple feedback modes**: Visual + Audio + Haptic
- **Immediate alerts**: Sub-250ms YOLO detection

### 2. Information Hierarchy
- **Most Critical**: Hazard banner (top, red, large)
- **Essential Details**: Distance and type (large text)
- **Supporting Info**: Step count, confidence (medium text)
- **Technical Data**: FPS, accuracy (small text, corner)

### 3. Accessibility
- **Universal Design**: Works for sighted and visually impaired
- **Multi-modal**: Never rely on one sense alone
- **Configurable**: Users customize to their needs

### 4. Simplicity
- **No clutter**: Only essential information shown
- **Clear states**: Hazard vs Safe immediately obvious
- **One-tap controls**: Emergency stop, settings access

---

## Comparison: Hazard vs Safe States

### Hazard State
```
🚨 RED BANNER
📷 Camera with RED BOXES + BLUE LINES + ORANGE EDGES
🚨 ⬇️ DESCENDING STAIRS (3)
0m away | 84% confidence
15-20 steps | First step: 0.5-1m
✅ CENTERED | Handrails both sides
```
**Visual Impact**: High urgency, immediate attention

### Safe State
```
📷 Clear Camera View
✅ NO HAZARDS DETECTED
Path clear | Keep scanning
Searching for stairs
```
**Visual Impact**: Calm, reassuring, monitoring continues

---

## User Workflows

### Scenario 1: Approaching Stairs

1. **User walks** → Camera continuously scans
2. **Stairs appear** (3m away) → YOLO detects
3. **UI updates instantly**:
   - Red "HAZARD DETECTED" banner
   - Bounding boxes appear
   - Audio: "Descending stairs detected"
4. **User gets closer** (1m away)
   - "First step: 0.5-1m" appears in green
   - Strong haptic pulse
   - More detailed audio guidance
5. **Gemini analysis completes** (after 1.5s)
   - Rich audio: "Descending staircase, dimly lit, handrail on right..."
6. **User navigates safely**
   - Continuous visual/audio/haptic feedback
   - Real-time distance updates

### Scenario 2: User Wants to Pause Detection

1. **User taps STOP button** (top-right, red)
2. **UI changes**:
   - Button becomes green "START"
   - Audio: "Detection paused"
   - Bottom panel: "DETECTION PAUSED"
   - All overlays hidden
3. **User resumes later**:
   - Taps green START button
   - Audio: "Detection resumed"
   - Button becomes red "STOP"
   - Detection begins immediately

### Scenario 3: Adjusting Settings

1. **User taps ⚙️ icon** (top-right of main screen)
2. **Settings screen opens**
3. **User adjusts Confidence Threshold**: 75% → 65%
4. **User adjusts Alert Distance**: 4.9m → 3.0m
5. **User taps "BACK TO CAMERA"**
6. **Returns to main screen** with new settings active
7. **Settings automatically saved**

---

## Technical Implementation Notes

### Layout Files
- `activity_main.xml`: Main detection screen
- `activity_settings.xml`: Settings screen
- Custom OverlayView for bounding boxes

### Key UI Components
- PreviewView (CameraX)
- ConstraintLayout (flexible positioning)
- TextView (info panels)
- Button (emergency stop)
- Switch (settings toggles)
- SeekBar (settings sliders)

### Color Resources (colors.xml)
```xml
<color name="hazard_red">#F44336</color>
<color name="safe_green">#4CAF50</color>
<color name="warning_orange">#FFA726</color>
<color name="guidance_blue">#2196F3</color>
<color name="confidence_yellow">#FFC107</color>
```

---

## Conclusion

StairVision's UI is designed with three principles:

1. **Safety**: Immediate, unmissable hazard alerts
2. **Clarity**: Essential information at a glance
3. **Accessibility**: Multi-modal feedback for all users

The interface balances urgency (red hazard alerts) with reassurance (green safe states), technical precision (confidence percentages) with human guidance (handrail directions), and professional design with accessibility requirements.

Every element serves the core mission: **keeping users safe while navigating stairs**.

---

**For More Information:**
- See `YOLO_GEMINI_HYBRID.md` for AI system details
- See `EMULATOR_DEMO_GUIDE.md` for testing instructions
- See `README.md` for project overview
