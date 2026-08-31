<div align="center">
</div>
Fake Social Media Profile Detection & Reporting.


An Android-based cybersecurity application designed to detect potentially fake or impersonated social media profiles and help users report suspicious accounts.

Fake profiles and online impersonation are increasingly used for spam, scams, fraud, and distribution of inappropriate or illegal content. This project aims to provide a technology-driven approach for identifying suspicious social media profiles and assisting users and investigative agencies in taking appropriate action.

🚀 Features
🔎 Fake Profile Detection – Analyze social media profiles to identify potentially suspicious or fake accounts.
🛡️ Impersonation Detection – Help identify accounts that may be pretending to be legitimate individuals or organizations.
🚨 Suspicious Profile Reporting – Provide a mechanism to report detected suspicious profiles.
📷 Camera Integration – Supports camera-based functionality for profile/content analysis.
📍 Location Services – Location-aware functionality for relevant reporting and investigation workflows.
🔐 Secure Authentication – User authentication with Google/Firebase services.
☁️ Cloud Data Storage – Firebase Firestore integration for storing application data.
🤖 AI Integration – Firebase AI capabilities for intelligent analysis.
💾 Local Data Management – Room and DataStore for efficient local storage.

🛠️ Tech Stack:-->
Kotlin
Jetpack Compose
Android SDK
Material 3
Firebase
Firebase Authentication
Cloud Firestore
Firebase AI
Firebase App Check
Room Database
Retrofit + Moshi
Kotlin Coroutines
CameraX
Google Play Services Location
Jetpack Navigation Compose

The project uses modern Android tooling, including Kotlin 2.2.10, Jetpack Compose, Room, Retrofit, CameraX, Firebase, and related Android libraries.

🏗️ Project Goal

The goal of this project is to provide a cybersecurity-focused mobile solution for identifying and reporting fake social media profiles, helping reduce online impersonation, scams, spam, and other forms of social-media abuse.

🎯 Target Users
Social media users
Cybersecurity researchers
Crime investigation teams
Cybercrime departments
Organizations dealing with online impersonation and fraud

📱 Platform
Android Application

Built using Kotlin and Jetpack Compose with modern Android development practices.
This contains everything you need to run your app locally.


## Run Locally

**Prerequisites:**  [Android Studio](https://developer.android.com/studio)


1. Open Android Studio
2. Select **Open** and choose the directory containing this project
3. Allow Android Studio to fix any incompatibilities as it imports the project.
4. Create a file named `.env` in the project directory and set `GEMINI_API_KEY` in that file to your Gemini API key (see `.env.example` for an example)
5. Remove this line from the app's `build.gradle.kts` file: `signingConfig = signingConfigs.getByName("debugConfig")`
6. Run the app on an emulator or physical device
7. If you have already published your app in AI Studio, please [request upload key reset](https://support.google.com/googleplay/android-developer/answer/9842756#zippy=%2Crequest-an-upload-key-reset) in Google Play Console.
