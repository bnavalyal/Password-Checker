# Password-Checker

A Python command-line utility that evaluates password complexity against baseline character-class rules and provides actionable feedback to help users create stronger passwords.

## Problem Statement
Weak, short, or predictable passwords remain a frequent security risk. Beginners learning authentication hygiene need a simple tool that checks basic password structure and explains what is missing.

## Evaluation Logic & Features
Implemented in `demo.py` using Python's built-in `re` module, the tool checks 5 criteria:
1. Minimum length (`>= 8` characters)
2. Presence of lowercase letters (`[a-z]`)
3. Presence of uppercase letters (`[A-Z]`)
4. Presence of digits (`\d`)
5. Presence of special characters (`[!@#$%^&*(),.?":{}|<>]`)

Based on the score (`0–5`), it classifies the password (`Weak`, `Moderate`, `Strong`, or `Very Strong`) and prints targeted improvement suggestions.

## Technology Stack
- **Language:** Python 3
- **Standard Library:** `re` (Regular Expressions) — zero external dependencies

## Folder Structure
```text
Password-Checker/
├── README.md
├── .gitignore
└── demo.py
```

## Installation & Execution
```bash
git clone https://github.com/bnavalyal/Password-Checker.git
cd Password-Checker
python demo.py
```

## Example Usage
```text
Enter your password: hello
Your password strength is: Weak
Suggestions to improve your password:
- Increase password length to 8 or more characters
- Add uppercase letters
- Add numbers
- Add special characters
```

## Limitations
- **Not enterprise-grade security:** This is a beginner educational tool that checks character-class rules only.
- Does not calculate Shannon/zxcvbn entropy, detect keyboard patterns, or check breached-password lists (e.g., Have I Been Pwned).

## Future Improvements
- Add entropy estimation and common-password dictionary checks.
- Mask password input using `getpass` and add unit tests.

## Author
**Bhoomika Vijay Navalyal** — B.Tech CSE (IoT & Blockchain), REVA University | [GitHub](https://github.com/bnavalyal)
