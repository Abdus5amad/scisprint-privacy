# Privacy Policy for SciSprint

**Effective Date / Last Updated:** December 30, 2026  
**Application:** SciSprint (`com.biosprint.app`)  
**Developer:** Abdus Samad — BootScreen Labs

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Developer Information](#2-developer-information)
3. [Information Collection](#3-information-collection)
4. [Local Device Storage](#4-local-device-storage)
5. [Offline AI / Science Tutor Processing](#5-offline-ai--science-tutor-processing)
6. [Microphone and Voice Input](#6-microphone-and-voice-input)
7. [Advertisements and Rewarded Ads](#7-advertisements-and-rewarded-ads)
8. [Google Play Billing and Pro Purchases](#8-google-play-billing-and-pro-purchases)
9. [Analytics and Crash Reporting](#9-analytics-and-crash-reporting)
10. [Third-Party Services and External Links](#10-third-party-services-and-external-links)
11. [Data Security](#11-data-security)
12. [Data Retention and Deletion](#12-data-retention-and-deletion)
13. [Children's Privacy](#13-childrens-privacy)
14. [User Privacy Rights](#14-user-privacy-rights)
15. [Policy Updates](#15-policy-updates)
16. [Contact Information](#16-contact-information)

---

## 1. Introduction

Welcome to **SciSprint**, an Android Class 10 Science learning application covering Biology, Chemistry, and Physics for CBSE (NCERT) and Bihar Board (BSEB) students. This Privacy Policy explains clearly and accurately how SciSprint handles information based on the actual features implemented in the application.

## 2. Developer Information

- **App Name:** SciSprint
- **Package Name:** `com.biosprint.app`
- **Developer:** Abdus Samad
- **Studio:** BootScreen Labs
- **Contact:** [Telegram (@Abdus70047)](https://t.me/Abdus70047)

## 3. Information Collection

SciSprint is designed as an **offline-first** educational application. We do **not** require account registration, login, phone number, email address, or personal profile submission to use the app.

The developer does **not** collect, sell, rent, or transmit your personal information, study history, quiz scores, bookmarks, or Tutor questions to developer-controlled servers.

## 4. Local Device Storage

All learning data created while you use SciSprint is stored **locally on your Android device** using local app storage (`SQLite` and `SharedPreferences`), including:

- Display name preference (defaults to `"Student"` and never uploaded)
- Selected language (English / Hindi), board (CBSE / BSEB), theme, and reading text size
- Daily study goals, reminder time preferences, and completed topic progress
- Flashcard mastery, bookmarks, mistake notebook, mock test history, and OMR practice attempts
- Offline Science Tutor chat history, recent questions, and bookmarked Tutor answers (stored in an isolated `scisprint_offline_tutor` preferences file)

## 5. Offline AI / Science Tutor Processing

The **SciSprint Science Tutor works 100% offline** with no internet connection required:

- **Gemini API** has been removed from the Android Tutor.
- **Cloudflare Worker** requests (`/api/tutor`) have been removed from the Android Tutor.
- **No external AI API** is used by the Tutor.
- All Class 10 **Biology, Chemistry, and Physics** knowledge (155 verified structured entries across 14 chapters) is bundled directly inside the app.
- Every question you type into the Science Tutor is normalized, matched, and formatted **locally on your device**.
- Tutor chat history, recent searches, and bookmarked Tutor answers stay strictly on your device.

## 6. Microphone and Voice Input

SciSprint declares the `RECORD_AUDIO` permission **solely** for optional voice input inside the Science Tutor:

- The microphone is activated **only** when you explicitly tap the microphone button.
- SciSprint does not record audio in the background or store raw audio recordings.
- Voice recognition uses Android's built-in system **`SpeechRecognizer`** service. Depending on your Android device and language settings, your device's configured speech provider (for example, Google Speech Services) may process audio locally or over the internet to convert speech to text.
- You can deny microphone permission at any time and continue using every Tutor feature by typing.

## 7. Advertisements and Rewarded Ads

The current build of SciSprint does **not** include any advertising SDKs, banner ads, interstitial ads, or rewarded video ads. If advertising is ever added in a future release, this Privacy Policy will be updated before those features go live.

## 8. Google Play Billing and Pro Purchases

The current build of SciSprint does **not** include Google Play Billing, in-app purchases, or paid Pro subscriptions. If optional paid features are introduced in a future version, purchases will be handled securely by Google Play Billing and this Privacy Policy will be updated accordingly.

## 9. Analytics and Crash Reporting

The current build of SciSprint does **not** integrate third-party analytics or crash-reporting SDKs (such as Firebase Analytics, Crashlytics, Sentry, Mixpanel, or Amplitude).

## 10. Third-Party Services and External Links

While the Science Tutor and core study library operate completely offline, SciSprint declares the standard `INTERNET` and `ACCESS_NETWORK_STATE` Android permissions. Certain optional interactions involve external services outside SciSprint's control:

- **System Speech Recognition** (only if you tap the microphone icon in the Tutor)
- **External Links** (open in your browser or external app **only** when you tap them):
  - Privacy Policy webpage (this document)
  - Developer contact on Telegram: `https://t.me/Abdus70047`
  - BootScreen Labs announcement channel: `https://t.me/BootScreenLabs`
  - Optional support page: `https://buymeacoffee.com/RahilAnwar`
- **Share Sheet:** When you choose to share notes, answers, or progress text, Android's system share menu sends the text only to the app you select.

## 11. Data Security

Because SciSprint stores your study progress and Tutor history locally on your device and sends no Tutor queries to remote servers, exposure of your learning data to external networks is minimized. Android's application sandbox protects local `SQLite` and `SharedPreferences` files from other apps on non-rooted devices. Note that `android:allowBackup="true"` is enabled in the app manifest, so your Android device's own backup settings may back up app data if you have device backups turned on.

## 12. Data Retention and Deletion

Your local data remains on your device for as long as you keep SciSprint installed or until you remove it. You can delete data at any time:

- **Delete Tutor Chat History:** Tap the trash/clear icon inside the Science Tutor screen.
- **Reset Study Progress:** Go to **Settings → Progress & Data → Reset learning progress**.
- **Clear Temporary Cache:** Go to **Settings → Offline & Storage → Clear temporary cache**.
- **Delete Everything:** Clear app storage from Android System Settings or uninstall SciSprint.

## 13. Children's Privacy

SciSprint is an educational study companion designed for Class 10 students. Because the app does not require accounts and does not collect personal data, track users, show ads, or send Tutor questions to remote servers, it minimizes privacy risks for younger learners. If a parent or guardian has any question about the app, please reach out via the contact link below.

## 14. User Privacy Rights

Since SciSprint does not store your personal data on external developer servers, you remain in direct control of your information on your device. You can inspect your progress in the app, export your study summary as plain text, reset your learning progress, clear Tutor history, revoke microphone permission in Android Settings, or uninstall the app at any time.

## 15. Policy Updates

We may update this Privacy Policy when new features, permissions, or third-party services are added to SciSprint. When changes are made, the **Last Updated** date at the top of this document will be revised and the updated version will be published at the same public URL.

## 16. Contact Information

If you have questions, feedback, or privacy concerns regarding SciSprint, please contact the developer directly:

- **Developer:** Abdus Samad (BootScreen Labs)
- **Telegram:** [https://t.me/Abdus70047](https://t.me/Abdus70047)
