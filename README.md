# UXpected-Disaster

# 🚂 IRCTC-HELL: Tatkal Torture Portal

**Submission for UXpected Disaster (Worst-UI Hackathon)**

A deliberately frustrating, chaotic, and humorous railway ticket-booking simulator inspired by the peak-hour Tatkal booking experience. Every normal action is turned into an absurd mini-game—yet the app is engineered to **never lose user data** and **always guarantee a completed mock ticket**.

🔗 **Live Demo:** https://ayushichaudhary236.github.io/UXpected-Disaster/  
🎥 **Demo Video:** See `final_demo.mp4.mp4` in this repository.

---

## 🔥 Signature "Anti-UX" Features

* **Step 1 – Reverse-Order Train Search:** Rejects normal station spellings (`DELHI` → must type `IHLED`), paired with a dodging Search button (caps at 3 dodges for accessibility) and a 4-stage permission popup loop.
* **Step 2 – Hostile Seat Selection:** Disappearing seats on hover, magnetic dodging seats, first-click seat snatching by **Sharma Ji (👴)**, and permanent seat freezing (❄️) if you refuse to give up your seat to elders.
* **Step 3 – Chaotic Passenger Details:**
  * **Shuffling Alphabet Name Picker:** All 26 letters reshuffle after every single click.
  * **Shuffled Date & Month Grids:** Randomised 1–31 and 12-month selectors.
  * **Birth Year Drop (HTML5 Canvas Plinko):** Physics-driven pegboard game (1950–2026) with moving pegs, wind gusts, zero-stuck sub-stepped physics, and unlimited **Try Again** until you land on your real birth year.
* **Step 4 – Terms & Conditions:** Scroll-speed detector that resets you to the top if you read "too fast," followed by a fake legal interrogation loop.
* **Step 5 – Fictional Payment & Troll OTP Wheel:** Reshuffling PIN keypad + a visible `1234` slot-machine OTP wheel that deliberately lands on near-misses before letting you pass, plus a Fake 99%→98% loading bar.
* **Step 6 – Confirmation & Exports:** Instant offscreen `<canvas>` PNG downloads for both the **Mock Railway Ticket** and a telemetry-backed **Survival Certificate**.
* **Global Chaos & Chintu AI:** Non-repeating sarcastic help bot (**Chintu**), Layout Earthquakes, Fake Blue Screen (`RAILWAY_EMOTION_OVERFLOW`), Legacy Terminal Theme Betrayal, Web Audio 8-bit SFX (muted by default), and a **3-Minute Hackathon Demo Mode** (`Ctrl + Shift + D`).

---

## 🛠️ Tech Stack & Engineering Rules

* **Stack:** Single-file Vanilla HTML5, CSS3, JavaScript, HTML5 Canvas API, Web Audio API.
* **State Preservation:** All booking data and telemetry persist in `sessionStorage` across fake crashes, earthquakes, and refreshes.
* **Accessibility Safeguards:** All dodging controls cap at 3 attempts, keyboard/touch fallbacks are supported, shakes stay under 0.5s, and audio is muted by default.

---

## 🚀 How to Run Locally

1. Clone or download this repository.
2. Open `index.html` in any modern browser.
3. Press `Ctrl + Shift + D` (or click **Demo Mode** in the header) for quick presenter controls.

---

> **Disclaimer:** This is a purely fictional hackathon demonstration. It never collects real payment details, processes real transactions, or stores personal data beyond the browser session. The OTP and verification checks run strictly on the client side.
