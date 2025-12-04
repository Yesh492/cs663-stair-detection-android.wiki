### Layout Specifications

**activity_main.xml Structure**:
```xml
<ConstraintLayout>
    <PreviewView (center, match_parent)>
    <OverlayView (overlay on camera)>
    
    <TextView hazardBanner (top, fill_horizontal)>
    <ImageButton settingsButton (top_end)>
    <Button emergencyStopButton (top_end, below settings)>
    
    <TextView stairIcon (below camera, center)>
    <TextView stairType (below icon)>
    
    <LinearLayout (horizontal, below type)>
        <TextView distanceText>
        <TextView confidenceText>
    </LinearLayout>
    
    <TextView stairDetails (below distance row)>
    <TextView firstStepText (below details)>
    <TextView lateralGuidance (below first step)>
    
    <TextView statsPanel (bottom_start)>
    <TextView fpsCounter (bottom_end)>
</ConstraintLayout>
```

### UI Response Times

| Action | Response Time | User Feedback |
|--------|---------------|---------------|
| Stair Detection | <300ms | Visual + Audio + Haptic |
| Button Tap | <100ms | Haptic pulse |
| UI Update | <16ms (60 FPS) | Smooth animation |
| Gemini Response | 2-3s | "Analyzing..." indicator |
| Settings Save | <50ms | Toast confirmation |

### Screenshot Locations

For submission, include these screenshots:

1. **startup_screen.png**: Initial loading state
2. **safe_state.png**: No stairs detected
3. **ascending_detected.png**: Ascending stairs with full UI
4. **descending_detected.png**: Descending stairs
5. **close_proximity.png**: Very close warning with all alerts
6. **handrail_guidance.png**: Left/right arm support visible
7. **settings_screen.png**: Configuration options


---
