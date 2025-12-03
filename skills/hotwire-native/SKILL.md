---
name: hotwire-native
description: This skill should be used when the user asks about "hotwire native", "ios integration", "android integration", "path configuration", "bridge components", "native screens", "web to mobile", "mobile app with hotwire", "swift hotwire", "kotlin hotwire", "turbo native", "webview mobile app", or needs guidance on building mobile apps with Hotwire Native for iOS/Android.
version: 1.0.0
---

# Hotwire Native for Mobile Apps

## Overview

Hotwire Native wraps your Hotwire web application in a native mobile shell for iOS and Android. It provides native navigation, platform integrations, and the ability to enhance web features with native capabilities while keeping your core logic on the server.

**Philosophy**: Web-first development + Native enhancements when needed = Fast, maintainable mobile apps

**Latest Versions**:
- iOS: 1.2.2 (Swift Package)
- Android: 1.2.4 (Maven)

---

## Architecture Overview

```
┌─────────────────────────────────────────────┐
│         Your Rails/Node Web App             │
│     (Hotwire: Turbo + Stimulus)            │
│     Runs on server or local dev            │
└──────────────────┬──────────────────────────┘
                   │ HTTPS
                   ↓
┌─────────────────────────────────────────────┐
│     Native Shell (iOS/Android)              │
│  ┌─────────────────────────────────────┐   │
│  │  Turbo WebView                      │   │
│  │  - Renders HTML                     │   │
│  │  - JavaScript Bridge                │   │
│  │  - Native Navigation               │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │  Path Configuration                │   │
│  │  - URL routing rules                │   │
│  │  - Presentation styles              │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │  Bridge Components (Optional)       │   │
│  │  - Camera, Location, Haptics       │   │
│  │  - Biometrics, Share Sheet         │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │  Native Screens (Optional)         │   │
│  │  - Fully native when needed        │   │
│  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘
```

---

## Core Concepts

### 1. Path Configuration

**What**: JSON file that defines how URLs should be displayed in the app.

**Why**: Control navigation behavior without server changes.

**Location**:
- iOS: Bundled in Xcode project
- Android: `assets/path-configuration.json`

**Structure**:
```json
{
  "settings": {
    "screenshots_enabled": true
  },
  "rules": [
    {
      "patterns": ["/new$", "/edit$"],
      "properties": {
        "presentation": "modal",
        "context": "modal"
      }
    },
    {
      "patterns": ["/admin"],
      "properties": {
        "presentation": "none"
      }
    },
    {
      "patterns": [".*"],
      "properties": {
        "presentation": "default",
        "pull_to_refresh_enabled": true
      }
    }
  ]
}
```

**Key Properties**:

#### presentation
- `default`: Push onto navigation stack (most common)
- `modal`: Present modally (slides up from bottom)
- `replace`: Replace current screen
- `clear_all`: Clear entire navigation stack
- `refresh`: Reload current screen
- `none`: Don't navigate (handled by web only)

#### context
- `default`: Normal navigation
- `modal`: Modal context (shows close button)

#### Additional Properties
- `pull_to_refresh_enabled`: Enable pull-to-refresh gesture
- `uri`: Override destination URL
- `fallback_uri`: Where to go if navigation fails

**Example Patterns**:
```json
{
  "rules": [
    // Forms as modals
    {
      "patterns": ["/posts/new", "/posts/\\d+/edit"],
      "properties": { "presentation": "modal" }
    },

    // Settings stack
    {
      "patterns": ["/settings"],
      "properties": {
        "presentation": "default",
        "pull_to_refresh_enabled": false
      }
    },

    // External links (don't navigate, open in Safari)
    {
      "patterns": ["https://docs.example.com"],
      "properties": { "presentation": "none" }
    },

    // Native screen
    {
      "patterns": ["/profile"],
      "properties": {
        "presentation": "default",
        "uri": "turbo://fragment/ProfileFragment"  // Android
        // iOS uses routing in code
      }
    },

    // Catch-all (must be last)
    {
      "patterns": [".*"],
      "properties": { "presentation": "default" }
    }
  ]
}
```

---

### 2. Bridge Components

**What**: Two-way communication between web (Stimulus) and native (Swift/Kotlin).

**When to use**:
- Camera, photo library access
- Location services
- Haptic feedback
- Biometric authentication
- Native share sheet
- Push notifications
- Platform-specific features

