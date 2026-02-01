
# vAIdhya 

**vAIdhya** is an AI-powered Interaction Ecosystem designed to transform complex medical management into a radical, simplified experience for seniors and their caregivers. Built for **radical accessibility**, the app bridges the gap between high-tech AI verification and human-centric empathy.

---

## 🌟 The Vision

Most health apps are designed by young people, for young people. For an elderly user with declining vision, motor tremors, or cognitive fatigue, a standard interface isn't just difficult—it's dangerous. **vAIdhya** bridges this gap using a **Role-Based Adaptive UI**.

### 1. The Interaction Ecosystem

* **The Action Thread:** A unified, vertical daily feed that replaces complex dashboards with simple, timely cards.
* **Global Anchor Navigation:** Crucial tools (Home, Camera, History) are anchored in a fixed bottom bar to provide a "permanent mental map."
* **Guardian SOS:** A one-touch, high-contrast emergency system that alerts family and medical services simultaneously.

### 2. Smarter Health & Medication

* **Pill-Sight AI:** Visual verification where the app identifies medication via camera to ensure the right pill is taken (Built with CameraX).
* **Calm State Indicator:** A visual "all-clear" Progress Ring that reduces checking-anxiety once daily priorities are handled.
* **The History Vault:** A dedicated space for verified proof of care, moving completed tasks out of the active feed to reduce cognitive load.

---

## 🎨 Accessibility Standards (UX Deep Dive)

### High-Contrast Warmth

We utilized a palette designed for aging eyes:

* **Deep Navy (`#0A1128`):** Reduces glare and "haloing" common in users with astigmatism.
* **Butter Yellow (`#F7D08A`):** The last color frequency distinguished by the human eye with age—used for all "Hero" actions.

### Confirmation Friction

To protect users with motor tremors, we implemented **Swipe-to-Reveal** deletion. A simple swipe reveals the intent (SOS Red), but a second deliberate tap on the icon is required to confirm, preventing accidental data loss.

### Dynamic Scaling

Features a physical-style typography slider that allows users to scale the entire UI typography in real-time to accommodate Presbyopia.

---

## 🛠️ Technical Stack

* **Language:** Kotlin
* **Framework:** Jetpack Compose (Material 3)
* **Camera:** CameraX API for Pill-Sight AI verification
* **Lifecycle:** Lifecycle-aware components for safe Camera unbinding
* **Navigation:** State-driven conditional rendering (Navigation Switch)
* **Notifications:** AlarmManager & PendingIntents for medicine reminders

---

## 🚀 Getting Started

### Prerequisites

* Android Studio Ladybug or later.
* Android device/emulator running API 26 (Oreo) or higher.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/vAIdhya.git

```


2. Open the project in Android Studio.
3. Ensure the following permissions are granted on the device:
* `CAMERA` (for Pill-Sight AI)
* `POST_NOTIFICATIONS` (for reminders)
* `SCHEDULE_EXACT_ALARM` (for precise medication timing)



---

## 🔮 Future Scope

* **Auto-Refill Inventory:** Real-time tracking of pill counts with automatic pharmacy alerts.
* **Vibe Check:** Emoji-based emotional tracking to monitor mental wellness.
* **Temporary Handoff:** Granting contextual task access to visiting nurses for a limited time.

---
