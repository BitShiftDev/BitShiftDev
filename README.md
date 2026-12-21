<img src="./bitshiftdev-header.svg" alt="BitShiftDev" width="100%">

<h3 align="center">Shifting bits, shipping code.</h3>

<p align="center">
  <a href="https://github.com/BitShiftDev?tab=repositories"><img alt="Repositories" src="https://img.shields.io/badge/Repositories-browse-58a6ff?style=for-the-badge&logo=github&logoColor=white&labelColor=0d1117"></a>
  <a href="https://github.com/BitShiftDev?tab=followers"><img alt="Followers" src="https://img.shields.io/github/followers/BitShiftDev?style=for-the-badge&logo=github&logoColor=white&color=a371f7&labelColor=0d1117"></a>
  <img alt="Profile views" src="https://komarev.com/ghpvc/?username=BitShiftDev&style=for-the-badge&color=58a6ff&labelColor=0d1117&label=Profile+views">
</p>

---

## 👋 About me

Hi, I'm **Timo Mielek** (aka **BitShiftDev**), a software developer in a dual study programme in **Business Informatics** (*Wirtschaftsinformatik*). I like understanding how things work from the lowest level up, and building clean, practical software on top of that knowledge.

```ts
const bitShiftDev = {
  mainLanguages: ["Java", "TypeScript", "JavaScript", "Rust"],
  frameworks:    ["Angular", "Jakarta EE", "Tauri", "Electron"],
  focus:         ["developer tooling", "desktop apps", "clean code"],
  workingStyle:  "small commits, readable code, tests where they matter",
  funFact:       1 << 5, // 32, one shift away from a good idea
};
```

- ☕ Java is my home turf: tooling, desktop apps and build infrastructure
- 🅰️ Angular, TypeScript and JavaScript for everything that runs in a browser or on the desktop
- 🦀 Rust and Tauri for fast, native desktop apps
- 🔭 Currently working on [**Maven Detective**](https://github.com/BitShiftDev/maven-detective), [**Mycel**](https://github.com/BitShiftDev/mycel) and [**Daylane**](https://github.com/BitShiftDev/daylane)
- 🤝 Open to feedback, ideas and collaboration

## 🛠️ Tech & tools

**Languages**

<p>
  <img alt="Java" src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="CSS3" src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white">
</p>

**Frameworks & build tools**

<p>
  <img alt="Angular" src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white">
  <img alt="Jakarta EE" src="https://img.shields.io/badge/Jakarta_EE-F9A03C?style=flat-square&logo=eclipseide&logoColor=white">
  <img alt="Tauri" src="https://img.shields.io/badge/Tauri_2-24C8DB?style=flat-square&logo=tauri&logoColor=white">
  <img alt="Electron" src="https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="Maven" src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white">
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white">
</p>

**Tools & platforms**

<p>
  <img alt="IntelliJ IDEA" src="https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellijidea&logoColor=white">
  <img alt="Git" src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white">
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black">
</p>

## 📊 GitHub stats

<p align="center">
  <img height="170" alt="GitHub stats" src="https://github-readme-stats.vercel.app/api?username=BitShiftDev&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=a371f7&text_color=c9d1d9">
  <img height="170" alt="Top languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=BitShiftDev&layout=compact&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d9">
</p>

## 📌 Featured projects

### 🕵️ [Maven Detective](https://github.com/BitShiftDev/maven-detective)

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![IntelliJ Plugin](https://img.shields.io/badge/IntelliJ_Plugin-000000?style=flat-square&logo=intellijidea&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
[![Latest release](https://img.shields.io/github/v/release/BitShiftDev/maven-detective?style=flat-square&label=release&color=7C8BFB)](https://github.com/BitShiftDev/maven-detective/releases)
[![JetBrains Marketplace](https://img.shields.io/jetbrains/plugin/v/36131?style=flat-square&label=Marketplace&logo=jetbrains&color=5EA1FE)](https://plugins.jetbrains.com/plugin/36131)

An IntelliJ IDEA plugin, Maven core extension and CLI that explains **why a Maven build failed**. It turns hundreds of log lines into one sentence of cause, the evidence behind it and a one-click fix, with every `pom.xml` change shown as a diff first.

- **What changed?** Every green build becomes the reference, so a failing build shows exactly what changed since: JDK, Maven, profiles, parent, plugins and dependencies
- **Dependency X-ray:** *Why this version?*, conflicts across modules, duplicate classes, dead exclusions, unused and undeclared dependencies, plus an upgrade simulator
- **Same brain everywhere:** a dependency-free Java 8 core gives the same diagnosis in the IDE, the terminal and CI, in English and German

Apache 2.0 licensed and available on the [JetBrains Marketplace](https://plugins.jetbrains.com/plugin/36131) (IntelliJ IDEA 2025.3+).

### 🍄 [Mycel](https://github.com/BitShiftDev/mycel)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Beta](https://img.shields.io/badge/status-beta_0.1.0--beta.1-a371f7?style=flat-square)

A free, open-source (MPL 2.0) desktop app for Markdown notes. It opens existing Obsidian vaults unchanged and runs community plugins through its own compatibility layer: 91 of the 100 most downloaded plugins pass the test. It offers a live-preview editor, graph view, canvas, bases, PDF, formulas and diagrams, and runs fully local without an account, cloud or even a network. The **public beta is out**: [download it](https://github.com/BitShiftDev/mycel/releases) for Windows, macOS and Linux.

### 📬 [Daylane](https://github.com/BitShiftDev/daylane)

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri_2-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Angular](https://img.shields.io/badge/Angular_22-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

A native desktop client for **Linux** that brings **mail, calendar and contacts** of a Microsoft 365 account into one fast, focused app. Free software under GPL-3.0-or-later.

- **Mail:** conversations, safe HTML view, drafts, attachments, local and server-side search
- **Calendar & contacts:** day, week and month view, invitations, recurring events, reminders, address suggestions while writing
- **Offline & encrypted:** synced data stays readable offline, changes wait in an outbox, and the local copy lives in an SQLCipher database
- **No own server, no telemetry:** Daylane only talks to Microsoft Entra ID and Microsoft Graph

Packages for `.deb`, `.rpm` and AppImage are on the [releases page](https://github.com/BitShiftDev/daylane/releases), each with checksums, SBOM and build provenance.

## 🚧 Coming soon

A project I'm currently building in private. It will go public once it's ready.

### 🖼️ SlideHTML

![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri_2-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)

A **presentation editor** for the desktop whose file format is a **single, self-contained HTML file**. Double-click the file and it opens as a slide deck in any browser, no software required. The editor reads the very same file back without losing anything, so presentations stay easy to share, archive and version with Git.

- **Editor:** slide sorter with live thumbnails, drag & drop, move/scale/rotate, text, shapes and images, speaker notes, autosave and PDF export
- **Player:** a tiny embedded runtime (~16 KB) with keyboard, touch and remote control, animations, transitions and a presenter view with notes and timer
- **Desktop app:** a Rust core (Tauri 2) with native file dialogs, safe saving and file associations on Windows, macOS and Linux

## 📫 Get in touch

- 🐙 GitHub: [@BitShiftDev](https://github.com/BitShiftDev)
- 💡 Found a bug or have an idea? Open an issue in the relevant repository.

---

<p align="center"><sub>Built with <code>&lt;&lt;</code> and ☕</sub></p>
