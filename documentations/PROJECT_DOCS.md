# Easy-Tools-Android-App

![Android Min SDK](https://img.shields.io/badge/minSdk-21-blue.svg)
![Target SDK](https://img.shields.io/badge/targetSdk-33-orange.svg)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Database%20%7C%20Messaging-yellow)

## Executive Summary
Easy Tools is a versatile, all-in-one Android application designed to boost everyday productivity. It consolidates multiple utilities into a single, cohesive user experience, featuring an AI chatbot, AI image generator, QR code scanner and generator, basic calculator, and scientific calculator. Powered by Firebase for backend user management and cloud storage, Easy Tools delivers a seamless mobile experience across devices.

---

## Key Features & Tech Stack Table

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **UI / Framework** | Android SDK (MinSdk 21, TargetSdk 33), Material Components | Provides native UI components, layouts, and Material Design styling |
| **Backend & Cloud** | Firebase Auth, Realtime Database, Cloud Storage, Messaging | Handles secure user authentication, data synchronization, and push notifications |
| **Network & APIs** | OkHttp, Volley, OpenAI API, Stable Diffusion API | Facilitates asynchronous HTTP requests for AI text and image generation |
| **Calculations** | Rhino Android (`rhino-android`) | Evaluates mathematical and scientific expressions dynamically |
| **QR Utilities** | ZXing Android Embedded (`zxing-android-embedded`) | Scans and generates QR codes via camera, gallery, or raw string input |

---

## System Architecture

The project follows a standard Android Activity-based architecture organized under `com.example.easytools`:

- **Activities:** 
  - `MainActivity`: Serves as the central navigation hub.
  - `ChatAIActivity`: Interfaces with OpenAI for interactive AI chat.
  - `AiImageActivity`: Utilizes Stable Diffusion APIs and `ImageAdapter` for generating and viewing AI art.
  - `CalculatorActivity` & `ScientificCalci`: Handle arithmetic and advanced mathematical operations via Mozilla Rhino.
  - `QrScannerActivity` / `QrGeneratorActivity`: Manage QR code creation and scanning.
  - `Login`, `ForgotActivity`, `ProfileActivity`, & `SettingsActivity`: Manage user sessions and account settings.
- **Utilities & Helpers:** 
  - `ImageGenerator`: Manages Volley requests to the Stable Diffusion API.
  - `google-services.json`: Configures Firebase project bindings.

---

## API Endpoints & External Integrations Reference Table

| Method | Route / Service | Description | Parameters / Auth |
| :--- | :--- | :--- | :--- |
| **POST** | `https://api.openai.com/v1/completions` | Generates text responses via OpenAI text-davinci-003 model | Body: `model`, `prompt`, `max_tokens`, `temperature`<br>Auth: Bearer Token (`Authorization` header) |
| **POST** | `https://stablediffusionapi.com/api/v3/text2img` | Generates AI images from text prompts | Body: `key`, `prompt`, `samples`, `width`, `height`<br>Auth: API Key parameter in JSON body |

---

## Local Setup & Environment Variables Guide

### Prerequisites
- Android Studio (Flamingo or newer recommended)
- Android SDK Build-Tools (Target SDK 33)
- Java Development Kit (JDK 8+)

### Installation Steps
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/skishore04/Easy-Tools-Android-App.git
   cd Easy-Tools-Android-App
   ```
2. **Configure Firebase:**
   - Place your valid `google-services.json` file inside the `app/` directory.
3. **Open in Android Studio:**
   - Open Android Studio and select **Open an Existing Project**, choosing the cloned root directory.
4. **Build and Run:**
   - Sync Gradle dependencies and run the app on an emulator or physical Android device (Min SDK 21+).

### Environment Configuration
API keys for OpenAI and Stable Diffusion are currently embedded within `ChatAIActivity.java` and `ImageGenerator.java`. For production deployments, ensure these keys are externalized into `local.properties` or `BuildConfig` variables.