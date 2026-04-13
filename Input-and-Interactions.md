# Input and Interactions

Macbear 3D provides a flexible system for handling user input across multiple platforms.

## 🖱 Touch and Mouse (`M3TouchManager`)

The `M3TouchManager` tracks pointer events and translates them into engine-specific touch points:
- **Multi-Touch Support**: Tracks multiple pointers simultaneously.
- **Pointer Status**: Identifies Down, Move, and Up states with precise local coordinates.
- **Scroll Handling**: Native support for scroll wheel / trackpad gestures.

## ⌨️ Keyboard (`M3KeyboardManager`)

The `M3KeyboardManager` provides high-level keyboard event handling:
- **Logical Key Mapping**: Works with Flutter's logical key definitions.
- **Action States**: Detects standard actions like Down, Up, and Repeat.

## 🕹 Input Controllers (`M3InputController`)

Input controllers are the bridge between raw input events and scene modifications. Developers can attach different controllers to the `M3Scene`.

### Standard Controllers:
- **`M3CameraOrbitController`**: The default controller for orbiting around an object or point (standard "CAD-style" or "Editor" camera).
- **`M3InputFPSController`**: First-person style movement using WASD and Mouse-look.
- **`M3InputWasdController`**: Standard WASD movement for entities or cameras.

### Custom Interactions
You can implement your own logic by overriding the input hooks in a custom controller:
```dart
class MyCustomController extends M3InputController {
  @override
  void onKeyDown(KeyEvent event) {
    // Handle specific key interactions
  }

  @override
  void onTouchMove(M3Touch touch) {
    // Implement custom drag behavior
  }
}
```

---
[[Physics and Animation]] | [[Home]]
