# PRODIGY_WD_02
Number Guessing Game
# 🎯 Number Guessing Game

A clean, interactive, command-line Number Guessing Game built in Python. The program generates a random number between 1 and 100, guides the user with real-time hints ("too high" or "too low"), tracks the number of attempts, and handles invalid inputs gracefully.

---

## 🚀 Features

- **Dynamic Feedback:** Instantly tells the user if their guess is too high or too low.
- **Robust Exception Handling:** Utilizes `try/except` blocks to catch non-integer inputs (like text or symbols), preventing application crashes and preserving game progress.
- **Score Tracking:** Counts and displays the exact number of attempts taken to find the correct number.
- **Infinite Game Loop:** Keeps the session active until the winning condition is reached.

---

## 🛠️ How It Works

The program structure reflects foundational software engineering practices:

1. **Randomization:** Uses Python's built-in `random.randint(1, 100)` to pick a secure, unpredictable target.
2. **Defensive Programming:** Implements input sanitation. Converting raw strings to integers via `int()` is safely wrapped inside a `ValueError` validation gate.
3. **Control Flow:** Operates on an optimized `while True` loop that continuously updates state variables until an exact equality match activates the `break` sequence.

---

## 💻 Prerequisites & Setup

Ensure you have **Python 3.x** installed on your system.

### Running the Game

1. Clone or download this repository.
2. Open your terminal or command prompt.
3. Navigate to the project directory and execute:
   ```bash
   python guessing_game.py
