# PRODIGY_CS_04
A simple kelogger with python

# Educational Keylogger (Python)

 **DISCLAIMER**: This project is for **EDUCATIONAL PURPOSES ONLY**.
It is intended to demonstrate how keyboard input can be captured programmatically and is **not** meant for unauthorized surveillance or malicious use.

## 🔍 Overview

This project implements a basic keylogger in Python using the [`pynput`](https://pypi.org/project/pynput/) library. It captures keyboard input and logs each keystroke, along with timestamps, into a local text file (`keylog.txt`). Special keys such as `Space`, `Enter`, `Backspace`, and `Escape` are also recorded symbolically.

The keylogger was developed and tested **EXCLUSIVELY** on my **PERSONAL COMPUTER**, with **NO INTENT** to distribute or use it on any other device without explicit consent.

## ⚙️ Features

- Logs alphanumeric and special character keys.
- Recognizes and labels special keys (e.g., Space, Tab, Backspace).
- Includes timestamps for each keystroke.
- Stops logging upon pressing the `Esc` key.

## 🛠️ Requirements

- Python 3.x
- `pynput` library

Install dependencies using pip:
```bash
pip install pynput


