# Copilot Instructions for AndroidUSBCamera

## Project Overview

AndroidUSBCamera is an Android library that enables USB camera (UVC) and USB audio (UAC) access on non-rooted Android devices. It's a Kotlin/Java project with C++ native components.

**Key Architecture:**
- **app**: Demo application showcasing library features
- **libausbc**: Core library containing:
  - Kotlin/Java wrapper for USB device access and camera control
  - JNI bindings connecting to native C++ code
  - Native modules: libuvc (USB video camera), libusb (USB communication), libjpeg-turbo (JPEG encoding/decoding), font rendering
- **linux**: Linux build infrastructure (CMake-based)

The project uses a **producer-consumer pattern** for media streams:
- `Source` interface: produces frames from USB cameras
- `Consumer` interface: consumes those frames
- `Frame` and `PushSource`/`PullSource`: abstractions for async frame handling

**Native Bridge:**
- JNI layers connect Kotlin APIs to C++ implementations
- CMake builds native libraries (see `libausbc/CMakeLists.txt`)
- Uses libuvc and libusb for hardware communication

## Build, Test, and Lint

### Prerequisites

Ensure you have:
- **Android Studio** with Android SDK and NDK **29.0.14206865** installed
- **CMake 3.31.6** (Android Studio can install this)
- **Gradle 8+** (bundled in project)

### Build Commands

```bash
# Full Android build (debug)
./gradlew assembleDebug

# Full Android build (release)
./gradlew assembleRelease

# Build only libausbc library
./gradlew :libausbc:build

# Build only demo app
./gradlew :app:build
```

### Test Commands

```bash
# Run all unit tests (JUnit 5)
./gradlew testDebugUnitTest

# Run only libausbc tests
./gradlew :libausbc:testDebugUnitTest

# Run only app tests
./gradlew :app:testDebugUnitTest

# Run a specific test class
./gradlew testDebugUnitTest --tests="*ClassName*"

# Run a specific test method
./gradlew testDebugUnitTest --tests="*ClassName.methodName*"
```

### Lint Commands

```bash
# Run lint checks
./gradlew lint

# Run lintDebug for detailed debug checks
./gradlew lintDebug

# Fix lint warnings automatically (where possible)
./gradlew lintFix
```

### Python Automation Script

The project includes build automation:

```bash
# Prepare build (chmod gradlew)
python3 workflow_build.py --prepare

# Build Android debug APK
python3 workflow_build.py --build

# Run tests
python3 workflow_build.py --test

# Full Linux build (CMake)
python3 linux/workflow_build.py --prepare --build --test
```

## Key Conventions

### Module Structure

- **Kotlin packages under `com.vsh.*`**: Main library code and utilities
- **JNI code under `src/main/jni/`**: Native C++ implementations
- **CMakeLists.txt**: Defines build rules for native modules; uses options like `BUILD_LIBUVC`, `BUILD_SOURCES_MODULE`, `BUILD_JNI_WRAPPERS`

### Dependencies

- **Version catalog** (`libs.versions.toml`): All dependency versions defined centrally
- **Gradle plugins**: Compose compiler, Android plugin, Kotlin plugin via version catalog
- **C++ Standard**: C++23 for C++ code, C99 for C code (CMakeLists.txt)
- **NDK versions**: Specified in `gradle.properties` via version catalog; ensure gradle.kts files reference catalog

### Media Source Pattern

The library implements a producer-consumer chain for frames:
1. `Source<OpenConfig, ProducingConfig>`: Produces frames (implements `start()`, `close()`, `attach(consumer)`)
2. `Consumer<T>`: Consumes frames (implements `onConsuming(frame)`, `onConsumingException(e)`, `onSourceClosed()`)
3. `Frame`: Wraps pixel data (supports MJPEG, YUV420, etc.)
4. Push/Pull variants: `PushSource` (async producer), `PullSource` (pull-on-demand producer), `PullToPushSource` (adapter)

**Key classes:**
- `UVCCamera2`: Main UVC camera source
- `SurfaceConsumer`: Consumes frames to Android Surface for rendering
- `JniConsumer`/`JniCallbackConsumer`: Bridges frames to native code

### C++ Code Organization

- **JNI wrapper module** (`UVCCamera/src`): Direct Java-to-C++ bridge
- **Sources module** (`modules/sources`): Frame production logic
- **Image module** (`modules/images`): JPEG/YUV encoding/decoding (uses TurboJPEG 3.1.1)
- **LibUSB/LibUVC**: Hardware communication layers
- **Font module**: Text rendering on video frames

### Testing

- **JUnit 5** (Jupiter): Unit test framework
- **Test files**: `src/test/java/` for unit tests
- **Mock JNI library loading**: `app/src/test/java/com/vsh/LoadJniLibrary.kt` provides test-only JNI stubs
- **Test naming**: `*Tests.kt` or `*Test.kt` conventions

### Android Configuration

- **Multi-ABI**: Builds for `armeabi-v7a`, `arm64-v8a`, `x86_64` (x86 in progress)
- **Permissions**: Requires `CAMERA` and USB permissions (Android 10+)
- **Compose**: UI uses Jetpack Compose with Material 3
- **Target SDK**: 34 (Android 14)

### Native Builds

- **CMake 3.31+** required; configured in `libausbc/CMakeLists.txt`
- **C++ flags**: NEON SIMD enabled, page-size aligned
- **Libjpeg-turbo**: Statically linked (3.1.1); provides JPEG en/decoding for performance
- **Linux builds**: Separate CMake setup in `linux/` directory (uses CTest for testing)

## Common Workflow

1. **New USB camera feature**: Extend `Source<>` interface in Kotlin, optionally add JNI calls to `UVCCamera/src`
2. **Frame processing**: Create a custom `Consumer<Frame>` or use `PushSource`/`PullSource` adapters
3. **Performance tuning**: Profile JPEG encoding with `JpegBenchmark.kt`; use Release builds for real performance testing
4. **Testing USB hardware**: Use `DevicesActivity.kt` or `TestUsbBulkActivity.kt` to verify USB device access

## Important Notes

- **Submodule**: Project includes `libuvc-git` submodule; ensure `git submodule update --init --recursive` is run after clone
- **Local build config**: Check `local.properties` for SDK/NDK paths (not committed)
- **Performance**: Release builds significantly outperform Debug builds (see COMPARE_JPEG.md for JPEG decoding benchmarks)
- **JNI debugging**: Enable logging in native code via `Timber.d()` on the Kotlin side; native logs via Android logcat
