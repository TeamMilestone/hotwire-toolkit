---
name: init-native
description: Initialize Hotwire Native for iOS or Android mobile app
allowed-tools: Write, Bash, Read, Glob
---

# Initialize Hotwire Native Mobile App

You are helping the user set up a Hotwire Native mobile app that wraps their Hotwire web application.

## Context

- Platform: $ARGUMENTS[0] (ios, android, or both)
- Current directory: !`pwd`
- Existing iOS project: !`ls -d *.xcodeproj ios/ 2>/dev/null || echo "None"`
- Existing Android project: !`ls -d app/build.gradle android/ 2>/dev/null || echo "None"`

## Your Task

Based on the platform requested, set up Hotwire Native:

### For iOS ($ARGUMENTS[0] == "ios" or "both"):

1. **Check Xcode project**:
   - If existing: Guide integration
   - If none: Explain they need to create Xcode project first

2. **Swift Package Manager setup**:
   - Add HotwireNative dependency (latest: 1.2.2)
   - URL: https://github.com/hotwired/hotwire-native-ios

3. **Create core files**:
   - `SceneDelegate.swift`: Navigation controller setup
   - `PathConfiguration.json`: URL routing rules
   - `BridgeComponent.swift`: Example bridge (if needed)

4. **Configure Info.plist**:
   - Add necessary permissions (if camera, location, etc. needed)
   - Configure URL schemes if needed

### For Android ($ARGUMENTS[0] == "android" or "both"):

1. **Check Android project**:
   - Verify Gradle configuration
   - Check compileSdk, minSdk (minimum 26)

2. **Add Hotwire Native dependency** (build.gradle):
   ```kotlin
   dependencies {
       implementation("dev.hotwire:core:1.2.4")
   }
   ```

3. **Create core files**:
   - `MainActivity.kt`: Navigation host setup
   - `path-configuration.json`: URL routing rules (in assets/)
   - `BridgeComponent.kt`: Example bridge (if needed)

4. **Configure AndroidManifest.xml**:
   - Internet permission
   - Clear text traffic (for local development)

### Path Configuration

Create a starter path-configuration.json:
```json
{
  "settings": {
    "screenshots_enabled": true
  },
  "rules": [
    {
      "patterns": ["/new$", "/edit$"],
      "properties": {
        "presentation": "modal"
      }
    },
    {
      "patterns": [".*"],
      "properties": {
        "presentation": "default"
      }
    }
  ]
}
```

### Base URL Configuration

Set the production URL:
- iOS: In SceneDelegate
- Android: In MainActivity

For local development, use:
- iOS Simulator: `http://localhost:3000`
- Android Emulator: `http://10.0.2.2:3000`

## Best Practices

1. Start with path configuration for navigation rules
2. Use Bridge Components only when native features needed
3. Test on both physical devices and emulators
4. Enable screenshots for debugging path configuration

## After Setup

Explain to the user:
1. How to run the mobile app
2. How to connect to their web server (local dev URL)
3. How to add new routes to path configuration
4. When and how to create bridge components
5. Next steps for customization