**Architecture**:
```
Web (Stimulus Controller)
    ↕ Bridge Messages
Native Component (Swift/Kotlin)
```

**Web Side** (Stimulus):
```javascript
import { BridgeComponent } from "@hotwired/hotwire-native-bridge"

export default class extends BridgeComponent {
  static component = "haptics"

  // Send message to native
  vibrate() {
    this.send("vibrate", { style: "medium" })
  }

  // Receive message from native
  receive(message) {
    if (message.event === "ready") {
      console.log("Native haptics ready")
    }
  }
}
```

**iOS Side** (Swift):
```swift
import HotwireNative
import UIKit

final class HapticsComponent: BridgeComponent {
    override class var name: String { "haptics" }

    override func onReceive(message: Message) {
        guard let event = message.event else { return }

        switch event {
        case "vibrate":
            let style = message.data["style"] as? String ?? "medium"
            performHaptic(style: style)
        default:
            break
        }
    }

    private func performHaptic(style: String) {
        let generator: UIImpactFeedbackGenerator

        switch style {
        case "light":
            generator = UIImpactFeedbackGenerator(style: .light)
        case "heavy":
            generator = UIImpactFeedbackGenerator(style: .heavy)
        default:
            generator = UIImpactFeedbackGenerator(style: .medium)
        }

        generator.impactOccurred()
    }
}
```

**Android Side** (Kotlin):
```kotlin
import android.os.VibrationEffect
import android.os.Vibrator
import dev.hotwire.core.bridge.BridgeComponent
import dev.hotwire.core.bridge.Message

class HapticsComponent(
    name: String,
    private val delegate: BridgeDelegate<HapticsDestination>
) : BridgeComponent<HapticsDestination>(name, delegate) {

    override fun onReceive(message: Message) {
        when (message.event) {
            "vibrate" -> {
                val style = message.data?.get("style") as? String ?: "medium"
                performHaptic(style)
            }
        }
    }

    private fun performHaptic(style: String) {
        val vibrator = delegate.destination?.activity
            ?.getSystemService(Vibrator::class.java) ?: return

        val effect = when (style) {
            "light" -> VibrationEffect.createOneShot(50, 50)
            "heavy" -> VibrationEffect.createOneShot(100, 255)
            else -> VibrationEffect.createOneShot(75, 150)
        }

        vibrator.vibrate(effect)
    }

    companion object {
        const val NAME = "haptics"
    }
}
```

**HTML Usage**:
```html
<button data-controller="haptics"
        data-action="click->haptics#vibrate">
  Tap Me (with haptics)
</button>
```

---

### 3. Native Screens

**What**: Fully native screens (Swift UIViewController / Kotlin Fragment) for performance-critical or complex UI.

**When to use**:
- Complex animations
- Heavy data tables/lists
- Maps with many markers
- Video editing
- AR features
- Performance-critical screens

**iOS Example**:
```swift
// ProfileViewController.swift
import UIKit

class ProfileViewController: UIViewController {
    override func viewDidLoad() {
        super.viewDidLoad()

        // Fully native UI
        setupNavigationBar()
        setupProfileView()
    }

    @objc func editProfile() {
        // Can navigate back to web screens
        let url = URL(string: "https://app.example.com/profile/edit")!
        // Use your navigation coordinator
    }
}
```

**Path Configuration** routing to native:
```json
{
  "patterns": ["/profile"],
  "properties": {
    "presentation": "default"
    // Route in code based on URL pattern
  }
}
```

**In Navigation Coordinator**:
```swift
func handle(url: URL) -> Bool {
    if url.path == "/profile" {
        let vc = ProfileViewController()
        navigationController.pushViewController(vc, animated: true)
        return true
    }
    return false
}
```

---

## iOS Setup Guide

### 1. Create Xcode Project

```bash
# Open Xcode > Create New Project
# Choose: iOS > App
# Name: YourApp
# Interface: Storyboard or SwiftUI
# Language: Swift
```

### 2. Add Hotwire Native via Swift Package Manager

1. Xcode > File > Add Packages
2. Enter URL: `https://github.com/hotwired/hotwire-native-ios`
3. Version: Up to Next Major (1.2.2+)
4. Add to target: Your app

### 3. Configure SceneDelegate

