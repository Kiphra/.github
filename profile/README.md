<p align="center">
  <a href="https://kiphra.in">
    <img src="https://raw.githubusercontent.com/Kiphra/.github/main/profile/assets/kiphra-banner.png" alt="KIPHRA — Building Technology. Simplifying Tomorrow." width="100%" />
  </a>
</p>

<h1 align="center">KIPHRA Technologies</h1>

<p align="center">
  <strong>Building Technology. Simplifying Tomorrow.</strong><br />
  Independent technology studio publishing focused Google Play apps, privacy-first on-device AI &amp; PDF tools, and standalone <code>*.kiphra.in</code> web platforms.
</p>

<p align="center">
  <a href="https://kiphra.in"><img src="https://img.shields.io/badge/Website-kiphra.in-e54703?style=for-the-badge" alt="kiphra.in" /></a>
  <a href="https://play.google.com/store/apps/developer?id=KIPHRA&hl=en_IN"><img src="https://img.shields.io/badge/Google_Play-KIPHRA-034e45?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play Store" /></a>
  <a href="https://kiphra.in/products/"><img src="https://img.shields.io/badge/Directory-9_Products-052923?style=for-the-badge" alt="9 Ecosystem Products" /></a>
  <a href="https://kiphra.in/updates/"><img src="https://img.shields.io/badge/Dispatches-Updates_&_RSS-034e45?style=for-the-badge" alt="Updates and RSS" /></a>
  <a href="https://kiphra.in/.well-known/security.txt"><img src="https://img.shields.io/badge/Security-security.txt-e54703?style=for-the-badge" alt="Security Policy" /></a>
</p>

---

## How We Build

