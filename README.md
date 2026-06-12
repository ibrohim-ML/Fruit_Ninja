# 🥷 Finger Ninja (Fruit Ninja Web Clone)

[Uzbekcha tavsif pastroqda / Uzbek description below](#uzbekcha-tavsif)

**Finger Ninja** is an interactive, browser-based Fruit Ninja clone that uses your computer's webcam and artificial intelligence to track your hand movements. You can slice fruits on the screen using just your index finger!

Built using **MediaPipe Hands** for real-time hand tracking and computer vision, running entirely in the browser without any backend.

---

## 🚀 Demo & Gameplay

* **Real-time hand tracking**: The game captures your webcam stream and detects the tip of your index finger.
* **Slice trail**: Slicing creates a beautiful glowing trail on the canvas, mimicking a ninja sword.
* **Dynamic Audio**: Sound effects are generated procedurally on the fly using the browser's Web Audio API (no external audio files needed).
* **Game mechanics**:
  * **Time Limit**: 60 seconds.
  * **Lives**: 10 hearts. Missing a fruit or hitting a bomb costs 1 life.
  * **Scoring**:
    * 🍎 Apple: +10 pts
    * 🍊 Orange: +10 pts
    * 🍌 Banana: +15 pts
    * 🍉 Watermelon: +20 pts
    * 🍍 Pineapple: +20 pts
    * 🍐 Pear: +15 pts
    * 💣 Bomb: -50 pts & costs 1 life

---

## 🛠️ Technologies Used

* **HTML5 Canvas**: For rendering the game elements, fruits, particles, trails, and index finger indicators.
* **JavaScript (ES6)**: Game loop, collision detection, and logic.
* **MediaPipe Hands**: For high-fidelity hand and finger tracking.
* **Web Audio API**: For synthetic retro sound effects.
* **Vanilla CSS**: Responsive design and neon-themed UI elements.

---

## 💻 How to Run Locally

1. Clone this repository (or download the files):
   ```bash
   git clone https://github.com/your-username/Fruit_Ninja.git
   ```
2. Navigate to the project directory:
   ```bash
   cd Fruit_Ninja
   ```
3. Open `index.html` in any modern web browser, or use a local server extension (like VS Code Live Server):
   ```bash
   # If you have python installed
   python3 -m http.server 8000
   ```
4. Allow webcam access when prompted, and start slicing!

---

## Uzbekcha Tavsif

**Finger Ninja** — bu kompyuteringiz veb-kamerasi va sun'iy intellekt yordamida qo'l harakatlaringizni kuzatib boruvchi interaktiv veb-o'yin (Fruit Ninja kloni). Ekrandagi mevalarni faqatgina ko'rsatkich barmog'ingiz harakati bilan kesishingiz mumkin!

Haqiqiy vaqt rejimida qo'lni aniqlash uchun **MediaPipe Hands** kutubxonasidan foydalanilgan. O'yin to'liq brauzerning o'zida ishlaydi.

### 🎮 O'yin Qoidalari
* **Vaqt cheklovi**: 60 soniya.
* **Sog'lik (Hayot)**: 10 ta yurakcha. Meva tushib ketsa yoki bomba kesilsa 1 tadan hayot kamayadi.
* **Ochkolar**:
  * 🍎 Olma: +10 ball
  * 🍊 Apelsin: +10 ball
  * 🍌 Banan: +15 ball
  * 🍉 Tarvuz: +20 ball
  * 🍍 Ananas: +20 ball
  * 🍐 Nok: +15 ball
  * 💣 Bomba: -50 ball va 1 ta hayot yo'qotiladi.

---

## 📂 Project Structure

```
Fruit_Ninja/
│
├── index.html       # Game markup, styles, and JavaScript logic
└── README.md        # Documentation
```

## 📝 License

Distributed under the MIT License. Feel free to use and modify!
