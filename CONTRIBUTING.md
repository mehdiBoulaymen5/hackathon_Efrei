# Contributing Guidelines

Thank you for contributing to the **AI-Powered Production Line Monitoring Hackathon** repository.

This document explains how participants, mentors, reviewers, and organizers can contribute effectively while keeping the repository clear, professional, and reproducible.

---

## 1. Purpose of This Repository

This repository is designed to support a hackathon challenge centered on:

- IoT sensor data from manufacturing environments
- OEE prediction
- industrial analytics
- predictive maintenance thinking
- deployment and monitoring concepts

Contributions may include:
- documentation improvements
- starter notebooks or scripts
- examples and baselines
- issue reporting
- submission packaging
- challenge support materials

---

## 2. Who Can Contribute?

Depending on hackathon rules, contributors may include:

- participants or teams
- mentors
- organizers
- repository maintainers
- reviewers or technical coaches

If the hackathon is competitive, always follow the organizer's rules about what types of collaboration are allowed.

---

## 3. How to Participate

### Step 1: Read the core documents
Before contributing, read:
- `README.md`
- `docs/DATA_DICTIONARY.md`
- `docs/FAQ.md`
- `CODE_OF_CONDUCT.md`

### Step 2: Understand the challenge scope
Make sure your work aligns with the challenge objective:
- predict OEE from sensor data
- explain your methodology
- focus on manufacturing value
- keep the work reproducible

### Step 3: Organize your work
Use clear naming conventions and keep files in the correct folder.

Suggested folders:
- `docs/` for documentation
- `starter_code/` for templates and starter assets
- `examples/` for sample solutions or demonstrations
- `submissions/` for team deliverables

---

## 4. Collaboration Rules

### Respect competition boundaries
If this hackathon involves judging or prizes:
- do not copy another team’s work
- do not submit shared work as exclusively your own
- do not leak private team materials
- do not interfere with other teams’ submissions

### Collaborate responsibly
If collaboration is permitted:
- give credit to team members and contributors
- document external inspiration and references
- distinguish borrowed ideas from original implementation
- communicate changes clearly

### Ask good technical questions
When seeking help:
- describe the problem precisely
- include relevant file names or code snippets
- share reproducible steps where possible
- explain what you already tried

---

## 5. Code Standards

All code contributions should aim to be:

- readable
- modular
- reproducible
- documented
- reasonably efficient
- easy to run

### Recommended standards
- use meaningful variable and function names
- avoid hardcoded absolute paths
- separate configuration from logic when possible
- document assumptions and preprocessing choices
- include comments only where they add value
- prefer clean notebooks or scripts over cluttered experiments

### Python-specific recommendations
- follow PEP 8 where practical
- include dependency information
- use functions for repeated logic
- set random seeds where reproducibility matters
- avoid committing unnecessary binary artifacts

---

## 6. Notebook Standards

If you contribute Jupyter notebooks:

- keep cells in logical order
- remove irrelevant scratch work
- include section headers
- explain data preprocessing choices
- show evaluation metrics clearly
- ensure the notebook can run from top to bottom when possible

Recommended notebook structure:
1. introduction
2. imports and setup
3. data loading
4. data validation
5. exploratory analysis
6. feature engineering
7. modeling
8. evaluation
9. interpretation
10. conclusions and next steps

---

## 7. Documentation Standards

Documentation should be:

- beginner-friendly
- technically accurate
- concise but complete
- professionally formatted

When adding documentation:
- use Markdown headings consistently
- use tables where structure helps
- include examples when useful
- avoid ambiguous statements
- define technical terms when needed

---

## 8. Submission Process

### Recommended submission contents
Each team submission should ideally contain:

- a project `README.md`
- code or notebook files
- a short explanation of the approach
- evaluation results
- deployment concept or prototype
- monitoring plan
- dependency list
- optional presentation materials

### Recommended team folder structure
```text
submissions/team_name/
├── README.md
├── notebook.ipynb
├── src/
├── models/
├── requirements.txt
└── presentation.pdf
```

### Submission quality checklist
Before submitting, confirm that:
- [ ] the problem statement is clearly addressed
- [ ] the datasets used are identified
- [ ] preprocessing is explained
- [ ] features are documented
- [ ] metrics are reported
- [ ] the code is understandable
- [ ] instructions are included
- [ ] business value is explained

---

## 9. Pull Requests and Repository Contributions

If pull requests are used in this repository:

### Before opening a pull request
- sync with the latest version of the repository
- verify your changes are scoped and relevant
- check formatting and spelling
- avoid unrelated modifications in the same change set

### In your pull request description, include
- what changed
- why it changed
- affected files or folders
- anything reviewers should pay attention to

### Review expectations
Reviewers may look for:
- clarity
- correctness
- relevance to the challenge
- reproducibility
- consistency with repository standards

---

## 10. File and Naming Conventions

Use descriptive, predictable names.

### Good examples
- `baseline_oee_model.ipynb`
- `feature_engineering_notes.md`
- `submission_team_alpha/`
- `monitoring_plan.md`

### Avoid
- `final_final_v2.ipynb`
- `test123.py`
- `myfile.csv`
- unclear abbreviations without explanation

---

## 11. Data Handling Guidance

When working with data:
- preserve original source files
- document any cleaned or transformed datasets
- do not overwrite raw data without clear reason
- state assumptions about missing values and outliers
- avoid data leakage between training and evaluation

If you generate derived datasets, use clear naming such as:
- `scenario_1_clean.csv`
- `scenario_4_features.csv`
- `feedback_data_preprocessed.csv`

---

## 12. Reproducibility Requirements

A good contribution should make it easy for others to reproduce your results.

Include where relevant:
- environment setup instructions
- library versions
- data file assumptions
- model training steps
- evaluation steps
- random seed usage

You do not need perfect industrial productionization, but your work should be understandable and repeatable.

---

## 13. Ethical and Professional Expectations

All contributors must:
- follow the `CODE_OF_CONDUCT.md`
- behave professionally in reviews and discussions
- report results honestly
- avoid misleading claims about performance
- respect intellectual contributions and authorship

If you use:
- external tutorials
- third-party code
- AI coding assistants
- external datasets where allowed

document those sources transparently.

---

## 14. What Makes a Strong Contribution?

Strong contributions usually:
- solve a real problem relevant to the challenge
- improve clarity for other participants
- reduce ambiguity
- make experimentation easier
- connect technical work to factory operations
- remain simple enough to understand and maintain

---

## 15. Need Help?

If you are unsure how to contribute:
1. review existing documentation
2. check whether your question is covered in `docs/FAQ.md`
3. contact organizers or maintainers through the approved support channel
4. provide enough detail for others to help efficiently

---

## Final Note

This repository should enable both **learning** and **innovation**.

Contribute in a way that makes the challenge:
- fair
- accessible
- technically rigorous
- practical for real industrial use cases

Thank you for helping build a better hackathon experience.