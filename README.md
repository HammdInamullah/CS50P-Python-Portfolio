<div align="center">

# 🐍 CS50P Python Portfolio

### Hammad's Journey Through Harvard's CS50P — Introduction to Programming with Python

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![CS50P](https://img.shields.io/badge/Harvard-CS50P-A41E22?style=flat-square&logo=harvarduniversity&logoColor=white)](https://cs50.harvard.edu/python/)
[![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=flat-square)](#)
[![Problem%20Sets](https://img.shields.io/badge/Problem%20Sets-9%2F9-2EA44F?style=flat-square)](#-project-summaries)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)
[![Last Commit](https://img.shields.io/github/last-commit/hammad-dev/CS50P-Python-Portfolio?style=flat-square)](#)

*A complete, organized, and documented record of every problem set, lab, and the final project completed for Harvard University's CS50P course.*

[Overview](#-repository-overview) •
[Course Info](#-course-information) •
[Projects](#-project-summaries) •
[Skills](#-skills-acquired) •
[Structure](#-project-directory-structure) •
[Takeaways](#-key-takeaways)

</div>

---

## 📌 Repository Overview

This repository is a curated, end-to-end portfolio of my work in **CS50's Introduction to Programming with Python (CS50P)**, offered by Harvard University via edX. It contains my original solutions to all nine problem sets, the accompanying unit tests, and the final capstone project, organized into a clean structure with individual documentation for every project.

The goal of this repository is twofold: to serve as an honest record of how my Python skills progressed week over week, and to act as a portfolio piece that demonstrates clean code, testing discipline, and clear technical communication — the kind of habits expected in a professional software engineering environment.

> **Academic Integrity Note:** All solutions in this repository were written independently and submitted for grading under CS50's academic honesty policy. This repository is shared publicly only after course completion, in line with [CS50's guidelines on sharing post-completion work](https://cs50.harvard.edu/python/2024/honesty/). Problem statements and starter files are the intellectual property of Harvard University / CS50 and are referenced here for educational and contextual purposes only.

---

## 🎓 Course Information

| | |
|---|---|
| **Course** | CS50's Introduction to Programming with Python (CS50P) |
| **Institution** | Harvard University (via edX / CS50.harvard.edu) |
| **Instructor** | David J. Malan |
| **Language Focus** | Python 3 |
| **Format** | 9 problem sets (each with multiple exercises) + 1 final project |
| **Core Topics** | Functions, variables, conditionals, loops, exceptions, libraries, unit testing, file I/O, regular expressions, object-oriented programming |
| **My Completion Status** | ✅ All problem sets and final project completed |

---

## 🎯 Learning Objectives

Through this course, the objective was to move beyond surface-level Python syntax and build a working understanding of how to:

- Design programs by breaking problems into functions with single, well-defined responsibilities.
- Read, validate, and sanitize user input defensively, anticipating edge cases before they cause failures.
- Use Python's standard library and trusted third-party packages instead of reinventing common functionality.
- Write unit tests *before and alongside* implementation, rather than treating testing as an afterthought.
- Work with structured and unstructured data through files, CSVs, and text parsing.
- Apply object-oriented design principles to model real-world entities as classes.
- Use regular expressions to extract, validate, and transform text efficiently.
- Package small projects with proper structure (`project.py`, `test_project.py`, `requirements.txt`) the way they'd be packaged in a professional codebase.

---

## 🧠 Skills Acquired

<table>
<tr>
<td valign="top" width="50%">

**Core Python**
- Variables, data types & type casting
- Conditionals & control flow
- Loops (`for`, `while`) & comprehensions
- Functions, parameters & return values
- Exception handling (`try` / `except` / `else`)
- String formatting & manipulation

</td>
<td valign="top" width="50%">

**Applied Engineering Skills**
- Unit testing with `pytest`
- Regular expressions (`re` module)
- File I/O & CSV processing
- Object-oriented programming (classes, inheritance, dunder methods)
- Working with third-party libraries (`requests`, `pyfiglet`, `tabulate`, etc.)
- Virtual environments & dependency management (`pip`, `requirements.txt`)
- Git & GitHub version control
- Writing clear technical documentation

</td>
</tr>
</table>

---

## 🗂 Project Directory Structure

```
CS50P-Python-Portfolio/
│
├── README.md                          # You are here
├── LICENSE                            # MIT License
├── .gitignore                         # Python-specific ignore rules
│
├── problem-sets/
│   ├── 01-functions-variables/
│   │   ├── indoor_voice/
│   │   ├── camel_case/
│   │   ├── coke_machine/
│   │   ├── grocery_list/
│   │   └── README.md                  # Week summary + notes
│   │
│   ├── 02-loops/
│   │   ├── camel_case/
│   │   ├── meal_time/
│   │   ├── multiplication_table/
│   │   ├── twttr/
│   │   └── README.md
│   │
│   ├── 03-exceptions/
│   │   ├── bank/
│   │   ├── football/
│   │   ├── nutrition_facts/
│   │   ├── working_time/
│   │   └── README.md
│   │
│   ├── 04-libraries/
│   │   ├── bitcoin_price/
│   │   ├── emojize/
│   │   ├── frequency/
│   │   ├── grocery_table/
│   │   └── README.md
│   │
│   ├── 05-unit-testing/
│   │   ├── test_fuel/
│   │   ├── test_plates/
│   │   ├── test_bank/
│   │   ├── test_twttr/
│   │   └── README.md
│   │
│   ├── 06-file-io/
│   │   ├── lines_of_code/
│   │   ├── playback_speed/
│   │   ├── scourgify/
│   │   ├── um_counter/
│   │   └── README.md
│   │
│   ├── 07-regular-expressions/
│   │   ├── numb3rs/
│   │   ├── response_validator/
│   │   ├── watch_parser/
│   │   ├── working_hours/
│   │   └── README.md
│   │
│   ├── 08-oop/
│   │   ├── card_game/
│   │   ├── magic_eight_ball/
│   │   ├── pizza_party/
│   │   ├── student_records/
│   │   └── README.md
│   │
│   └── 09-et-cetera/
│       ├── files_organizer/
│       ├── pollinator/
│       └── README.md
│
├── final-project/
│   ├── README.md                      # Full write-up: purpose, demo, design
│   ├── project.py
│   ├── test_project.py
│   ├── requirements.txt
│   └── design-notes.md
│
└── assets/
    └── screenshots/                   # Terminal output, demo captures
```

Every problem-set folder and the final project folder includes its own `README.md` with a problem description, my approach, sample usage, and how to run/test the code — so each piece can be understood in isolation.

---

## 📂 Project Summaries

### Week 1 — Functions, Variables & Conditionals
| Project | Description | Key Concepts |
|---|---|---|
| **Indoor Voice** | Converts shouted, all-caps text into normal sentence case. | String methods, conditionals |
| **Camel Case** | Converts `snake_case` variable names into `camelCase`. | String parsing, iteration |
| **Coke Machine** | Simulates a vending machine that tracks inserted coins and change due. | Loops, running totals |
| **Grocery List** | Tracks a shopping list with item quantities from repeated input. | Dictionaries, formatted output |

### Week 2 — Loops
| Project | Description | Key Concepts |
|---|---|---|
| **Meal Time** | Converts a 24-hour clock time into a description of "breakfast/lunch/dinner time." | Time parsing, conditionals |
| **Multiplication Table** | Generates a formatted multiplication table for a given number. | Nested loops, string formatting |
| **Twttr** | Removes vowels from a string to mimic old Twitter-style abbreviation. | Loops, string building |

### Week 3 — Exceptions
| Project | Description | Key Concepts |
|---|---|---|
| **Bank** | Greets a user and assigns an account tier based on their input greeting. | `try`/`except`, input validation |
| **Football** | Pseudo-randomly simulates a coin-flip-driven game possession tracker. | Exception handling, randomness |
| **Nutrition Facts** | Looks up calorie information for a given fruit from a fixed dataset. | Dictionaries, `KeyError` handling |
| **Working Time** | Validates and converts 12-hour time ranges into 24-hour format. | Custom exceptions, validation |

### Week 4 — Libraries
| Project | Description | Key Concepts |
|---|---|---|
| **Bitcoin Price** | Fetches live Bitcoin price data from a public API and reports cost for *n* coins. | `requests`, JSON parsing, CLI args |
| **Emojize** | Converts text emoji shortcodes (e.g., `:thumbs_up:`) into emoji characters. | `emoji` package |
| **Frequency** | Generates piano-key frequencies from a musical note input. | Math, third-party libraries |
| **Grocery Table** | Renders a grocery list as a clean ASCII table. | `tabulate` library |

### Week 5 — Unit Testing
| Project | Description | Key Concepts |
|---|---|---|
| **Test Fuel** | Tests a function converting a fuel fraction (e.g., `3/4`) into a rounded percentage. | `pytest`, edge-case testing |
| **Test Plates** | Tests license-plate validation rules against CS50's specification. | `pytest`, boundary testing |
| **Test Bank** | Tests a function that greets users differently based on time-of-day input. | `pytest`, parametrized tests |
| **Test Twttr** | Tests the vowel-removal function from Week 2, this time test-first. | `pytest`, regression testing |

### Week 6 — File I/O
| Project | Description | Key Concepts |
|---|---|---|
| **Lines of Code** | Counts non-blank, non-comment lines in a `.py` file. | File reading, string stripping |
| **Playback Speed** | Calculates new run-time of a video file when sped up by a multiplier. | File metadata, math |
| **Scourgify** | Cleans and reformats a messy CSV into a standardized `first,last,house` format. | `csv` module, data cleaning |
| **Um Counter** | Counts filler word occurrences ("um") in a transcript file. | Regex, word-boundary matching |

### Week 7 — Regular Expressions
| Project | Description | Key Concepts |
|---|---|---|
| **Numb3rs** | Validates whether a string is a properly formatted IPv4 address. | `re`, pattern matching |
| **Response Validator** | Confirms a user's reply is a recognizable "yes" or "no" in multiple phrasings. | Regex, case-insensitive matching |
| **Watch Parser** | Extracts and standardizes Apple Watch–style activity data from text. | Regex groups, parsing |
| **Working Hours** | Parses flexible "9 AM to 5 PM" style strings into 24-hour numeric ranges. | Regex capture groups |

### Week 8 — Object-Oriented Programming
| Project | Description | Key Concepts |
|---|---|---|
| **Card Game** | Models a deck of cards and a basic hand using classes. | Classes, `__init__`, encapsulation |
| **Magic Eight Ball** | An OOP-based fortune-telling CLI that randomly selects a response. | Classes, randomness, dunder methods |
| **Pizza Party** | Reads a pizza order CSV and computes a formatted itemized order summary. | OOP + file I/O integration |
| **Student Records** | Manages student data with custom sorting via `__lt__` / `__str__`. | Operator overloading, sorting |

### Week 9 — Et Cetera
| Project | Description | Key Concepts |
|---|---|---|
| **Files Organizer** | Automatically renames and sorts files in a folder by extension/date. | `os`, `shutil`, automation |
| **Pollinator** | A small data-processing CLI tying together regex, file I/O, and libraries from earlier weeks. | Integration project |

### 🏁 Final Project
| Project | Description | Tech Stack |
|---|---|---|
| **[See `/final-project`](./final-project)** | A from-scratch, fully tested capstone application — see the dedicated README in that folder for the full write-up, demo instructions, and design rationale. | Python, `pytest`, third-party libraries (see `requirements.txt`) |

---

## 🛠 Technologies Used

![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

**Languages:** Python 3
**Testing:** pytest
**Libraries:** `requests`, `pyfiglet`, `tabulate`, `emoji`, `re`, `csv`, `os`, `random`, `datetime`
**Tools:** Git, GitHub, VS Code, CS50 IDE / Codespaces
**Practices:** Test-driven development, defensive input validation, modular function design, Git version control with descriptive commits

---

## 💡 Key Takeaways

- **Small functions are easier to test, debug, and reuse.** Splitting logic into a `main()` plus single-purpose helper functions made nearly every problem set easier to reason about and test in isolation.
- **Tests catch what eyeballing code misses.** Writing `pytest` test cases — including deliberately weird edge cases — surfaced bugs that looked fine on a casual read-through.
- **Don't trust input. Ever.** Almost every problem set rewarded validating input *before* acting on it rather than assuming the user (or data) would behave.
- **Libraries exist for a reason.** Learning to read documentation and reach for `requests`, `tabulate`, or `re` instead of writing everything from scratch was a turning point in writing less code that does more.
- **Readable code is a feature, not a nice-to-have.** Consistent naming, docstrings, and folder structure (even for a 30-line script) made revisiting old problem sets months later painless.

---

## 🚀 Future Improvements

- [ ] Add GitHub Actions CI to automatically run `pytest` across all problem sets on every push.
- [ ] Add type hints (`mypy`-checked) to all solutions for stronger static guarantees.
- [ ] Record short terminal demo GIFs for each project and embed them in their respective READMEs.
- [ ] Refactor early problem sets (Weeks 1–3) with the cleaner patterns learned by Week 9.
- [ ] Expand the final project with a packaged CLI entry point (`pip install -e .`) for one-command usage.
- [ ] Add a `CONTRIBUTING.md` and issue templates in case this repo is used as a teaching reference for future CS50P students.

---

## 🙏 Acknowledgements

- **[CS50.harvard.edu](https://cs50.harvard.edu/python/)** — for designing and freely offering this course, and for David J. Malan's clear and motivating instruction.
- **The CS50 course staff and community** — for problem set specifications, the CS50 Library (`cs50` package), and the Ed Discussion forum.
- **Open-source maintainers** of `pytest`, `requests`, `pyfiglet`, `tabulate`, and `emoji` — for the tools that made these projects possible.
- **Fellow CS50P learners** whose public repositories and write-ups were a source of inspiration for how to document and structure this kind of portfolio.

---

## 📬 Contact

**Hammad**
📧 [your.email@example.com](mailto:your.email@example.com)
💼 [LinkedIn](https://www.linkedin.com/in/your-profile)
🐙 [GitHub](https://github.com/hammad-dev)

---

<div align="center">

⭐ If you found this portfolio helpful or interesting, consider giving it a star.

</div>
