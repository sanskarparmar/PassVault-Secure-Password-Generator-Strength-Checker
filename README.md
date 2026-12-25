# PassVault: Secure Password Generator & Strength Checker

A lightweight, privacy-first web app that generates strong random passwords and checks the strength of existing ones. Built with plain HTML, CSS, and JavaScript, with no frameworks and no backend. Passwords are processed in your browser and never sent to a server.

## Table of Contents

- [Features](#features)
- [Security Notes](#security-notes)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Limitations](#limitations)
- [Author](#author)

## Features

### Password Generator
- Adjustable length from 4 to 64 characters
- Uppercase, lowercase, number, and symbol options
- At least one character from every selected type
- Option to exclude similar characters (`i`, `l`, `1`, `L`, `o`, `0`, `O`)
- Option to exclude duplicate characters
- One-click copy to clipboard
- Live strength meter: Weak, Fair, Good, Strong

### Password Checker
- Checks for 8+ characters, uppercase, lowercase, number, and special character
- Suggests what to add
- Show/Hide toggle

### Interface
- Dark and light themes
- Responsive on desktop and mobile

## Security Notes

- Uses the Web Crypto API (`crypto.getRandomValues`) instead of `Math.random()`
- Uses rejection sampling to avoid modulo bias
- Uses a secure Fisher-Yates shuffle to randomize character positions
- Does not store or transmit passwords
- The only external resource is Google Fonts

## Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Structure |
| CSS3 | Styling and themes |
| JavaScript (ES6+) | App logic |
| Google Fonts | DM Sans and Outfit |

## Project Structure

```text
├── index.html
├── style.css
├── script.js
└── assets/
    └── purple-bg.jpg
```

## Getting Started

```bash
git clone [https://github.com/sanskarparmar/PassVault-Secure-Password-Generator-Strength-Checker.git](https://github.com/sanskarparmar/PassVault-Secure-Password-Generator-Strength-Checker.git)
cd PassVault-Secure-Password-Generator-Strength-Checker
```

Open `index.html` in your browser. No build step or installation is needed.

## Usage

### Generate a password
1. Set the length with the slider.
2. Select the character types.
3. Optionally enable the advanced exclusions.
4. Click **Generate Password**, then **Copy**.

### Check a password
Enter it in the **Password Checker** and follow the suggestions.

## Limitations

The checker is rule-based (length and character variety). It does not detect common passwords or dictionary words.

## Author

- **Sanskar Parmar**
- LinkedIn: [Sanskar Parmar](https://www.linkedin.com/in/sanskar-parmar-664b32336)