| Engineering Pillar | Focus |
| --- | --- |
| **On-Device AI & Native Engines** | Bare-metal local execution via `llama.cpp` (C++ Android NDK / JNI with dynamic ARM NEON, FP16, DotProd & i8mm dispatch), Google ML Kit OCR, and `PdfBox-Android`. |
| **Browser-Local Web & WASM** | Zero-upload client utilities built with Next.js, TypeScript, WebAssembly (`pdf-lib`, `FFmpeg`, `hash-wasm`), OPFS storage, and Serwist offline PWAs. |
| **Focused Everyday Mobile Apps** | Purpose-built Kotlin/Jetpack Compose and Flutter applications published on Google Play without account walls or dark patterns. |
| **Independent Subdomains (`*.kiphra.in`)** | [`kiphra.in`](https://kiphra.in) acts as a lightweight static parent directory while each product runs its own independent backend, storage, and release cycle. |

---

## Open-Source Repositories

| Repository | Description | Stack & License | Links |
| --- | --- | --- | --- |
| **[`Kiphra/K-PDF`](https://github.com/Kiphra/K-PDF)** | 100% on-device offline PDF editor, 4-point smart camera scanner, ML Kit OCR, booklet imposition & 128/256-bit encryption. | `Kotlin` · `Jetpack Compose` · `Apache-2.0` | [Google Play](https://play.google.com/store/apps/details?id=com.kiphra.kpdf) · [Docs](https://kiphra.github.io/K-PDF/) |
| **[`Kiphra/Locian`](https://github.com/Kiphra/Locian)** | 100% offline Android LLM app running quantized GGUF models (`Qwen 2.5`, `Llama 3.2`, `DeepSeek R1`, `Gemma`) locally via `llama.cpp`. | `Kotlin` · `C++ NDK / JNI` · `Apache-2.0 / MIT` | [Live Showcase](https://cipheraman.github.io/Locian/) · [Mirror](https://github.com/cipherAman/Locian) |
| **[`Kiphra/moviq-releases`](https://github.com/Kiphra/moviq-releases)** | Public APK binaries and official release distribution for Moviq on Android. | `Android Releases` | [Releases](https://github.com/Kiphra/moviq-releases/releases) |

---

## Product Ecosystem

Explore full specifications, benchmarks, and platform notes in the [KIPHRA Product Directory](https://kiphra.in/products/).

| Product | Domain | Category | Status | Platforms & Stack | Links |
| --- | --- | --- | --- | --- | --- |
| **JUT Connect** | `jutconnect.kiphra.in` | Education & Campus | `Live` | Android, Web · `Flutter`, `Next.js`, `MongoDB`, `Firebase` | [Website](https://jutconnect.kiphra.in) · [Google Play](https://play.google.com/store/apps/details?id=com.jut.connect.frontend) · [Details](https://kiphra.in/products/jut-connect/) |
| **ProDex** | `prodex.kiphra.in` | Productivity | `Live` | Android · `Flutter`, `Hive Local DB`, `Dart` | [Google Play](https://play.google.com/store/apps/details?id=com.kiphra.prodex) · [Details](https://kiphra.in/products/prodex/) |
| **K-PDF** | `k-pdf.kiphra.in` | Document Utilities | `Live` · `OSS` | Android · `Kotlin`, `Jetpack Compose`, `PdfBox`, `ML Kit OCR` | [Google Play](https://play.google.com/store/apps/details?id=com.kiphra.kpdf) · [GitHub](https://github.com/Kiphra/K-PDF) · [Details](https://kiphra.in/products/k-pdf/) |
| **SmaDict** | `smadict.kiphra.in` | Knowledge & Reference | `Live` | Android · `Kotlin`, `Offline SQLite` | [Google Play](https://play.google.com/store/apps/details?id=com.kiphra.smadict) · [Details](https://kiphra.in/products/smadict/) |
| **102Tools** | `102tools.kiphra.in` | Web Utilities | `Live` | Web PWA (Offline) · `Next.js`, `TypeScript`, `WebAssembly`, `OPFS` | [Launch App](https://102tools.kiphra.in) · [Details](https://kiphra.in/products/102tools/) |
| **Creatacial** | `creatacial.kiphra.in` | Creator & SaaS | `Beta` | Web SaaS · `Next.js 16`, `GraphQL`, `Prisma`, `Redis / BullMQ` | [Preview](https://creatacial.vercel.app) · [Details](https://kiphra.in/products/creatacial/) |
| **Locian** | `locian.kiphra.in` | On-Device AI | `Open Source` | Android · `Kotlin`, `Jetpack Compose`, `C++ NDK`, `llama.cpp` | [Showcase](https://cipheraman.github.io/Locian/) · [GitHub](https://github.com/Kiphra/Locian) · [Details](https://kiphra.in/products/locian/) |
| **MockNest** | `mocknest.kiphra.in` | Exam Prep & EdTech | `In Development` | Web, Android · `Next.js`, `Flutter`, `Prisma`, `KaTeX` | [Details](https://kiphra.in/products/mocknest/) |
| **DotPane** | `dotpane.kiphra.in` | Android Personalization | `Active` | Android · `Kotlin`, `Jetpack Compose` | [Details](https://kiphra.in/products/dotpane/) |

---

## Core Technology Stack

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/C%2B%2B_NDK_%2F_JNI-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++ NDK / JNI" />
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white" alt="WebAssembly" />
  <img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" alt="Prisma" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare" />
</p>

---

## Contributing & Security

1. **Explore public repositories** across [github.com/Kiphra](https://github.com/Kiphra) and [github.com/cipherAman](https://github.com/cipherAman).
2. **Verify locally** with Android Studio / Gradle (Kotlin & NDK projects), Flutter SDK (cross-platform mobile), or Node.js 22+ (Next.js web projects).
3. **Submit focused pull requests** with clean diffs and verification notes.
4. **Report security vulnerabilities privately** via [`security@kiphra.in`](mailto:security@kiphra.in) (see [`/.well-known/security.txt`](https://kiphra.in/.well-known/security.txt)) or GitHub Security Advisories rather than public issues.

---

## Connect

| Channel | Contact |
| --- | --- |
| **Website & Directory** | [kiphra.in](https://kiphra.in) · [Contact Portal](https://kiphra.in/contact/) |
| **Google Play Developer** | [KIPHRA on Google Play](https://play.google.com/store/apps/developer?id=KIPHRA&hl=en_IN) |
| **Corporate & Partnerships** | [`hello@kiphra.in`](mailto:hello@kiphra.in) · [`partnerships@kiphra.in`](mailto:partnerships@kiphra.in) |
| **App & Play Store Support** | [`kiphraofficial@gmail.com`](mailto:kiphraofficial@gmail.com) |
| **Founder / Maintainer** | [@cipherAman](https://github.com/cipherAman) |
