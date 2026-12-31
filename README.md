# Health Routine (iOS / PWA — Overview)

An iOS adaptation (Progressive Web App) of **Health Routine**, originally developed as a native Android application (Kotlin & Jetpack Compose). Source code, build configuration, and sensitive components are maintained in a **private** repository due to access restrictions.

- **Purpose:** Combine personal sleep debt, autonomic recovery (resting heart rate / HRV), LDL-based fat profiling, and 82-day mid-term training/rest cycles into a single system that generates daily calorie, macro, meal, and workout plans.
- **Focus / Stack:** HTML5 / Vanilla JavaScript / CSS3 (PWA with offline Service Worker, LocalStorage + JSON backup), Open Food Facts API (barcode lookup), Gemini API (live analysis), and 4-language support (DE / EN / ES / TR). Built for core feature parity with the native Android (Kotlin, Jetpack Compose, Material 3) version.
- **Status:** Active

## Key Features
- **Dynamic Plan Engine:** Automatically adapts daily calories, macros, and meal recommendations based on sleep duration, 14-day sleep debt, LDL level, and active/rest block phase.
- **Multi-Horizon Cycle Tracking:** Long-term (quarterly), mid-term (82-day active/rest blocks), and short-term (weekly nutrition rules) tracking.
- **Meal & Barcode Logging:** Barcode lookup via Open Food Facts, favorite food quick-adds, and per-meal macro/sugar tracking.
- **Multilingual & Unit Support:** Deutsch, English, Español, and Türkçe UI with Metric / Imperial unit conversion.
- **Privacy-First Local Storage:** All data stays locally on the device, with full JSON export/import portability.

## Differences Between Android and iOS (PWA) Versions
| Feature | Android (Native) | iOS (PWA) |
| :--- | :--- | :--- |
| **Tech Stack** | Kotlin, Jetpack Compose, Material 3 | HTML5, Vanilla JS, Service Worker (PWA) |
| **Distribution** | APK / Direct device installation | Safari "Add to Home Screen" (no App Store required) |
| **Camera & Barcode** | Native camera for meal photos & live barcode scanning | Barcode number lookup via Open Food Facts API |
| **Storage & Sync** | Local Android storage + optional sync folder binding | Browser LocalStorage + JSON export/import |
| **System Integration** | Native Android lifecycle & system-level capabilities | Lightweight, instant cross-device browser access |
