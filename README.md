# Kanakku

<div align="center">
  <img src="Kanakku/Resources/Assets.xcassets/AppIcon.appiconset/finbox_app_icon_master.png" width="120" height="120" alt="Kanakku Logo" style="border-radius: 24px; margin-bottom: 16px; box-shadow: 0 4px 20px rgba(0,0,0,0.35);" />
  <h3>Expenses. Without effort.</h3>
  <p>An elegant, premium iOS application designed to automate personal and business expense tracking directly from your email inbox using intelligent parsing, secure local storage, and rich interactive dashboards.</p>

  [![Swift Version](https://img.shields.io/badge/Swift-6.0-orange.svg?style=flat-square&logo=swift)](https://swift.org)
  [![Platform](https://img.shields.io/badge/Platform-iOS%2026.2%2B%20%7C%20macOS%20%7C%20visionOS-blue.svg?style=flat-square)](https://developer.apple.com/ios/)
  [![Build Status](https://img.shields.io/badge/Build-Passing-green.svg?style=flat-square)](https://github.com/sreekanth-k-b/kanakku/actions)
  [![License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)
</div>

---

## 📱 Project Overview

**Kanakku** ("Account" or "Calculation" in Tamil) is a modern finance tracker that works in the background so you don't have to. Instead of tedious manual form inputs, Kanakku securely monitors your connected email inboxes (Gmail and Microsoft Outlook), parses invoice metadata using optimized local regex or remote intelligence models, and lists them as approved drafts in an interactive card interface.

Built with performance, privacy, and rich aesthetics in mind, Kanakku leverages SwiftData for efficient persistent storage, BackgroundTasks for low-overhead syncs, and custom-designed metal-like visual effects for an outstanding premium user experience.

---

## ✨ Features

- **📬 Zero-Effort Email Import**: Automatic background fetching of purchase invoices from Gmail and Outlook.
- **🔒 Privacy-First Storage**: OAuth 2.0 authorization tokens and sensitive financial records are safely stored locally using the iOS Keychain API and SwiftData.
- **🎨 Glassmorphism & Micro-animations**: Premium dark mode UI featuring responsive spring transitions, haptic-assisted gesture swipes, and beautiful skeletal loading screens.
- **⚙️ Background Synchronization**: Automated silent updates utilizing the native Apple `BackgroundTasks` framework.
- **📊 Interactive Financial Dashboard**: Track monthly spends, visualize categories, and export reports in standard PDF or CSV formats.
- **🩺 Embedded Diagnostics**: Live crash reports, diagnostics capture, and cold-start latency tracing built using Unified Logging (`os_log`).

---

## 🎨 Screens & User Experience

````carousel
### 1. Onboarding & OAuth Flow
- Smooth interactive page transitions introducing inbox automation.
- Native `ASWebAuthenticationSession` securely prompts for Gmail or Outlook access.
<!-- slide -->
### 2. Inbox Reconciliation View
- Pending invoices are presented as custom glass cards.
- Quick action gestures: swipe left to ignore, swipe right to approve instantly.
<!-- slide -->
### 3. Analytics Dashboard
- Breakdown of categorized expenses (Utilities, Subscriptions, dining, etc.).
- Deep-dive searching and custom filters.
````

*(Note: High-resolution screenshots of the UI mockup assets can be found in `Kanakku/Resources/Assets.xcassets`)*

---

## 🏗️ Architecture

Kanakku uses a highly decoupled **MVVM-C / MVI Architecture** built on top of SwiftData and SwiftUI.

```mermaid
graph TD
    subgraph UI Layer
        A[ContentView / SwiftUI] --> B[DashboardView]
        A --> C[InboxView]
        A --> D[OnboardingView]
    end

    subgraph Business Logic Layer
        B --> E[OnboardingStateMachine]
        C --> F[EmailImportViewModel]
        F --> G[OAuthManager]
        F --> H[EmailFetchService]
    end

    subgraph Data & Sync Layer
        H --> I[KeychainManager]
        H --> J[SyncQueueManager]
        J --> K[SwiftData ModelContext]
        K --> L[(Local SwiftData SQLite)]
    end

    subgraph Diagnostics Layer
        M[PerformanceTracker] -.-> A
        N[CrashReporter] -.-> A
    end
```

For a comprehensive explanation of our architecture, design patterns, and storage policies, see [ARCHITECTURE.md](Docs/ARCHITECTURE.md).

---

## 🛠️ Tech Stack

- **Frameworks**: SwiftUI, SwiftData, Combine
- **Security**: Keychain API, `ASWebAuthenticationSession` (OAuth 2.0)
- **Backgrounding**: Apple `BackgroundTasks` Framework
- **Diagnostics**: OSLog, Custom Traps (BSD UNIX Signals)
- **Testing**: Swift Testing (`Testing` library), XCTest

---

## 📋 Requirements

* **Xcode**: 16.0 or higher
* **Development SDK**: iOS 17.0+ / Swift 6.0+
* **Deployment Target**: iOS 26.2+ / macOS 14.0+ / visionOS 1.0+

---

## ⚙️ Installation & Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/sreekanth-k-b/kanakku.git
   cd kanakku
   ```

2. **Open the Xcode Project**:
   ```bash
   open Kanakku.xcodeproj
   ```

3. **Configure Targets**:
   Select your developmental scheme `Kanakku` and target an active iOS Simulator (e.g., iPhone 16) or local device.

For a detailed walkthrough on setting up OAuth clients and provisioning, check out [SETUP.md](Docs/SETUP.md).

---

## ✉️ Email Connection & OAuth Configuration

To activate automatic inbox synchronization, you must supply your own Google and Microsoft OAuth Credentials.

1. Open `Kanakku/Core/Config/ClientConfig.swift`
2. Update the credentials placeholders with your registered developer console IDs:

```swift
public struct ClientConfig: Sendable {
    // Replace these placeholder strings with your live registered Credentials
    public static let gmailClientId = "YOUR_GMAIL_CLIENT_ID"
    public static let outlookClientId = "YOUR_OUTLOOK_CLIENT_ID"
    ...
}
```

Detailed guides on registering client IDs on the Google Cloud Console and Azure Portal are provided in [EMAIL_IMPORT.md](Docs/EMAIL_IMPORT.md).

---

## 📁 Repository Directory Structure

```
kanakku/
├── Kanakku/                      # Primary Application target
│   ├── App/                      # App initializers (KanakkuApp, ContentView)
│   ├── Core/                     # Shared cross-cutting components (Theme, Haptics, Diagnostics, Config)
│   ├── Features/                 # Feature modules (Dashboard, Inbox, EmailImport, Paywall, Search, Settings)
│   ├── Domain/                   # Pure business models and domain representations
│   ├── Data/                     # Local data layer (Services, SwiftData, Sync Queue managers)
│   └── Resources/                # Media Assets and localized privacy configurations
├── KanakkuTests/                 # Swift Unit Tests suite
├── KanakkuUITests/               # Xcode UI Testing suites
├── Docs/                         # Engineering & setup documentations
├── LICENSE                       # MIT Open-Source License
├── SECURITY.md                   # Security reporting policies
└── README.md                     # Repository overview
```

---

## 🗺️ Roadmap

- [x] Refactor core modules into dedicated folders
- [x] Open-source codebase cleanup & `.gitignore` compliance
- [ ] Integration of multi-currency local conversion API
- [ ] Direct PDF attachment parser for raw receipts
- [ ] Widgets for instant homescreen spend analytics

Read more in [ROADMAP.md](Docs/ROADMAP.md).

---

## 🛡️ Privacy & Security

We maintain a strict **zero-data-sharing** policy. All parsing logic, token lifecycle transactions, and transaction database storage remain strictly inside the sandboxed environment of your iPhone. Kanakku never stores or forwards personal details to external analytical servers.

Review our safety strategies in [SECURITY.md](SECURITY.md).

---

## 🤝 Contributing

Contributions to Kanakku are highly welcomed! Please read our [SECURITY.md](SECURITY.md) guidelines before submitting a Pull Request.

---

## 📄 License

This project is licensed under the terms of the MIT License. See [LICENSE](LICENSE) for full details.
