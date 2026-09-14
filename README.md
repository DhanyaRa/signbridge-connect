# SignBridge Connect

## AI-Powered Two-Way Sign Language Communication

**SignBridge Connect** is an accessibility-focused application designed to help bridge communication between sign-language users and people who may not understand sign language.
The project explores two-way communication through **sign, speech, and text**, combining camera-based interaction with an accessible and user-friendly interface.

---

## ✨ Key Features

- 📷 **Camera-Based Sign Interaction** — Supports camera-driven sign language interaction.
- 🔄 **Two-Way Communication** — Explores Sign → Text/Speech and Speech/Text → Sign communication.
- 💬 **Chat Interface** — Provides a communication space for text and supported communication modes.
- 📚 **Learn Section** — Helps users explore commonly used sign-language vocabulary.
- 🚨 **Emergency Support** — Provides quick access to emergency communication options.
- ⚙️ **Accessibility Settings** — Includes user preferences designed around an accessible experience.
- 🟢 **Visual Feedback** — Provides visual feedback during camera interaction.

---

## 🔄 How It Works

```
             USER INPUT
                 │
        ┌────────┴────────┐
        │                 │
      Camera          Speech / Text
        │                 │
        ▼                 ▼
 Sign Recognition    Text / Speech
        │              Processing
        └────────┬────────┘
                 │
                 ▼
          COMMUNICATION
          │      │      │
          ▼      ▼      ▼
        Text   Speech   Sign
```

The application is designed around two primary communication directions:
**Sign → Text / Speech**
Camera-based interaction can be used to recognize supported signs and communicate their meaning through text or speech.
**Speech / Text → Sign**
The reverse communication flow explores how spoken or written communication can be represented in a form that supports sign-language users.

---

## 📱 Application Sections

### Home

Provides the main entry point to the application's communication and accessibility features.

### Camera

Provides the camera-based interaction experience for supported sign recognition and visual feedback.

### Chat

Provides a communication interface for interacting through text and supported communication modes.

### Learn

Provides an interactive learning space for exploring commonly used sign-language vocabulary.

### Emergency

Provides quick access to emergency communication options when assistance may be required.

### Settings

Provides application preferences and accessibility-related configuration options.

---

## 🛠️ Technology Stack

| AreaTechnologies          |                         |
| ------------------------- | ----------------------- |
| Frontend                  | React, TypeScript, Vite |
| UI                        | Tailwind CSS            |
| Computer Vision           | MediaPipe               |
| Backend / AI              | Python-based components |
| Authentication & Services | Firebase                |
| Development               | Git & GitHub            |

> **Showcase repository:** This public repository intentionally contains presentation material and selected screenshots. Source code, backend implementation, AI resources, datasets, models, and development assets are not included.

---

## 🎯 Project Highlights

### Two-Way Accessibility

SignBridge Connect is designed around communication in both directions rather than treating sign-language recognition as a one-way conversion system.

### Camera-Based Interaction

The project explores camera-based recognition to make communication more natural and interactive.

### Learning Support

The Learn section complements the communication features by providing a way to explore sign-language vocabulary.

### Emergency Communication

An emergency-focused section provides a dedicated pathway for quickly accessing important communication options.

### Accessibility-Focused Design

The interface is designed with simplicity, visual feedback, and ease of interaction in mind.

---

## 📸 Screenshots

### Home
<img width="1600" height="757" alt="home" src="https://github.com/user-attachments/assets/186bc8d3-c439-4f5f-9ffa-a4b8ea4841cd" />

### Camera
<img width="1600" height="777" alt="camera" src="https://github.com/user-attachments/assets/70750c3e-fa73-4e95-aad1-2c04b58a73da" />

### Chat
<img width="1600" height="763" alt="chat" src="https://github.com/user-attachments/assets/1dfbf230-d512-4bbe-93a2-d2e2eccb2ce1" />

### Learn
<img width="1600" height="760" alt="learn" src="https://github.com/user-attachments/assets/75cb96a0-89ef-4104-97c8-56cadb806a00" />

### Emergency
<img width="1600" height="590" alt="emergency" src="https://github.com/user-attachments/assets/3ee15f6c-8bad-4a8d-8f64-24b279c5687a" />

---

## 🏗️ High-Level Architecture

```
┌───────────────────────────────┐
│       SignBridge Connect      │
│          User Interface       │
└───────────────┬───────────────┘
                │
       ┌────────┴─────────┐
       │                  │
       ▼                  ▼
 Camera Interaction   Speech / Text
       │                  │
       ▼                  ▼
 Sign Recognition     Processing
       │                  │
       └────────┬─────────┘
                │
                ▼
       Communication Layer
                │
        ┌───────┼────────┐
        ▼       ▼        ▼
       Text   Speech    Sign
```

This diagram represents the **conceptual workflow** of the application rather than its implementation details.

---

## 📌 Project Status

SignBridge Connect is presented here as a **portfolio and project showcase**.
The public repository intentionally contains presentation material and selected screenshots rather than the complete development implementation.
