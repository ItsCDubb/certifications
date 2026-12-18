# Certifications & Applied Learning

A version-controlled knowledge base for professional certifications, structured learning, technical notes, practical exercises, experiments, and reusable implementation patterns.

This repository records both **what I learn** and **how I apply it**. Certifications provide structure and validation; the notes, exercises, and projects capture the practical knowledge developed along the way.

## Purpose

The goal is to build a durable, searchable body of knowledge across technology disciplines, including:

- **Data Analytics:** working with data to answer questions, identify patterns, communicate findings, and support better decisions.
- **Artificial Intelligence:** understanding AI capabilities, limitations, practical use cases, and responsible implementation.
- **Machine Learning & Data Science:** developing an understanding of statistical methods, predictive techniques, model evaluation, and data-driven systems.
- **Software Engineering & Technology:** documenting engineering concepts, tools, architectures, and implementation practices.
- **Cloud & Infrastructure:** learning the platforms and systems used to build, deploy, integrate, and operate technology solutions.
- **Automation & Integration:** identifying repeatable processes and applying technology to make them more reliable and efficient.

The repository can grow into additional disciplines as learning goals evolve. Its organization should reflect the work being done rather than force every subject into an AI-only structure.

## What This Repository Contains

The repository is intended to hold several kinds of material:

| Category               | What it captures                                                             |
| ---------------------- | ---------------------------------------------------------------------------- |
| Certifications         | Course progress, completion records, credentials, and supporting information |
| Learning notes         | Concepts, explanations, terminology, and important takeaways                 |
| Practical exercises    | Exercises completed while learning, including the approach and results       |
| Data analysis          | Data preparation, exploration, analysis, visualization, and interpretation   |
| Projects & experiments | Applied work that tests concepts against practical problems                  |
| Workflows              | Repeatable processes, methods, and technical procedures                      |
| Resources              | Useful references, documentation, datasets, and learning materials           |
| Reusable patterns      | Techniques and approaches that can be applied in future work                 |

Not every certification needs every category. Documentation should match the actual course and work completed.

## Repository Organization

Top-level directories organize learning by subject area or provider, depending on the material:

```text
Certifications/
├── AI/
├──── Anthropic/
├────── Claude/
├──────── Claude 101/
├────────── Images/
├──────── Claude Code 101/
├────────── Images/
├──── Google/
├──── Microsoft/
├──── NVIDIA/
├──── OpenAI/
├── Data Analytics/
├──── Alex The Analyst/
├────── MySQL/
├──────── Exercises/
├──────── Fundamentals/
├──────── README.md
├──── Context-Data-Analytics.md
└── Shared/
└── README.md

```

