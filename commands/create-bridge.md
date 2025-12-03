---
name: create-bridge
description: Create a Bridge Component for web-native communication in Hotwire Native
allowed-tools: Write, Read, Glob
---

# Create Hotwire Native Bridge Component

You are helping the user create a Bridge Component for communication between their web app and native mobile app.

## Context

- Component name: $ARGUMENTS[0] (e.g., "button", "menu", "form")
- Platform: $ARGUMENTS[1] (ios, android, or both)
- Feature description: $ARGUMENTS[2] (what native feature to expose)

## Bridge Component Architecture

A Bridge Component consists of two parts:

1. **Web side** (Stimulus controller) - sends messages to native
2. **Native side** (iOS: Swift, Android: Kotlin) - receives messages and executes native code

## Your Task

Create both web and native components:

### 1. Web Side (Stimulus Controller)

Create `app/javascript/controllers/${component_name}_bridge_controller.js`:

```javascript
import { BridgeComponent } from "@hotwired/hotwire-native-bridge"

export default class extends BridgeComponent {
  static component = "component-name"

  // Send message to native
  performAction() {
    this.send("actionName", { param: "value" }, (message) => {
      // Optional callback when native replies
      console.log("Native replied:", message.data)
    })
  }

  // Receive message from native
  receive(message) {
    if (message.event === "eventName") {
      // Handle native event
      console.log("Received from native:", message.data)
    }
  }
}
```

Register in `app/javascript/controllers/index.js`:
```javascript
import ComponentBridgeController from "./component_bridge_controller"
application.register("component-bridge", ComponentBridgeController)
```

### 2. iOS Side (Swift)

Create `ios/Components/${ComponentName}Component.swift`:

```swift
import HotwireNative
import UIKit

final class ComponentNameComponent: BridgeComponent {
    override class var name: String { "component-name" }

    // Receive message from web
    override func onReceive(message: Message) {
        guard let event = message.event else { return }

        switch event {
        case "actionName":
            let param = message.data["param"] as? String
            performNativeAction(param: param)

            // Reply to web
            reply(to: message, with: ["result": "success"])

        default:
            break
        }
    }

    private func performNativeAction(param: String?) {
        // Native functionality here (camera, haptics, etc.)
        let haptic = UIImpactFeedbackGenerator(style: .medium)
        haptic.impactOccurred()
    }

    // Send message to web (unsolicited)
    func sendToWeb() {
        send(event: "eventName", data: ["info": "from native"])
    }
}
```

Register in your app delegate or scene delegate:
```swift
import HotwireNative

BridgeComponent.register(ComponentNameComponent.self)
```

### 3. Android Side (Kotlin)

Create `android/app/src/main/java/components/${ComponentName}Component.kt`:

```kotlin
import dev.hotwire.core.bridge.BridgeComponent
import dev.hotwire.core.bridge.Message

class ComponentNameComponent(
    name: String,
    private val delegate: BridgeDelegate<ComponentNameDestination>
) : BridgeComponent<ComponentNameDestination>(name, delegate) {

    // Receive message from web
    override fun onReceive(message: Message) {
        when (message.event) {
            "actionName" -> {
                val param = message.data?.get("param") as? String
                performNativeAction(param)

                // Reply to web
                replyTo(message, mapOf("result" to "success"))
            }
        }
    }

    private fun performNativeAction(param: String?) {
        // Native functionality here
        delegate.destination?.performHapticFeedback()
    }

    // Send message to web (unsolicited)
    fun sendToWeb() {
        send("eventName", mapOf("info" to "from native"))
    }

    companion object {
        const val NAME = "component-name"
    }
}
```

Register in `MainActivity.kt`:
```kotlin
import dev.hotwire.core.bridge.BridgeComponentFactory

private val bridgeComponentFactories = listOf(
    BridgeComponentFactory(
        ComponentNameComponent.NAME,
        ::ComponentNameComponent
    )
)
```

## Common Bridge Component Patterns

### 1. Action Button (Haptic Feedback)
- Web: Button click triggers haptic
- Native: Executes haptic feedback

### 2. Camera/Photo Picker
- Web: Button to take photo
- Native: Opens camera, returns image data

### 3. Native Menu
- Web: Displays menu trigger
- Native: Shows native action sheet

### 4. Form Submit with Biometrics
- Web: Form with secure submit button
- Native: Validates with Face ID/Fingerprint

### 5. Location Services
- Web: Map component
- Native: Provides current location

## Best Practices

1. **Name consistently**: Use same component name across web and native
2. **Handle errors gracefully**: Always validate message data
3. **Use callbacks**: For async operations (camera, location)
4. **Keep it simple**: One component = one feature
5. **Document messages**: Comment what each message event does

## After Creating Bridge

Explain to the user:
1. How to use the bridge component in their HTML
2. How to test it (web simulator vs native)
3. What messages are available
4. How to extend it with more features

## Example Usage in HTML

```html
<div data-controller="component-bridge">
  <button data-action="component-bridge#performAction">
    Trigger Native Action
  </button>
</div>
```
