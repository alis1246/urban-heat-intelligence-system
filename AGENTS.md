# AGENTS.md

## 1. Project Overview

This repository contains the Urban Heat Intelligence System, a multi-city
Data Analytics project focused on urban heat patterns across India.

Vadodara, Gujarat, is the primary case study, supported by selected
comparison cities.

The project combines environmental data analysis, satellite-derived
land surface temperature, statistical investigation, anomaly detection,
predictive modelling and interactive visualization.

## 2. General Development Rules

- Understand the existing project structure before modifying files.
- Do not overwrite existing work without checking it first.
- Do not create unnecessary files or duplicate implementations.
- Keep code modular, readable and maintainable.
- Use meaningful variable, function and file names.
- Explain important implementation decisions.
- Do not introduce dependencies without justification.
- Do not commit or push changes to GitHub.

## 3. Data Integrity

- Never fabricate real-world observations or analytical findings.
- Keep raw, intermediate and processed datasets separate.
- Never modify raw datasets directly.
- Document data sources and transformations.
- Handle missing values explicitly.
- Validate data types, units and timestamps.
- Do not silently discard records.
- Clearly distinguish measurements, derived indicators and predictions.
- Never confuse air temperature with land surface temperature.

## 4. Python Guidelines

- Use Python as the primary analytical programming language.
- Follow PEP 8 where practical.
- Prefer modular functions over unnecessarily long scripts.
- Add docstrings to important functions.
- Handle exceptions appropriately.
- Avoid unnecessary global variables.
- Keep configuration separate from implementation.
- Use pathlib for filesystem paths where appropriate.

## 5. Analytical Integrity

- Choose statistical methods based on the research question.
- Do not interpret correlation as causation.
- Avoid data leakage during model development.
- Use appropriate chronological validation for time-series models.
- Compare predictive models against reasonable baselines.
- Report limitations and uncertainty.
- Make calculations reproducible.

## 6. Repository Organization

- src/urban_heat/ contains application and analytical source code.
- data/raw/ contains original downloaded datasets.
- data/interim/ contains intermediate processing outputs.
- data/processed/ contains validated analytical datasets.
- config/ contains project configuration.
- sql/ contains database schemas and queries.
- docs/ contains project documentation.
- reports/ contains generated analytical outputs.
- power-bi/ contains Power BI project files.
- tests/ contains automated tests.

Do not place project implementation inside the separate learning repository.

## 7. Security

- Never commit API keys, passwords or credentials.
- Use environment variables for secrets.
- Keep actual .env files out of Git.
- Do not expose private information in logs or reports.

## 8. AI Agent Workflow

Before implementing a significant feature:

1. Inspect relevant existing files.
2. Explain the objective.
3. Propose an implementation plan.
4. Identify required dependencies.
5. Wait for approval when the task requires architectural
   or scope changes.

After implementation:

1. Explain the files modified.
2. Explain important code and decisions.
3. Run relevant tests.
4. Verify outputs.
5. Report errors and limitations honestly.

Work in small, reviewable stages.

Do not implement unrelated features without approval.