- **Subject directories** organize work that spans providers or belongs to a broader discipline.
- **Provider directories** organize certifications and learning material associated with a specific organization.
- **Shared/** contains knowledge, references, and reusable material that applies across multiple subjects or certifications.

As the repository grows, directories can be added or reorganized when doing so makes the material easier to navigate.

## Certification Structure

Each certification or substantial course should have its own directory. Use a structure appropriate to the course rather than requiring every course to follow an identical template.

A suggested starting point:

```text
Certification/
├── README.md
├── 01 - Module Name.md
├── 02 - Module Name.md
├── 03 - Module Name.md
├── exercises/
├── projects/
├── datasets/
├── notebooks/
└── images/
```

Not every directory is required. Create only what the course or practical work needs.

The certification-level README should explain:

- Certification or course name and issuing organization.
- Course or certification objectives.
- Current status and completion information, when applicable.
- Modules or major subject areas.
- Tools, platforms, and technologies used.
- Practical exercises and projects.
- Relevant resources and references.
- Key takeaways and areas for further study.

## Data Analytics Learning & Practice

Data Analytics learning notes and practical SQL work are maintained in the dedicated workspace:

- [Data Analytics context and current learning state](Data%20Analytics/Context-Data-Analytics.md)
- [SQL learning index](Data%20Analytics/SQL/README.md)
- [SQL Fundamentals index](Data%20Analytics/SQL/Fundamentals/README.md)

The SQL curriculum is organized by learning level, with Beginner foundations followed by Intermediate topics such as JOINs and UNIONs. Lesson documents emphasize clear explanations, examples, common mistakes, and the reasoning behind query behavior.

Data Analytics is a core area of this repository. Documentation should capture the complete analytical process—not just the use of a particular tool.

### Current Learning Program: 2026 Data Analyst Bootcamp

The current Data Analytics learning path is the **2026 FREE Data Analyst Bootcamp [24 Hours+] for FREE | SQL, Excel, Python, Power BI, GitHub, AWS**, created by Alex The Analyst (Alex Freberg).

- Course: [2026 FREE Data Analyst Bootcamp](https://www.youtube.com/watch?v=cnjhHZNJEDk)
- Instructor: Alex The Analyst
- Video length: approximately 28 hours and 41 minutes.
- Suggested pace: approximately six weeks when following the course schedule.
- Supporting materials: [Instructor's GitHub repositories](https://github.com/AlexTheAnalyst?tab=repositories).

The bootcamp covers the following subjects and practical career activities:

| Subject                   | Learning focus                                                         |
| ------------------------- | ---------------------------------------------------------------------- |
| Data Fundamentals         | Data concepts, types, metrics, KPIs, and the analytical process        |
| MySQL                     | Relational databases, SQL queries, and working with structured data    |
| Microsoft Excel           | Spreadsheet-based analysis, data cleaning, formulas, and visualization |
| Tableau                   | Data visualization and business intelligence                           |
| Microsoft Power BI        | Reporting, dashboards, and business intelligence                       |
| Python                    | Programming fundamentals applied to data work                          |
| Pandas                    | Data manipulation and analysis in Python                               |
| Git & GitHub              | Version control and managing a portfolio of work                       |
| Portfolio Website         | Presenting projects and analytical work                                |
| Resume & Interviews       | Communicating skills and preparing for technical interviews            |
| Microsoft Azure           | Cloud platform concepts and services                                   |
| Amazon Web Services (AWS) | Cloud platform concepts and services                                   |
| Databricks                | Data and analytics platform concepts                                   |
| R Programming             | Statistical programming and data analysis                              |
| LinkedIn                  | Professional presence and job-search practices                         |

The course is a broad introduction, not a claim of mastery in every listed tool. Record progress and practical ability separately for each subject. Add notes, exercises, and projects as they are completed rather than treating watching a lesson as proof of proficiency.

The instructor has also mentioned possible future additions such as Alteryx, Snowflake, PostgreSQL, DuckDB, and statistics. These are not part of the current published bootcamp scope and should only be added to the learning plan if and when those lessons become available.

Where relevant to the course or project, that process includes:

1. **Problem definition:** understand the question, business context, objectives, and decisions the analysis needs to support.
2. **Data acquisition:** identify data sources, understand how data was collected, and assess whether it is appropriate for the question.
3. **Data understanding:** inspect structure, fields, types, distributions, relationships, and data quality.
4. **Data cleaning and preparation:** address missing values, duplicates, inconsistencies, formatting issues, and other quality concerns; document important decisions.
5. **Data exploration:** use summaries, queries, comparisons, and visual exploration to identify patterns and generate questions.
6. **Analysis:** apply appropriate analytical and statistical methods to investigate the problem.
7. **Visualization:** select charts, tables, and other representations that make the findings understandable.
8. **Interpretation and communication:** explain what the results mean, what they do not establish, and how they relate to the original question.
9. **Recommendations and next steps:** identify practical implications, limitations, and opportunities for further analysis.

The exact workflow will vary by project. Not every analysis requires every stage, and the method should be selected based on the problem and the available data.

### Tools and Technologies

Record the tools actually used in each course or project. Depending on the work, these may include:

- Spreadsheets and spreadsheet-based analysis.
- SQL and relational databases.
- Python and data analysis libraries.
- R and statistical computing tools.
- Data visualization and business intelligence platforms.
- Notebooks, query environments, and reporting tools.

This is an illustrative list, not a required technology stack. The objective is to understand the analytical concepts and choose tools that are appropriate to the task.

### Data Analysis Documentation Standards

When documenting an analysis:

- State the question or problem being investigated.
- Identify the source and context of the data.
- Describe relevant assumptions and data-quality issues.
- Explain transformations and cleaning decisions.
- Preserve the reasoning behind analytical choices.
- Include relevant queries, formulas, code, or methodology.
- Distinguish observed results from interpretation.
- Document limitations and potential sources of bias.
- Connect findings to the original question.
- Make the work reproducible where practical.

Do not commit confidential, personally identifiable, or otherwise sensitive data. Use appropriately anonymized, synthetic, or public datasets when possible, and respect the terms governing any dataset or source material.

## Documentation Standards

- Keep one certification or substantial course per directory.
- Use one Markdown document per module or lesson when practical.
- Give files descriptive names and use consistent numbering for ordered modules.
- Store images in an `images/` directory alongside the documentation they support.
- Keep exercises, notebooks, datasets, and project outputs with the relevant course or project.
- Prefer explanations in your own words over copied course material.
- Link to original sources when referencing external material.
- Record the tools and methods actually used; do not imply experience with tools that were not used.
- Separate course content from personal observations, experiments, and conclusions.
- Document practical results, including unsuccessful approaches when they provide useful lessons.

## How Knowledge Should Be Captured

For each important concept, aim to answer:

- **What is it?** Define the concept in clear language.
- **Why does it matter?** Explain the problem it addresses.
- **How does it work?** Capture the underlying method or process.
- **When should it be used?** Identify suitable situations and constraints.
- **What are its limitations?** Document assumptions, trade-offs, and failure conditions.
- **How can it be applied?** Include an exercise, example, workflow, or practical use case where appropriate.

The goal is understanding and application, not simply accumulating notes.

## Guiding Principles

- Learn by doing.
- Understand the problem before choosing the tool.
- Prefer evidence over assumptions.
- Document decisions, not just procedures.
- Test concepts against practical examples.
- Make analysis reproducible where practical.
- Communicate findings clearly and honestly.
- Respect data privacy, security, and source requirements.
- Build reusable knowledge rather than disposable course notes.
- Improve through iteration.

## Long-Term Vision

This repository is a growing record of professional development and applied technical knowledge.

A completed certification is one milestone. The more valuable outcome is the ability to explain a concept, apply it to a real problem, evaluate the result, and reuse what works.

Over time, the repository should make it easier to:

- Trace the progression of skills and knowledge.
- Revisit concepts without repeating entire courses.
- Connect ideas across disciplines.
- Apply analytical and technical methods to practical problems.
- Build a library of documented workflows and reusable approaches.
- Demonstrate learning through practical work as well as credentials.

**The objective is not to collect certificates. It is to turn learning into capability.**
