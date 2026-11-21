# 📖 LeakLens Official Documentation

Welcome to the **LeakLens** Wiki. LeakLens is a professional-grade memory management suite for Android Studio, designed to make leak detection proactive, automated, and effortless through a powerful dual-layer architecture.

---

## 📑 Table of Contents
1. [Home: The Dual-Layer Strategy](#1-home-the-dual-layer-strategy)
2. [Installation & Setup](#2-installation--setup)
3. [Static Analysis Engine (UAST & Lifetime Engine)](#3-static-analysis-engine-uast--lifetime-engine)
4. [Runtime Analysis (Shark & Memory Monitoring)](#4-runtime-analysis-shark--memory-monitoring)
5. [AI Fix Assistant & Remediation](#5-ai-fix-assistant--remediation)
6. [Team Collaboration (Baselines, Reports & Deobfuscation)](#6-team-collaboration-baselines--reports--deobfuscation)
7. [Troubleshooting & FAQ](#7-troubleshooting--faq)
8. [Contributing](#8-contributing)

---

## 1. Home: The Dual-Layer Strategy
LeakLens operates on the philosophy that **Memory Management is a Design Problem**. To solve it, we use a two-pronged approach:

*   **The Static Layer**: Real-time code inspections and semantic lifetime analysis that catch architectural mistakes (like static Activity references or singleton context retention) as you write code.
*   **The Runtime Layer**: On-demand heap analysis using the **Shark Engine (v2.14)**, offloaded entirely to your workstation JVM via ADB to keep your app binary clean (zero runtime SDK footprint) and your device performance high.

### Key Benefits
*   **SDK-Free**: Zero footprint on your production APK.
*   **IDE-Native**: Integrated directly into Android Studio with a unified tool window, gutter markers, and batch analysis actions.
*   **Low Friction**: One-click heap capture, clickable retention traces, automated quick-fixes, R8 deobfuscation, and VCS baselines.

---

## 2. Installation & Setup
### Requirements
*   **Android Studio**: Iguana (2023.2.1) or newer (fully compatible with Koala, Ladybug, and newer branches).
*   **JDK**: 17 or 21.
*   **Device**: Android API 26+ with USB Debugging enabled.

### Fast Track
1.  Search for `LeakLens` in the **JetBrains Marketplace**.
2.  Install and restart Android Studio.
3.  Open the **LeakLens** tool window at the bottom of your IDE.
4.  Ensure `adb` is functional (resolved automatically via `local.properties`, `ANDROID_HOME`, or system PATH).

---

## 3. Static Analysis Engine (UAST & Lifetime Engine)
LeakLens uses the **Universal Abstract Syntax Tree (UAST)** combined with a **Semantic Lifetime Engine** to provide type-resolved, language-agnostic inspections for both Kotlin and Java.

### Built-in Inspections (12+ Rules)
| Inspection | Description |
| :--- | :--- |
| **Static Activity Reference** | Flags fields in `object`, `companion object`, or `static` contexts holding Activity/Context references. |
| **Uncancelled Coroutines** | Detects `GlobalScope` usage or unmanaged coroutine scopes within lifecycle-aware components. |
| **Anonymous Inner Classes** | Identifies `Runnable` or `Thread` implementations that implicitly capture the outer Activity. |
| **Context in Singleton** | Flags cases where an Activity Context or UI reference is passed to a long-lived Singleton instance (skipping `applicationContext` and Hilt `@ApplicationContext`). |
| **Missing Cleanup** | Detects `Handler.postDelayed`, `SensorManager.register`, or listeners missing corresponding cleanup in `onDestroy`, `onDestroyView`, or `onDetachedFromWindow`. |
| **ViewModel Scope Mismatches** | Identifies incorrect reference holding across ViewModel boundaries. |
| **Compose Context Captures** | Detects unsafe retention of UI contexts across Composition boundaries. |

### Gutter Markers & Quick Fixes
*   When an inspection triggers, a **🚫 (Critical)** or **⚠️ (Warning)** icon appears in the editor gutter.
*   Clicking these provides a description and an automated **Quick Fix** suggestion (`Alt + Enter`) that generates clean, compilable code with required imports and lifecycle cleanup overrides.
*   Supports `@Suppress("LeakLensInspection")` and `// noinspection LeakLensInspection`.
*   Run batch analyses across the Current File, Selected Files, or the Entire Project via the Analysis menu.

---

## 4. Runtime Analysis (Shark & Memory Monitoring)
LeakLens integrates the **Shark engine (v2.14)** to perform deep heap analysis without requiring the LeakCanary SDK in your target application.

### The Pipeline
1.  **Capture**: LeakLens sends an `am dumpheap` command via ADB and safely pulls the `.hprof` file from app-private storage (`run-as`).
2.  **Analyze**: Shark scans the heap on your workstation JVM, offloading CPU/RAM usage from the target device.
3.  **Trace**: A high-fidelity reference chain is built and displayed in the **Trace Tree**, supporting R8/ProGuard deobfuscation via `mapping.txt`.
4.  **Verify Fix**: Use the "Verify Fix" action to re-test applied fixes against fresh heap dumps.

### Live Memory Graph
Under the **Memory** tab, LeakLens provides a monitoring panel polling device memory stats (`dumpsys meminfo`) showing:
*   **Java Heap**: Real-time Dalvik/ART heap usage.
*   **Native Heap**: Memory used by C++ components and bitmaps.
*   **Total PSS**: Actual physical memory footprint.

---

## 5. AI Fix Assistant & Remediation
Framework-level leaks (e.g., `InputMethodManager` or `MediaRouter`) are often complex. LeakLens offers flexible AI integration options.

### Workflow Options
1.  **Local Clipboard Workflow ("Ask Gemini AI")**: Generates a structured Markdown Prompt containing the full reference chain, class context, and leak summary, copying it directly to your system clipboard for use with IDE AI chat or web models. Operates **entirely locally** with no network requests.
2.  **Direct API Integration (Opt-In)**: Directly query supported models (OpenAI `gpt-4o-mini` or Google Gemini `gemini-flash-latest`) with API keys securely stored in the IDE Password Safe.
3.  **Anonymization**: Built-in optional package name anonymization (e.g., `com.company.app.MainActivity` -> `app.package.MainActivity`) protects your proprietary codebase.

---

## 6. Team Collaboration (Baselines, Reports & Deobfuscation)
### VCS Baselines
Prevent "Noise Fatigue" by adopting baseline tracking:
*   Run an initial scan.
*   Click **"Save as Baseline"** to generate `leak-baseline.json`.
*   Commit `leak-baseline.json` to your version control repository.
*   **Result**: Future scans automatically hide known issues and highlight only new regressions.

### Exporting Reports
Generate industry-standard reports for CI/CD gates and audits:
*   **HTML**: Visual interactive dashboard.
*   **JSON**: Raw structured data.
*   **SARIF**: Compatible with GitHub Code Scanning, Qodana, and SonarQube.

### R8 / ProGuard Deobfuscation
Automatically parses build artifact `mapping.txt` files to translate obfuscated class, method, and field names into readable symbols in heap traces.

---

## 7. Troubleshooting & FAQ
### Common Issues
*   **"No Device Connected"**: Ensure the device is debuggable and ADB is active. LeakLens resolves paths via `local.properties`, `ANDROID_HOME`, and default SDK locations.
*   **Analysis Memory Warning**: If analyzing very large heap dumps (exceeding 80% of host JVM heap), LeakLens displays a memory warning notification. Increase your IDE memory settings if needed (`Help -> Change Memory Settings`).
*   **Gutter Icons Missing**: Ensure inspection gulls/icons are enabled in `Settings -> Tools -> LeakLens`.

### FAQ
**Q: Is my source code sent to any external server?**  
A: No. Static analysis and Shark heap parsing are 100% local. AI prompts are local clipboard-based by default; direct API integrations are strictly opt-in.

**Q: Does it support Jetpack Compose?**  
A: Yes. Custom inspection logic and `ObjectInspectors` handle Compose structures (such as `RecomposeScopeImpl`) to catch captured state leaks.

---

## 🛠️ Contributing
Interested in adding a new detector or contributing to LeakLens? Check out our [Contributing Guide](https://github.com/dev-vikas-soni/leak-lens/blob/main/CONTRIBUTING.md).

---
*Wiki maintained by [Vikas Soni](https://github.com/dev-vikas-soni)*