```swift
import UIKit
import HotwireNative

class SceneDelegate: UIResponder, UIWindowSceneDelegate {
    var window: UIWindow?
    private let navigationController = UINavigationController()

    func scene(_ scene: UIScene, willConnectTo session: UISceneSession,
               options connectionOptions: UIScene.ConnectionOptions) {
        guard let windowScene = (scene as? UIWindowScene) else { return }

        // Configure window
        window = UIWindow(windowScene: windowScene)
        window?.rootViewController = navigationController
        window?.makeKeyAndVisible()

        // Configure path configuration
        PathConfiguration.setShared(from: Bundle.main.url(forResource: "path-configuration", withExtension: "json")!)

        // Register bridge components
        BridgeComponent.register(HapticsComponent.self)
        BridgeComponent.register(PhotoUploadComponent.self)

        // Navigate to root URL
        let rootURL = URL(string: "https://your-app.com")!
        let session = Session(delegate: self)
        session.visit(rootURL)
    }
}

extension SceneDelegate: SessionDelegate {
    func session(_ session: Session, didProposeVisit proposal: VisitProposal) {
        // Handle navigation
        let viewController = VisitViewController(url: proposal.url)
        navigationController.pushViewController(viewController, animated: true)
    }

    func session(_ session: Session, didFailRequestForVisitable visitable: Visitable,
                 error: Error) {
        // Handle errors
        print("Visit failed: \(error)")
    }
}
```

### 4. Add path-configuration.json

1. Add file to project
2. Ensure it's included in target
3. Configure as shown above

### 5. Info.plist Configuration

```xml
<!-- Allow HTTP in development -->
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSAllowsArbitraryLoads</key>
    <true/>
</dict>

<!-- Or specific domain -->
<key>NSAppTransportSecurity</key>
<dict>
    <key>NSExceptionDomains</key>
    <dict>
        <key>localhost</key>
        <dict>
            <key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
            <true/>
        </dict>
    </dict>
</dict>
```

### 6. Development URL

```swift
// For iOS Simulator, use localhost
let rootURL = URL(string: "http://localhost:3000")!

// For production
let rootURL = URL(string: "https://app.example.com")!
```

---

## Android Setup Guide

### 1. Create Android Project

```bash
# Android Studio > New Project
# Choose: Empty Activity
# Language: Kotlin
# Minimum SDK: API 26 (Android 8.0)
```

### 2. Add Hotwire Native Dependency

**build.gradle (Project level)**:
```kotlin
buildscript {
    repositories {
        google()
        mavenCentral()
    }
}
```

**build.gradle (Module level)**:
```kotlin
dependencies {
    implementation("dev.hotwire:core:1.2.4")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("androidx.core:core-ktx:1.12.0")
}

android {
    compileSdk = 34

    defaultConfig {
        minSdk = 26
        targetSdk = 34
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_1_8
        targetCompatibility = JavaVersion.VERSION_1_8
    }

    kotlinOptions {
        jvmTarget = "1.8"
    }
}
```

### 3. Create MainActivity

```kotlin
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import dev.hotwire.core.bridge.BridgeComponentFactory
import dev.hotwire.core.config.Hotwire
import dev.hotwire.core.turbo.nav.TurboNavGraphDestination

class MainActivity : AppCompatActivity(), TurboActivity {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // Configure Hotwire
        Hotwire.config.pathConfiguration.load(
            context = this,
            location = PathConfigurationLocation(
                assetFilePath = "json/path-configuration.json"
            )
        )

        // Register bridge components
        Hotwire.registerBridgeComponents(
            listOf(
                BridgeComponentFactory(HapticsComponent.NAME, ::HapticsComponent),
                BridgeComponentFactory(PhotoUploadComponent.NAME, ::PhotoUploadComponent)
            )
        )

        // Set up navigation
        if (savedInstanceState == null) {
            Hotwire.navigate("https://your-app.com") {
                setGraph(R.navigation.nav_graph)
                setStartDestination(R.id.webFragment)
            }
        }
    }

    override fun onBackPressed() {
        if (!Hotwire.navigateBack()) {
            super.onBackPressed()
        }
    }
}
```

### 4. Create WebFragment

```kotlin
import dev.hotwire.core.turbo.fragments.TurboWebFragment

class WebFragment : TurboWebFragment()
```

### 5. Navigation Graph

