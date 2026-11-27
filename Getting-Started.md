# Getting Started

Follow these steps to set up Macbear 3D in your Flutter environment.

## 📋 Prerequisites

- **Flutter SDK**: Recent version of Flutter (Dart 3.x compatible).
- **ANGLE Support**: The engine uses `flutter_angle` for OpenGL ES 3.0 support.

## ⚙️ Installation

1. **Add Dependencies**:
   Ensure your `pubspec.yaml` includes the core engine and necessary physics/math libraries:
   ```yaml
   dependencies:
     macbear_3d: ^0.14.0
   ```

2. **Fetch Packages**:
   ```bash
   flutter pub get
   ```

## 🛠 Shader Generation

Macbear 3D uses a custom Build Runner to bridge GLSL shaders and Dart code. This is required for uniforms and attributes to work correctly.

Run the following command to generate the necessary shader bridge code:
```bash
dart run build_runner build --delete-conflicting-outputs
```

## 🚀 Running Your First Example

The repository includes a variety of examples in `example/lib`. To see the full capabilities of the engine, run the `main_all.dart` demo:

```bash
flutter run example/lib/main_all.dart
```

## 📝 Logging & Debugging (`M3Log`)

Macbear 3D includes a structured console logger `M3Log` (new in version `0.9.3`) to help with scene debugging:
- **ANSI Colors**: Logs are outputted with distinct colors for each log level.
- **kDebugMode-Only**: Logs are automatically compiled out/silenced in release mode.

```dart
M3Log.d('MyTag', 'Debug message');   // Cyan
M3Log.i('MyTag', 'Info message');    // Green
M3Log.w('MyTag', 'Warning');         // Yellow
M3Log.e('MyTag', 'Error message');   // Bold Red
M3Log.s('MyTag', 'System info');     // White
M3Log.h('MyTag', 'Highlight');       // Yellow Highlight Background
```

##  Platform Specifics

### iOS & macOS
Ensure your entitlements are configured for network access if loading models from URLs:
- Enable `com.apple.security.network.client`.

### Android
Check that your `minSdkVersion` is compatible with `flutter_angle` (typically 21 or higher).

---
[[Home]] | [[Core Architecture]]
