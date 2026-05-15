# Contactless Hand Gesture YouTube Controller

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Latest-orange.svg)

## 📌 Overview
The **Gestures-Based YouTube Actions Recognition** system is a hands-free human-computer interaction tool built around a standard webcam. It detects and interprets hand gestures in real time and maps them to intuitive controls for YouTube, allowing users to interact with videos without touching their keyboard or mouse.

At its core, the system utilizes MediaPipe's pose estimation to extract 21 key points on the hand per frame. This forms the foundation for a highly responsive, rule-based gesture classification layer.

---

## 🚀 Key Features

* **6 Intuitive Gestures:** Maps specific hand poses to standard media controls:
  * ✋ **Open Palm:** Play / Pause
  * ✊ **Fist:** Mute / Unmute
  * ☝️ **Point Up:** Volume Up
  * 👇 **Point Down:** Volume Down
  * 👉 **Point Right:** Skip Forward (+10 Seconds)
  * 👈 **Point Left:** Rewind (-10 Seconds)
* **Rule-Based Classification:** Achieves high frame rates by analyzing geometric reasoning and finger extension states directly, removing the overhead of heavy machine learning inference.
* **On-Screen HUD:** Renders a clean overlay showing the detected gesture, the last accepted action, YouTube player state, and a cooldown progress bar to prevent accidental rapid-firing.
* **Real-Time Data Augmentation:** Applies lightweight ±3 pixel noise to landmark coordinates at