**res/navigation/nav_graph.xml**:
```xml
<?xml version="1.0" encoding="utf-8"?>
<navigation xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/nav_graph"
    app:startDestination="@id/webFragment">

    <fragment
        android:id="@+id/webFragment"
        android:name="com.yourapp.WebFragment"
        android:label="WebFragment">

        <argument
            android:name="location"
            app:argType="string" />
    </fragment>
</navigation>
```

### 6. Add path-configuration.json

**assets/json/path-configuration.json**:
```json
{
  "settings": {
    "screenshots_enabled": true
  },
  "rules": [
    {
      "patterns": [".*"],
      "properties": {
        "presentation": "default"
      }
    }
  ]
}
```

### 7. AndroidManifest.xml

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:usesCleartextTraffic="true"
        android:networkSecurityConfig="@xml/network_security_config">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

**res/xml/network_security_config.xml** (for development):
```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="true">10.0.2.2</domain>
        <domain includeSubdomains="true">localhost</domain>
    </domain-config>
</network-security-config>
```

### 8. Development URL

```kotlin
// Android Emulator: use 10.0.2.2 for host machine's localhost
val rootURL = "http://10.0.2.2:3000"

// Production
val rootURL = "https://app.example.com"
```

---

## Common Bridge Components

### 1. Camera/Photo Upload

Allows taking photos or selecting from library.

**Triggers**: Profile picture, document upload, post photos

**Implementation**: See `/hotwire:create-bridge camera` command

### 2. Haptic Feedback

Provides tactile feedback for interactions.

**Triggers**: Like button, swipe actions, success/error states

**Usage**: Simple, no response needed

### 3. Share Sheet

Native share dialog (share to Messages, Twitter, etc.).

**Triggers**: Share button on posts, articles

**Example**:
```javascript
// Web
send("share", {
  title: "Check this out",
  text: "Amazing article",
  url: "https://example.com/posts/123"
})
```

### 4. Location Services

Request and receive user's location.

**Triggers**: Map views, store locators, check-ins

**Pattern**: Request permission → Receive updates

### 5. Biometric Authentication

Use Face ID, Touch ID, or fingerprint for secure actions.

**Triggers**: Payment confirmation, sensitive data access

**Pattern**: Challenge → Authenticate → Response (success/cancel)

### 6. Push Notifications

Register for and handle push notifications.

**Setup**: Requires server integration (APNs, FCM)

### 7. Status Bar Control

Change status bar color/visibility.

**Triggers**: Dark screens, immersive content

---

## Progressive Enhancement Strategy

Build features in order:

### Level 1: Web-Only
Start with full Hotwire web experience.

```html
<!-- Works everywhere: desktop, mobile web, iOS, Android -->
<form data-controller="post">
  <textarea data-post-target="content"></textarea>
  <button type="submit">Post</button>
</form>
```

### Level 2: Path Configuration
Add mobile-specific navigation without code changes.

```json
{
  "patterns": ["/posts/new"],
  "properties": { "presentation": "modal" }
}
```

### Level 3: Bridge Components
Enhance with native features where beneficial.

```html
<div data-controller="post photo-upload-bridge">
  <textarea data-post-target="content"></textarea>

  <!-- Bridge component: only works in native app -->
  <button data-action="photo-upload-bridge#capture">
    📷 Add Photo
  </button>

  <!-- Fallback: works everywhere -->
  <input type="file" accept="image/*">

  <button type="submit">Post</button>
</div>
```

### Level 4: Native Screens
Full native implementation for performance-critical features.

```json
{
  "patterns": ["/map"],
  "properties": {
    "uri": "turbo://fragment/MapFragment"
  }
}
```

**Key**: Each level works independently. Ship early, enhance later.

---

## Testing Strategy

### 1. Development Servers

**iOS Simulator**:
```bash
# Start Rails server
rails server

# iOS app points to:
# http://localhost:3000
```

**Android Emulator**:
```bash
# Start Rails server
rails server

# Android app points to:
# http://10.0.2.2:3000
```

**Physical Devices** (same WiFi network):
```bash
# Find your machine's IP
ifconfig | grep "inet "

# Start Rails server bound to all interfaces
rails server -b 0.0.0.0

# Mobile app points to:
# http://192.168.1.XXX:3000
```

### 2. Testing Path Configuration

