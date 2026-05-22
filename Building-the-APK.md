# Standalone APK Generation Guide

This guide walks you through the step-by-step procedure required to generate a standalone release APK for the `local_client`.

---

### 1: Run Environment Diagnostics
Open your terminal in the root directory of the `local_client` project and run the dependency check utility to catch environment mismatches early:
```bash
bun x expo-doctor
```
### 2: Generate the Native Android Project
If the diagnostics engine returns clean, execute the native prebuild compilation layer:
```bash
bun x expo prebuild
```
> ⚠️ **Troubleshooting:** If either of the first two steps fails, halt the process immediately and review the CLI terminal outputs. They contain specific error codes and reference paths to resolve configuration issues before proceeding.

### Step 3: Initialize Android Studio
Launch Android Studio and open the newly generated android folder located directly inside your workspace: local_client/android/. Allow the IDE to completely finish index-linking and resolving Gradle dependencies.

### Step 4: Execute the Release Compilation
Open your terminal, navigate into your native android folder, and invoke the wrapper script tool to assemble your production binaries:
```bash
cd android

# For Windows environments:
.\gradlew assembleRelease
```

> ⏱️ **Initial Build Overhead Notice:** The initial build process requires clean caching cycles and will take roughly **30 minutes** on average to compile as it downloads specific dependencies and compiles native assets. Subsequent delta builds leverage local build caches and will run significantly faster, taking only **1 to 5 minutes**.

### Step 5: Locating the Output Binary
Once the Gradle tool compiler completely finishes execution with a BUILD SUCCESSFUL string, you can retrieve your production-ready distribution package file at the following destination:
```bash
local_client/android/app/build/outputs/apk/release/app-release.apk
```