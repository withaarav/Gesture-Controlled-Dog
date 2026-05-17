# 🐶 Gesture Controlled Dog

> Control a virtual dog using nothing but your hands — no keyboard, no mouse.

Built as an exploration of gesture-based human-computer interaction, this project maps real-time hand movements to in-game actions, letting you command a virtual dog through a vision pipeline.

---

## 🎯 What It Does

You move your hand → the dog responds. No clicks, no typing — just gestures.

The system captures hand input through a camera feed, identifies specific gesture patterns, and translates them into commands like movement, jumping, and interaction within the game environment.

---

## ✨ Features

- 🖐 Real-time hand gesture recognition
- 🎮 Gesture-to-action mapping (movement, jump, interact)
- 🔁 Responsive game loop with visual feedback
- 🧩 Modular gesture logic — easy to extend with new commands

---

## 🛠 Tech Stack

| Layer | Tool |
|---|---|
| Game environment | Scratch (MIT RAISE Playground) |
| Gesture pipeline | Camera input → pattern recognition |
| Future upgrade | Python + OpenCV + MediaPipe |

---

## 🚀 How to Run

1. Download `DOGGY.sb3` from this repo
2. Go to [playground.raise.mit.edu/create](https://playground.raise.mit.edu/create/)
3. Load the `.sb3` file
4. Allow camera access and start playing

---

## 🧠 What I Learned

- Handling inconsistencies in gesture detection under different lighting
- Managing latency in real-time input processing
- Designing clean mappings between physical gestures and digital actions
- The fundamentals of building gesture-based interfaces

---

## 🔮 What's Next

- [ ] Rebuild in Python with OpenCV and MediaPipe for better accuracy
- [ ] Improve detection under low-light and varied backgrounds
- [ ] Expand gesture vocabulary (sit, fetch, spin)
- [ ] Add machine learning for adaptive gesture recognition

---

## 📬 Contact

Made by [Aarav Porwal](https://github.com/withaarav) · with.aarav@gmail.com
