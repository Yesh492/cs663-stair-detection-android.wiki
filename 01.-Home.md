## StairVision: AI-Powered Stair Detection for Visual Accessibility

### Project Overview
StairVision is an Android mobile application that provides real-time stair detection and intelligent navigation assistance for visually impaired individuals. Using a custom-trained YOLOv8 object detection model combined with Google Gemini AI, the app delivers multi-modal feedback (visual, audio, and haptic) to help users safely navigate stairs.

### What StairVision Does
- **Real-time Detection**: Identifies stairs in camera view at 3-5 FPS
- **Classification**: Determines stair type (ascending, descending, side view)
- **Distance Estimation**: Calculates approximate distance to stairs
- **Step Counting**: Estimates number of steps based on visual height
- **Handrail Guidance**: Provides left/right arm support recommendations
- **Intelligent Audio**: Uses Gemini AI for context-aware verbal guidance
- **Haptic Feedback**: Distance-based vibration alerts
- **Emergency Controls**: Pause/resume detection for user safety

### Assistive Technology Objective
This project addresses a critical accessibility challenge: **safe stair navigation for individuals with visual impairments**. According to the CDC, falls on stairs account for significant mobility injuries, with visually impaired individuals facing disproportionate risk. StairVision provides:

1. **Early Warning System**: Detects stairs before physical contact
2. **Contextual Guidance**: Describes stair condition, lighting, and handrail location
3. **Multi-sensory Feedback**: Ensures information reaches users through multiple channels
4. **Real-time Processing**: On-device inference for immediate response

### Demo Description
The project includes:
- Live Android app demonstration on OnePlus 9 Pro
- Real-time stair detection in various scenarios (indoor, outdoor, different lighting)
- Audio navigation with Gemini AI integration
- Visual overlay showing detection confidence and bounding boxes
- YouTube video showcasing complete functionality

### Hardware & Software Stack

**Hardware:**
- OnePlus 9 Pro (Snapdragon 888, 12GB RAM)
- 48MP wide-angle camera
- Haptic actuator for vibration feedback

**Software Stack:**
- **OS**: Android 13+
- **Language**: Kotlin
- **ML Framework**: TensorFlow Lite 2.16.1
- **Model**: Custom YOLOv8 (Float32, 12MB)
- **Camera**: AndroidX CameraX 1.3.2
- **AI Integration**: Google Gemini 1.5 Flash
- **IDE**: Android Studio Hedgehog
- **Training**: Google Colab (GPU T4)

---