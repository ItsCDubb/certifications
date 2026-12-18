# Certifications & Applied Learning

A version-controlled knowledge base for professional development, structured learning, technical notes, practical exercises, and applied projects.

This repository records both **what I learn** and **how I apply it**. Certifications provide structure and validation; notes, exercises, and projects capture the practical understanding developed along the way.

## Purpose

The repository supports learning across several technology disciplines:

- **Data Analytics:** using data to investigate questions, identify patterns, communicate findings, and support better decisions.
- **Artificial Intelligence:** understanding AI capabilities, limitations, practical applications, and responsible implementation.
- **Software Engineering:** documenting programming, architecture, development practices, and engineering concepts.
- **Cloud & Infrastructure:** learning the platforms and systems used to build, deploy, integrate, and operate technology.
- **Automation & Integration:** understanding repeatable processes and applying technology to make them more reliable and efficient.
- **Machine Learning & Data Science:** developing knowledge of statistical methods, predictive techniques, model evaluation, and data-driven systems.

The organization should reflect the learning taking place. It should not force every subject into the same course structure.

## Repository contents

| Material | Purpose |
| --- | --- |
| Certifications and courses | Track structured learning, progress, and completion |
| Learning notes | Explain concepts, terminology, and important takeaways |
| Practical exercises | Preserve queries, code, experiments, and results |
| Projects | Demonstrate how concepts are applied |
| Resources | Keep useful references, documentation, and learning materials |
| Reusable patterns | Capture approaches that can be applied to future work |

## Repository structure

```text
certifications/
├── AI/
│   └── Anthropic/
│       └── Claude/
│           ├── Claude 101/
│           └── Claude Code 101/
├── Data Analytics/
│   ├── Alex The Analyst/
│   │   └── MySQL/
│   │       ├── Exercises/
│   │       ├── Fundamentals/
│   │       │   ├── Beginner/
│   │       │   └── Intermediate/
│   │       └── README.md
│   ├── Context-Data-Analytics.md
│   └── README.md
└── README.md
```

Directories should be added when they provide a useful place for real material. Empty or speculative categories are not required.

## Current learning direction: Data Analytics

Data Analytics is the active learning workstream. The goal is to build a solid foundation before moving too quickly into additional tools or advanced topics.

The current learning sequence is:

1. **Alex The Analyst — 2023 Data Analyst playlist:** the primary, bite-sized lesson sequence.
2. **Alex The Analyst — 2026 Data Analyst Bootcamp:** supplementary material that broadens the curriculum.
3. **Coding Temple — Data Analytics:** additional structured instruction and practice.
4. **Analyst Builder:** practical exercises across SQL, Python, and other analytics technologies.
5. **SQL practice:** continue building query fluency through the course lessons and resources such as SQLBolt and SQL tutorials.
6. **Python and data analysis:** build on the SQL foundation, including practical work with datasets such as those available through Kaggle.

This is a learning plan, not a claim that every course or tool has been completed. Progress should be recorded as the work is actually done.

### Current SQL work

The current SQL environment uses MySQL 8.0.46, a rootless Podman container named `alex-mysql`, and DBeaver Community Edition.

The practice database is `Parks_and_Recreation`. SQL notes and exercises are maintained under:

- [MySQL learning index](Data%20Analytics/Alex%20The%20Analyst/MySQL/README.md)
- [MySQL Fundamentals](Data%20Analytics/Alex%20The%20Analyst/MySQL/Fundamentals/README.md)
- [Parks and Recreation exercises](Data%20Analytics/Alex%20The%20Analyst/MySQL/Exercises/Parks%20and%20Recreation/README.md)
- [Data Analytics learning context and current state](Data%20Analytics/Context-Data-Analytics.md)

The SQL progression currently includes beginner foundations, JOINs, UNIONs, and String Functions. String Functions is in progress; its status should not be confused with completion of the lesson or independent mastery.

## Documentation standards

- Use clear, descriptive filenames.
- Number lessons when their order matters.
- Keep one main topic or lesson per document where practical.
- Use consistent Markdown headings and fenced code blocks.
- Use language identifiers for code fences, such as `sql`, `python`, and `bash`.
- Explain what an example does and why it works.
- Distinguish illustrative examples from verified results.
- Record useful mistakes, corrections, and questions.
- Link to original learning resources when appropriate.
- Keep practical queries and scripts in the relevant exercise or project directory.
- Do not include confidential, personally identifiable, or otherwise sensitive data.

## How to capture a concept

For each important concept, aim to explain:

1. **What is it?** Define it in clear language.
2. **Why does it matter?** Identify the problem it addresses.
3. **How does it work?** Explain the underlying behavior.
4. **When is it useful?** Describe appropriate situations and constraints.
5. **What can go wrong?** Record limitations and common mistakes.
6. **How can it be applied?** Include an example, exercise, or practical use case.

Not every note needs every section. The structure should help understanding rather than become documentation overhead.

## Guiding principles

- Learn by understanding, not just completing lessons.
- Understand the problem before choosing a tool.
- Prefer evidence over assumptions.
- Preserve the reasoning behind decisions.
- Practice concepts against real or representative problems.
- Separate what has been covered from what has been practiced and demonstrated.
- Communicate findings clearly and honestly.
- Build reusable knowledge rather than disposable course notes.

## Long-term objective

A completed course or certification is one milestone. The more valuable outcome is being able to explain a concept, apply it to a problem, evaluate the result, and reuse what works.

**The objective is not to collect certificates. It is to turn learning into capability.**
