<div align="center">

<img src=".github/logo.png" width="160" height="160" alt="Summora AI Logo">

# ✨ Summora AI

### Transform Content into Instant Insights

**An AI-powered Android application for summarizing YouTube videos, web articles, documents, and images using modern Large Language Models.**

> Built and customized as a portfolio project by **Rishabh Pandey**, focused on modern Android development, AI integration, and scalable application architecture.

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android\&logoColor=white)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.3-7F52FF?logo=kotlin\&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4)](https://developer.android.com/jetpack/compose)
[![License](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE.txt)

</div>

---

## 🚀 About The Project

**Summora AI** is a modern AI-powered Android application designed to help users quickly understand and extract insights from different types of content.

The application can process and summarize:

* 🎬 **YouTube Videos**
* 🌐 **Web Articles**
* 📄 **Documents**
* 🖼️ **Images using OCR**

Users can connect their preferred AI provider, select a model, customize summary length, and generate intelligent summaries from multiple content sources.

This project demonstrates modern Android development using **Kotlin, Jetpack Compose, MVVM principles, dependency injection, local storage, networking, and AI/LLM integration**.

---

## ✨ Features

### 🎬 YouTube Video Summarization

Extract transcripts or subtitles from supported videos and transform them into AI-generated summaries.

### 🌐 Article Summarization

Extract readable content from web articles and generate concise insights.

### 📄 Document Summarization

Process supported documents and text-based files to generate intelligent summaries.

### 🖼️ Image OCR

Extract text from images using OCR and generate AI-powered summaries.

### 🤖 Multiple AI Providers

Connect different Large Language Model providers using your own API key.

### 📏 Custom Summary Length

Generate summaries based on your preferred level of detail:

* Short
* Medium
* Long

### 🔊 Text-to-Speech

Listen to generated summaries directly inside the application.

### 📋 Share Sheet Integration

Share supported content from other Android applications directly to Summora AI.

### 📜 Summary History

Store, search, and manage previously generated summaries.

### 🌙 Modern Material 3 UI

A modern Android experience built with Jetpack Compose and Material 3 with dark mode support.

---
## 📱 Screenshots

<div align="center">

<img src=".github/screenshots/home.jpeg" width="30%" alt="Summora AI Home Screen"/>
<img src=".github/screenshots/history.jpeg" width="30%" alt="Summora AI History Screen"/>
<img src=".github/screenshots/settings.jpeg" width="30%" alt="Summora AI Settings Screen"/>

</div>

<div align="center">

|            🏠 Home            |         📜 History        |               ⚙️ Settings              |
| :---------------------------: | :-----------------------: | :------------------------------------: |
| Explore and summarize content | Access previous summaries | Configure AI providers and preferences |

</div>



> Screenshots represent the current implementation of Summora AI.

---

# 🛠️ Tech Stack

## 📱 Android Development

* **Kotlin**
* **Jetpack Compose**
* **Material 3**
* **Navigation Compose**
* **Kotlin Coroutines**
* **Flow**

## 🏗️ Architecture & Design

* **MVVM Architecture**
* **Repository Pattern**
* **Dependency Injection**
* **Separation of Concerns**
* **Scalable Application Structure**

## 💾 Data & Networking

* **Room Database**
* **Ktor**
* Local persistence
* API integration

## 🤖 AI & Content Processing

* **Koog Agents**
* Multiple LLM providers
* OCR support
* Text-to-Speech
* Transcript and content processing

## 📚 Key Libraries

| Library                | Purpose                            |
|------------------------|------------------------------------|
| **Jetpack Compose**    | Modern declarative UI              |
| **Hilt**               | Dependency Injection               |
| **Room**               | Local database and history storage |
| **Ktor**               | Networking                         |
| **Koog**               | AI and LLM integration             |
| **Coil**               | Image loading                      |
| **Navigation Compose** | Application navigation             |

---

# 🤖 Supported AI Providers

Summora AI follows a **Bring Your Own Key (BYOK)** approach.

| Provider         | Support |
|------------------|:-------:|
| OpenAI           |    ✅    |
| Google Gemini    |    ✅    |
| Anthropic Claude |    ✅    |
| DeepSeek         |    ✅    |
| Mistral AI       |    ✅    |
| Qwen             |    ✅    |
| OpenRouter       |    ✅    |
| Ollama           |    ✅    |

Users can configure their preferred provider, API key, and model directly within the application.

> 🔐 API keys should never be committed to version control.

---

# 🏗️ Project Architecture

Summora AI follows modern Android development practices with clear separation between application layers and responsibilities.

```text
📦 Summora-AI
│
├── 📂 app
│   │
│   ├── 📂 data
│   │   ├── 📂 local
│   │   ├── 📂 remote
│   │   └── 📂 repository
│   │
│   ├── 📂 domain
│   │   ├── 📂 model
│   │   ├── 📂 repository
│   │   └── 📂 usecase
│   │
│   ├── 📂 presentation
│   │   ├── 📂 screens
│   │   ├── 📂 components
│   │   └── 📂 viewmodel
│   │
│   └── 📂 di
│
├── 📂 .github
│   ├── 📂 screenshots
│   └── 📜 logo.png
│
├── 📜 README.md
└── 📜 LICENSE.txt
```

> The exact internal package structure may evolve as the application grows.

---

# ⚙️ Getting Started

## Prerequisites

Before building the project, make sure you have:

* Android Studio
* JDK compatible with the project configuration
* Android SDK
* Internet connection for Gradle dependencies

## Clone the Repository
git clone https://github.com/rishabhpandey139/Summora-AI.git
cd Summora-AI


## Open in Android Studio

1. Open **Android Studio**
2. Select **Open**
3. Choose the `Summora-AI` project folder
4. Allow Gradle to sync
5. Connect an Android device or start an emulator
6. Run the application

## Build from Command Line

For the available FOSS flavor:

```bash
./gradlew assembleFossDebug
```

The generated APK will be available inside:

```text
app/build/outputs/apk/
```

---

# 🔑 API Configuration

Summora AI supports a **Bring Your Own Key (BYOK)** workflow.

To configure an AI provider:

1. Open the application.
2. Navigate to the provider or settings section.
3. Select your preferred AI provider.
4. Enter your API key.
5. Choose a supported model.
6. Start generating summaries.

> ⚠️ Never upload API keys, secrets, or personal credentials to GitHub.

---

# 🧠 Engineering Highlights

This project demonstrates practical experience with:

* Modern Android development using **Kotlin**
* Declarative UI development using **Jetpack Compose**
* State management with **Coroutines and Flow**
* Dependency Injection using **Hilt**
* Local persistence using **Room**
* Networking using **Ktor**
* Navigation using **Navigation Compose**
* AI and **LLM integration**
* Multi-provider AI configuration
* OCR and text extraction
* Processing multiple content types
* Local summary history management
* Material 3 UI and dark mode support
* Scalable Android application architecture

---

# 🎯 Project Goals

Summora AI was customized and maintained as a portfolio project to explore and demonstrate:

* AI-powered Android applications
* Real-world LLM integration
* Modern Kotlin development
* Jetpack Compose UI development
* Local data persistence
* Dependency injection
* API and networking concepts
* Handling different content sources within a single application

---

# 🛣️ Future Improvements

* [ ] Improve offline capabilities
* [ ] Add more AI providers
* [ ] Add additional document formats
* [ ] Improve export
* [ ] Add more summary customization options
* [ ] Improve automated test coverage
* [ ] Improve accessibility support
* [ ] Add performance monitoring
* [ ] Enhance error handling and retry mechanisms

---

# 👨‍💻 Developer

### Rishabh Pandey

Android Developer focused on:

**Kotlin • Jetpack Compose • Android Architecture • APIs • AI/LLMs**

🔗 GitHub: [@rishabhpandey139](https://github.com/rishabhpandey139)

---

# 🙏 Credits & Open-Source Attribution

Summora AI is a customized portfolio implementation based on the open-source **SummaryYou** project created by **talosross**.

The original project provided the foundation for this implementation. This version has been customized, configured, and documented by **Rishabh Pandey** for learning and portfolio purposes.

### Original Project

[SummaryYou — talosross](https://github.com/talosross/SummaryYou)

### Additional Credits

* **NanoNova / SummaryExpressive**
* **Seal** — UI inspiration
* **Material Color Utilities**

All applicable original credits and licensing terms are preserved.

---

# 📄 License

This project is licensed under the **GNU General Public License v3.0**.

See [LICENSE.txt](LICENSE.txt) for more information.

---

<div align="center">

## ⭐ Transform Content into Instant Insights

### 👨‍💻 Developed & Customized by Rishabh Pandey

**Kotlin • Jetpack Compose • AI/LLMs • Modern Android Development**

If you find this project interesting, consider giving it a ⭐.

<br>

<a href="#-summora-ai">⬆ Back to Top</a>

</div>
