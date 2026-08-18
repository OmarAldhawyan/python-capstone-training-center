# Python Capstone Project — Smart Training Center Management System

A console-based training center management system that exercises the full Python Fundamentals skill set (Parts 1 & 2) in a single cohesive application, rather than isolated exercises.

## What it builds

A menu-driven system for managing trainees, courses, attendance, and assessment scores:

- **Custom exceptions** for domain-specific validation failures
- **Validation functions**: `clean_name()`, `validate_email()`, `validate_score()`, `validate_course_code()`
- **`Trainee`** class — personal info, enrolled courses, attendance, scores
- **`Course`** class — catalog info, enrolled trainees, capacity rules
- **`TrainingCenter`** class — the orchestrating class covering:
  - trainee/course management and enrollment
  - attendance and score recording
  - NumPy-based course score analysis
  - completion and certificate eligibility rules
  - trainee reports, course reports, and an overall management summary
  - JSON save/load for full state persistence
  - CSV export of course reports
- A **menu-driven CLI application** tying it all together
- A required suite of test cases demonstrating the system end-to-end

## Contents

```
notebooks/OmarAldhawyanProject_final(ver).ipynb
```

No external dataset — the system manages its own in-memory/JSON-persisted data, created and populated within the notebook.

## Tech stack

Core Python (`pathlib`, `json`, `csv`, custom exceptions/classes) + `numpy` for course score analysis

## Running it

```bash
pip install numpy
jupyter notebook "notebooks/OmarAldhawyanProject_final(ver).ipynb"
```
