# Getting Started

Follow these steps to set up Macbear 3D in your Flutter environment.

## 📋 Prerequisites

- **Flutter SDK**: Ensure you have a recent version of Flutter installed.
- **Dart SDK**: Compatible with Dart 3.x.
- **ANGLE Support**: The engine uses `flutter_angle` which relies on ANGLE for OpenGL ES 2.0 support.

## ⚙️ Installation

1. **Add Dependencies**:
   Add the following to your `pubspec.yaml` (or ensure they are present):
   ```yaml
   dependencies:
     macbear_3d: ^0.7.2
   ```

2. **Fetch Packages**:
   ```bash
   flutter pub get
   ```

## 🛠 Shader Generation

Macbear 3D uses a custom Build Runner to bridge GLSL shaders and Dart code. This enables seamless management of shader uniforms and attributes.

Run the following command to generate the necessary shader bridge code:
```bash
dart run build_runner build --delete-conflicting-outputs
```

## 🚀 Running Your First Example

The repository includes a variety of examples in `example/lib`. To see the full capabilities of the engine, run the `main_all.dart` demo:

```bash
flutter run example/lib/main_all.dart
```

##  Platform Specifics

### iOS & macOS
Ensure your entitlements are configured for network access if you plan to load models from URLs:
- Enable `com.apple.security.network.client`.

---
[[Home]] | [[Core Architecture]]
