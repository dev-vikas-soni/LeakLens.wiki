# 📖 LeakLens Official Documentation

Welcome to the **LeakLens** Wiki. LeakLens is a professional-grade memory management suite for Android Studio, designed to make leak detection proactive, automated, and effortless.

---

## 📑 Table of Contents
1. [Home: The Dual-Layer Strategy](#1-home-the-dual-layer-strategy)
2. [Installation & Setup](#2-installation--setup)
3. [Static Analysis Engine (UAST)](#3-static-analysis-engine-uast)
4. [Runtime Analysis (Shark)](#4-runtime-analysis-shark)
5. [AI Fix Assistant (Gemini)](#5-ai-fix-assistant-gemini)
6. [Team Collaboration (Baselines & Reports)](#6-team-collaboration-baselines--reports)
7. [Troubleshooting & FAQ](#7-troubleshooting--faq)

---

## 1. Home: The Dual-Layer Strategy
LeakLens operates on the philosophy that **Memory Management is a Design Problem**. To solve it, we use a two-pronged approach:

*   **The Static Layer**: Real-time code inspections that catch architectural mistakes (like static Activity references) as you write them.
*   **The Runtime Layer**: On-demand heap analysis using the **Shark Engine**, offloaded to your workstation to keep your app binary clean and your device performance high.

### Key Benefits
*   **SDK-Free**: Zero footprint on your production APK.
*   **IDE-Native**: Integrated directly into the Android Studio "New UI".
*   **Low Friction**: One-click capture, clickable traces, and automated quick-fixes.

---

## 2. Installation & Setup
### Requirements
*   **Android Studio**: Iguana (2023.2.1) or newer.
*   **JDK**: 17 or 21.
*   **Device**: Android API 26+ with USB Debugging enabled.

### Fast Track
1.  Search for `LeakLens` in the **JetBrains Marketplace**.
2.  Install and restart.
3.  Open the **LeakLens** tool window at the bottom-right of your IDE.
4.  Ensure `adb` is functional by running `adb devices` in your terminal.

---

## 3. Static Analysis Engine (UAST)
LeakLens uses the **Universal Abstract Syntax Tree (UAST)** to provide language-agnostic inspections for both Kotlin and Java.

### Built-in Detectors
| Inspection | Description |
| :--- | :--- |
| **Static Activity Reference** | Flags fields in `object`, `companion object`, or `static` contexts that hold Activity/Context references. |
| **Uncancelled Coroutines** | Detects `GlobalScope` usage within lifecycle-aware components. |
| **Anonymous Inner Classes** | Identifies `Runnable` or `Thread` implementations that implicitly capture the outer Activity. |
| **Context in Singleton** | Flags cases where an Activity Context is passed to a long-lived Singleton instance. |
| **Missing Cleanup** | Detects `Handler.postDelayed` or `SensorManager.register` calls missing a corresponding cleanup in `onDestroy`. |

### Gutter Icons
When an inspection triggers, a **🚫 (Critical)** or **⚠️ (Warning)** icon appears in the editor gutter. Clicking these provides a description and a **Quick Fix** suggestion (`Alt + Enter`).

---

## 4. Runtime Analysis (Shark)
LeakLens integrates the **Shark engine (v2.14)** to perform deep heap analysis without requiring the LeakCanary SDK in your app.

### The Pipeline
1.  **Capture**: LeakLens sends an `am dumpheap` command via ADB.
2.  **Pull**: The resulting `.hprof` is pulled to a temporary directory on your machine.
3.  **Analyze**: Shark scans the heap on your workstation, offloading CPU/RAM usage from the device.
4.  **Trace**: A high-fidelity reference chain is built and displayed in the **Trace Tree**.

### Live Memory Graph
Under the **Memory** tab, LeakLens provides a lite profiler showing:
*   **Java Heap**: Real-time usage of the Dalvik/ART heap.
*   **Native Heap**: Memory used by C++ components and bitmaps.
*   **Total PSS**: The actual physical memory footprint.

---

## 5. AI Fix Assistant (Gemini)
Framework-level leaks (e.g., `InputMethodManager` or `MediaRouter`) are often impossible to solve with static rules.

### How it Works
1.  Click **"Ask Gemini AI"** in the Leak Detail panel.
2.  LeakLens generates a structured **Markdown Prompt** containing the full reference chain and class context.
3.  **Anonymization**: By default, package names are stripped (e.g., `com.company.app.MainActivity` becomes `app.package.MainActivity`) to protect your IP.
4.  Paste the prompt into Android Studio's **Gemini Chat** for a step-by-step refactoring guide.

---

## 6. Team Collaboration (Baselines & Reports)
### VCS Baselines
Technical debt is a reality. To prevent "Noise Fatigue," use the **Baseline** feature.
*   Run an initial scan.
*   Click **"Save as Baseline"**.
*   Commit the generated `leak-baseline.json` to your repository.
*   **Result**: Future scans will hide these "known" leaks and only highlight new regressions.

### Exporting Reports
Generate industry-standard reports for audits or CI integration:
*   **HTML**: A visual, interactive dashboard.
*   **JSON**: Raw data for custom tooling.
*   **SARIF**: Compatible with GitHub Code Scanning and SonarQube.

---

## 7. Troubleshooting & FAQ
### Common Issues
*   **"No Device Connected"**: Ensure the device is debuggable and the IDE has focus on an Android project. LeakLens uses `AndroidSdkUtils` to resolve ADB paths.
*   **Analysis OOM**: If the IDE crashes while analyzing a 1GB heap dump, increase your IDE memory settings: `Help -> Change Memory Settings`.
*   **Gutter Icons Missing**: Ensure "Show Gutter Icons" is enabled in `Settings -> Tools -> LeakLens`.

### FAQ
**Q: Is my source code sent to any server?**  
A: No. All analysis is local. Only the specific leak trace is copied to your clipboard if you use the Gemini AI feature.

**Q: Does it support Jetpack Compose?**  
A: Yes. We have custom `ObjectInspectors` specifically for `RecomposeScopeImpl` to catch captured state leaks.

---

## 🛠️ Contributing
Interested in adding a new detector? Check out our [Contributing Guide](CONTRIBUTING.md).

---
*Wiki maintained by [Vikas Soni](https://github.com/dev-vikas-soni)*
