# 1. Personal Chat Bot

A beginner-friendly command-line chat bot in Python. It greets you by name for
the time of day and answers a set of everyday questions from its built-in memory.

## 2. Table of Contents

1. [Project Title & Description](#1-personal-chat-bot)
2. [Table of Contents](#2-table-of-contents)
3. [Project Overview](#3-project-overview)
4. [Features](#4-features)
5. [Screenshots / Demo](#5-screenshots--demo)
6. [Technology Stack](#6-technology-stack)
7. [System Architecture](#7-system-architecture)
8. [Project Structure](#8-project-structure)
9. [Installation & Setup](#9-installation--setup)
10. [Usage Guide](#10-usage-guide)
11. [API Documentation](#11-api-documentation)
12. [Database Schema](#12-database-schema)
13. [Testing](#13-testing)
14. [Security](#14-security)
15. [Contributing](#15-contributing)
16. [Contact & Acknowledgements](#16-contact--acknowledgements)

## 3. Project Overview

A first step towards a personal AI assistant. The bot is **rule-based**: it keeps
a dictionary of known questions and their answers and looks your question up in
it. It does not use a language model yet; questions it does not know get the reply
"I am still in learning phase".

## 4. Features

- Asks your name and greets you with good morning, afternoon, evening or night,
  based on your computer's clock.
- Answers known questions such as "hi", "how are you", "who are you", "motivate me".
- Matching ignores upper and lower case.
- Type `bye` to exit.

## 5. Screenshots / Demo

```text
Welcome to your Personal Chat Bot.
You can ask me any basic questions and type bye to exit from the bot.
Enter your name. Sahil
Good evening.  Sahil
Please ask your question: how are you
Bot Response: I am very fine. Thank you. How about you?
Please ask your question: bye
Bot Response: Goodbye!
```

## 6. Technology Stack

Python 3 standard library only (`datetime`).

## 7. System Architecture

```text
input ─▶ lower-case ─▶ look up in `responses` ─▶ answer, or "I am still in learning phase"
```

## 8. Project Structure

```text
Personal-Ai-Chat-Bot/
├── Presonal_Chat_bot.py   # the bot
├── LICENSE
└── README.md
```

## 9. Installation & Setup

```bash
git clone https://github.com/Orange5994/Personal-Ai-Chat-Bot.git
cd Personal-Ai-Chat-Bot
```

No packages to install; you only need Python 3.

## 10. Usage Guide

```bash
python Presonal_Chat_bot.py
```

To teach it a new answer, add a line to the `responses` dictionary:

```python
"what is python": "Python is a popular programming language.",
```

## 11. API Documentation

Not applicable.

## 12. Database Schema

Not applicable: answers are stored in a Python dictionary.

## 13. Testing

Manual: run the bot and try each question in `responses`, an unknown question, and `bye`.

## 14. Security

The bot stores nothing and makes no network connections.

## 15. Contributing

Ideas for new answers or features are welcome as issues or pull requests.

## 16. Contact & Acknowledgements

Author: **Sahil Kumar** · GitHub [@Orange5994](https://github.com/Orange5994)
