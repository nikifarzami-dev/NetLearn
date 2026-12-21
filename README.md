<div align="center">

<img width="800" alt="Banner" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:2C5364&height=250&section=header&text=NetLearn&fontSize=70&fontAlignY=38&animation=twinkling&fontColor=7DF9FF&stroke=22D3EE&strokeWidth=2"/>

# 🌐 Computer Networks Learning App in Flutter

### *Watch the Lesson. Solve It Step by Step. Track Your Progress.*

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Platforms](https://img.shields.io/badge/Android%20%7C%20iOS-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#-setup)
[![UI](https://img.shields.io/badge/UI-Persian%20RTL-7C3AED?style=for-the-badge)](#-overview)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=for-the-badge)](#-contributing)

**Learn • Calculate • Verify • Progress**

[Features](#-features) • [Curriculum](#-curriculum) • [Architecture](#-architecture) • [Setup](#-setup) • [Contributing](#-contributing)

</div>

---

## 📖 Overview

**NetLearn** is a Persian-language **Flutter** app for a computer networking course. It puts video lessons, a course book reader, network calculators that show their work, and a learning analytics dashboard in one place.

<div align="center">

### 🎯 **Why NetLearn?**

| **Shows the Steps** | **All in One** | **Local Progress** | **Comfortable** |
|:---:|:---:|:---:|:---:|
| Subnetting, CRC and Hamming solved step by step | Lessons, book, tools and analytics | Progress is stored on the device, no account needed | Dark and light themes |

</div>

---

## ✨ Features

### 🎬 Video Lessons

- A structured list of **20 sessions**, played through an embedded **Aparat** player
- Completion status and watch time for every lesson
- Previous and next session navigation

### 🧮 Network Toolbox

| Tool | What it does |
|---|---|
| **Subnet Calculator** | Network ID, broadcast, wildcard, host range, IP class and binary view |
| **VLSM Calculator** | Allocates subnets from a list of host counts |
| **Network Address Solver** | Two methods: logical AND and block size |
| **Base Converter** | Decimal, binary, hex, octal and IP to binary |
| **Quick Reference** | OSI layers, common ports and private address ranges |

### 🛡️ Error Detection & Correction

- **CRC** codeword generation with the full Modulo-2 division
- **Hamming code** encoding
- Receiver-side checking of a received codeword for both methods

```mermaid
graph LR
    A[Data Bits] --> B{Method}
    B -->|CRC| C[Modulo-2 Division]
    B -->|Hamming| D[Parity Bits]
    C --> E[Codeword]
    D --> E
    E --> F[Receiver Check]
    F --> G[Result]
```

### 📊 Learning Analytics

- Course progress and topic mastery charts
- Learning streak, learning velocity and watch pattern insights
- Suggestions for what to study next

### 📚 Course Book

- Built-in PDF reader with page navigation and jump to page

---

## 🧬 Curriculum

| # | Topic | # | Topic |
|:-:|---|:-:|---|
| 1 | Introduction to Computer Networks | 11 | DNS |
| 2 | OSI Model | 12 | HTTP and HTTPS |
| 3 | TCP/IP | 13 | DHCP and ARP |
| 4 | IP Addressing and Subnetting | 14 | NAT and PAT |
| 5 | Physical Layer | 15 | Network Security |
| 6 | Data Link and Ethernet | 16 | Cryptography in Networks |
| 7 | Switching and VLAN | 17 | Wi-Fi |
| 8 | Routing | 18 | IPv6 |
| 9 | TCP | 19 | QoS and Traffic Management |
| 10 | UDP | 20 | SDN and the Future of Networks |

---

## 🏗️ Architecture

```mermaid
flowchart TD
    UI["Screens and Widgets"] --> PRV["AppProvider"]
    UI --> CALC["NetworkCalculator"]
    UI --> DATA["VideoDataService"]
    PRV --> ST["IStorageService"]
    PRV --> DATA
    ST --> HIVE["HiveStorageService"]
```

```text
lib/
├── main.dart
├── models/        lesson, progress and tool models
├── providers/     app state
├── screens/       app screens
├── services/      lesson data and storage
├── utils/         theme and network calculations
└── widgets/       lesson card and tool tabs
```

---

## 🧰 Tech Stack

| Area | Package |
|---|---|
| State management | `provider` |
| Storage | `hive_flutter`, `shared_preferences` |
| Video | `webview_flutter` |
| PDF | `pdfx` |
| Charts | `fl_chart`, `percent_indicator` |
| UI | `google_fonts`, `flutter_animate` |

---

## 🚀 Setup

```bash
git clone <repository-url>
cd <project-folder>
flutter pub get
flutter run
```

The course book is not included. To enable the reader, place your PDF here and make sure the asset is declared in `pubspec.yaml`:

```text
assets/book/network_book.pdf
```

An internet connection is required for video playback.

---

## 🐛 Troubleshooting

<details>
<summary><b>The book screen says the file was not found</b></summary>

Add `assets/book/network_book.pdf`, declare it in `pubspec.yaml`, then rebuild the app.

</details>

<details>
<summary><b>A video does not load</b></summary>

Check your internet connection and the lesson links in `lib/services/video_data_service.dart`.

</details>

---

## 🤝 Contributing

Contributions are welcome!

```bash
git checkout -b feature/your-feature-name
git commit -m "Add: description of your change"
git push origin feature/your-feature-name
```

Then open a Pull Request.

---

<div align="center">

<img width="800" alt="Footer" src="https://capsule-render.vercel.app/api?type=waving&color=0:2C5364,50:203A43,100:0F2027&height=200&section=footer&text=NetLearn&fontSize=50&fontAlignY=62&animation=twinkling&fontColor=7DF9FF&stroke=22D3EE&strokeWidth=2"/>

### ✨ **Built with ❤️ for networking students** ✨

[![GitHub](https://img.shields.io/badge/GitHub-nikifarzami--dev-181717?style=for-the-badge&logo=github)](https://github.com/nikifarzami-dev)

</div>