Enable screenshots in path configuration:
```json
{
  "settings": {
    "screenshots_enabled": true
  }
}
```

This shows which URL patterns match which rules (developer mode).

### 3. Testing Bridge Components

**Web fallback**:
```javascript
// Detect if running in native app
get isNativeApp() {
  return window.webkit?.messageHandlers?.nativeBridge !== undefined ||
         window.NativeBridge !== undefined
}

// Use native or fallback
capturePhoto() {
  if (this.isNativeApp) {
    this.send("capturePhoto", {...})
  } else {
    // Web fallback: file input
    this.fileInputTarget.click()
  }
}
```

---

## Common Patterns

### 1. Authentication

**Pattern**: Sign in on web, persist session in native app.

```swift
// iOS: Share cookies with web view
let session = Session(delegate: self)
session.webView.configuration.websiteDataStore = .default()

// Cookies from web persist automatically
```

### 2. Onboarding

**Pattern**: Native onboarding, then web app.

```swift
// Show native onboarding first
if !UserDefaults.standard.bool(forKey: "hasCompletedOnboarding") {
    present(OnboardingViewController(), animated: false)
} else {
    navigateToWebApp()
}
```

### 3. Offline Support

**Pattern**: Cache web pages, show when offline.

```swift
// iOS: Enable caching
let session = Session(delegate: self)
session.webView.configuration.websiteDataStore.httpCookieStore
```

```kotlin
// Android: Enable caching
webView.settings.cacheMode = WebSettings.LOAD_CACHE_ELSE_NETWORK
```

### 4. Deep Links

**Pattern**: Handle URL schemes (yourapp://path).

**iOS**:
```swift
func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
    guard let url = URLContexts.first?.url else { return }

    // Convert deep link to web URL
    let webURL = convertDeepLink(url)
    session.visit(webURL)
}
```

**Android**:
```xml
<!-- AndroidManifest.xml -->
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="yourapp" android:host="posts" />
</intent-filter>
```

---

## Debugging Tips

### iOS

**Enable Web Inspector**:
```swift
#if DEBUG
webView.isInspectable = true
#endif
```

Then: Safari > Develop > Simulator > Your Page

**Log bridge messages**:
```swift
override func onReceive(message: Message) {
    print("[Bridge] Received:", message.event, message.data)
    // Handle message
}
```

### Android

**Enable WebView debugging**:
```kotlin
if (BuildConfig.DEBUG) {
    WebView.setWebContentsDebuggingEnabled(true)
}
```

Then: Chrome DevTools > chrome://inspect

**Log bridge messages**:
```kotlin
override fun onReceive(message: Message) {
    Log.d("Bridge", "Received: ${message.event} ${message.data}")
    // Handle message
}
```

---

## Best Practices

1. **Start Web-First**: Build web app first, wrap in native later
2. **Progressive Enhancement**: Layer native features on top of working web app
3. **Path Configuration Over Code**: Use JSON rules instead of custom navigation logic
4. **Bridge Components Sparingly**: Only for features that truly benefit from native
5. **Test on Real Devices**: Simulators/emulators can't test camera, haptics, etc.
6. **Handle Offline**: Cache content, show meaningful errors
7. **Version API**: Version your bridge component messages for compatibility
8. **Monitor Performance**: Track web view performance, optimize heavy pages
9. **Universal Links**: Use HTTPS URLs that work in browser and app
10. **Accessibility**: Ensure native navigation works with VoiceOver/TalkBack

---

## Platform Differences

| Feature | iOS | Android |
|---------|-----|---------|
| **Package** | Swift Package Manager | Gradle/Maven |
| **Language** | Swift | Kotlin |
| **Min Version** | iOS 14+ | Android 8.0 (API 26) |
| **Webview** | WKWebView | WebView |
| **Navigation** | UINavigationController | Navigation Component |
| **Dev URL** | `localhost:3000` | `10.0.2.2:3000` |
| **Debug** | Safari Web Inspector | Chrome DevTools |
| **Permissions** | Info.plist | AndroidManifest.xml |

---

## Next Steps

- Use `/hotwire:init-native ios` to set up iOS project
- Use `/hotwire:init-native android` to set up Android project
- Use `/hotwire:create-bridge [name]` to create bridge components
- Explore native-converter agent for identifying native opportunities

Build amazing mobile apps while keeping your code on the server!
