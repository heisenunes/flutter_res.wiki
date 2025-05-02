# Selected Project: Flutter

![Flutter Logo](https://storage.googleapis.com/cms-storage-bucket/0dbfcc7a59cd1cf16282.png)

## Project Overview
Flutter is Google’s open-source UI toolkit for building natively compiled applications for mobile, web, desktop, and embedded devices from a single Dart codebase. It combines a fast, hardware-accelerated rendering engine (Skia & Impeller) with a rich widget library (Material & Cupertino) and a highly productive developer experience (hot reload, strong typing, and first-class IDE plugins).
- **Official site:** [flutter.dev](https://flutter.dev)  
- **GitHub repo:** [flutter/flutter](https://github.com/flutter/flutter)

## Context for Choosing

### How alive is the project?
- **Project inception:** First described in 2015 and released Alpha v0.0.6 on May 12, 2017.
- **Growth:** Since launch, the repo has grown to **170 k stars**, **28.4 k forks**, **3.5 k watchers**, **84 002 commits**, and **1 537 contributors**.
- **Pull request activity:** **241 open** and **60 633 closed** pull requests to date.
- **Issue activity:** **12 899 open** and **92 997 closed** issues to date.
- Active real-time community on Discord channels (#hackers-triage, #quality-assurance, #hackers-framework, etc.) and the flutter-announce mailing list.


### How important is it?
- **Enterprise & consumer adoption:**  
  - Used by Google for apps like Google Pay and Google Earth, and by Alibaba Xianyu (100 million+ users) and ByteDance.  
  - Powers thousands of production apps with over 500 million total installs across platforms.
- **Ecosystem breadth:**  
  - Hosts tens of thousands of packages and plugins on pub.dev with millions of monthly downloads.
- **Developer mindshare:**  
  - According to a Statista survey, Flutter holds 46 % usage among cross-platform mobile frameworks, well ahead of React Native’s 32 %, making it the #1 framework in that category.
  - Used by 9.4 % of professional developers in Stack Overflow’s 2024 survey.
- **Community commitment:**  
  - 1 537 contributors from 70+ organizations, with 84 002+ commits, ensure ongoing innovation and support.


### What is it suitable for?
- **True cross-platform native performance:** One Dart codebase compiles to ARM, x86, JavaScript and WebAssembly, targeting iOS, Android, web, desktop and embedded, with smooth 60–120 fps graphics powered by Skia/Impeller.  
- **Rich, customizable UIs & animations:** Pixel-perfect control over every pixel plus Material & Cupertino widgets enable bespoke, high-fidelity interfaces and fluid, physics-driven transitions.  
- **Rapid development & scalability:** Stateful hot reload and a comprehensive widget ecosystem slash prototyping and debug cycles, while built-in internationalization, accessibility, modular architecture and CI/CD support enterprise-scale rollouts.  
- **Extensive ecosystem & deep native integration:** Tens of thousands of packages on [pub.dev](https://pub.dev) and robust platform channels/FFI let you tap into native APIs (Bluetooth, sensors, payments, etc.) without reinventing the wheel.  

### Technologies involved

- **Languages:**  
  - Dart (≈ 75.5 %) – framework, tooling, apps.
  - C++ (≈ 16.4 %) – engine, embedder, rendering.
  - Java (≈ 2.7 %) & Objective-C/Objective-C++ (≈ 3.3 %) – platform-specific embedders, plugins.
  - C (≈ 0.6 %) – low-level engine glue.
  - Other (≈ 1.5 %) – build scripts, meta-languages.

- **Rendering engines:**  
  - **Skia** – primary 2D graphics engine.
  - **Impeller** – next-gen GPU-accelerated renderer.

- **Build & packaging:**  
  - **GN & Ninja** – engine build system.
  - **Gradle / Xcode** – mobile packaging.
  - **CMake / Make / msbuild** – desktop packaging.

- **Tooling & ecosystem:**  
  - `flutter` CLI & Dart SDK.
  - **Pub** package manager & `pub.dev` ecosystem.
  - **Dart DevTools**, Observatory, analyzer.
  - IDE plugins for VS Code, Android Studio, IntelliJ IDEA.

- **Testing frameworks:**  
  - **unit & widget tests** (`flutter_test`).
  - **integration tests** (`integration_test`, Flutter Driver).
  - **golden tests** for pixel-perfect UI validation.

- **Integration APIs:**  
  - **Platform channels** – bidirectional Dart ↔ native.
  - **FFI** – direct C/C++ library bindings.

- **CI/CD & quality:**  
  - **GitHub Actions**, Cirrus CI, and Google’s **Luci**.
  - **Codecov** coverage reports.
  - **SLSA-1** supply-chain security badges.


### Development vs. Maintenance

Flutter is in a **sustained evolution phase**, supported by a rigorous maintenance process:

- **Active Evolution**  
  - **Stable channel:** Updated every ~3 months (e.g., 3.29.0 on Feb 12 2025).
  - **Beta channel:** New builds on the first Wednesday each month, stabilized over two weeks.
  - **Dev/main branches:** Daily merges for rapid feature delivery (Material 3 default, Impeller engine, desktop/web support since Flutter 2 in Mar 2021). 
  - **Throughput:** 84 002 commits (~200/week) and 60 633 merged PRs since inception.
- **Rigorous Maintenance**  
  - **Issue resolution:** 92 997 closed issues and 60 633 merged PRs with active triage via GitHub & Discord.
  - **Quality Assurance:** Comprehensive unit, widget, integration, and golden tests, with docs synchronized for each release.
  - **Governance & Community:** 1 537 contributors from 70+ orgs under clear tree hygiene, code of conduct, and release policies.

The rapid, regular release cadence and high commit/PR velocity demonstrate continuous evolution, while mature issue triage, QA, and governance ensure stability for production use.

### Issue landscape

- **Volume & churn:** 12 892 open vs 92 988 closed issues (≈88 % closure rate)
- **Closure cadence:** On average ~1 604 issues closed per month (six-month rolling average) and ~1 314 per year (year-over-year).
- **Priority buckets (P0–P6):** Every issue is labeled by severity—from build-breaking P0s to “unlikely ever to be worked on” P6s—to guide triage and milestones.
- **Rigorous triage:** Active backlog grooming by the core team and volunteers (e.g., Nevercode) enforces “zero-bug-bounce” on unassigned issues and assigns domain labels (engine, framework, web, etc.).
- **First-timer friendly:** Dozens of issues tagged **good first issue** and hundreds tagged **help wanted**, ideal for newcomers.
- **Label diversity:** 461 distinct labels (covering platforms, components, priorities, and metadata) route issues to the right teams and workflows.

## Contribution Process & Communication
- **Onboarding:** Read the [contributor guide](https://github.com/flutter/flutter/blob/master/CONTRIBUTING.md) and join Discord (#hackers-triage, #quality-assurance, #hackers-framework).  
- **PR workflow:** Fork → feature branch → PR against `master` (CI passes + at least two LGTM reviews) → landing via LUCI.  
- **Code of Conduct:** Must abide by the Flutter [Code of Conduct](https://github.com/flutter/flutter/blob/master/CODE_OF_CONDUCT.md).
