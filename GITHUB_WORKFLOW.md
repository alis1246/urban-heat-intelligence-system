
# GITHUB WORKFLOW — URBAN HEAT INTELLIGENCE SYSTEM

## 1. Repository Information

**Repository:** urban-heat-intelligence-system

**GitHub URL:** https://github.com/alis1246/urban-heat-intelligence-system

**Primary Branch:** main

**Local Development Environment:** Windows + VS Code

**Git Client:** GitHub Desktop

---

## 2. Branching Strategy

The main branch must contain stable and verified project work.

Use separate branches for significant development tasks.

Recommended branch naming:

- feature/data-ingestion
- feature/data-cleaning
- feature/statistical-analysis
- feature/geospatial-analysis
- feature/heat-anomaly-detection
- feature/predictive-modeling
- feature/power-bi-dashboard
- docs/project-documentation
- fix/data-validation

Do not perform all development directly on main.

For small documentation changes, working directly on main is acceptable if the working tree is clean and the changes are reviewed.

---

## 3. Commit Message Convention

Use the following format:

type(scope): short description

### Commit Types

- feat: New functionality.
- fix: Bug fixes.
- docs: Documentation changes.
- data: Dataset or data-processing changes.
- analysis: Analytical work.
- model: Predictive modelling changes.
- test: Test-related changes.
- refactor: Code restructuring.
- chore: Configuration and maintenance.

### Examples

feat(ingestion): add historical weather API client

data(cleaning): standardize weather observations

analysis(eda): add seasonal temperature analysis

feat(geospatial): process satellite temperature rasters

model(forecasting): add baseline temperature forecast

feat(dashboard): add city comparison page

docs(project): update methodology documentation

test(ingestion): add API validation tests

chore(config): update project dependencies

Keep commits focused and meaningful.

---

## 4. Commit Guidelines

- Review changed files before committing.
- Do not commit temporary files or unnecessary outputs.
- Do not commit API keys, passwords or credentials.
- Do not commit virtual environments.
- Avoid committing large raw datasets.
- Commit meaningful, working milestones.
- Do not combine unrelated changes into one commit.
- Use descriptive commit messages.
- Verify the application or relevant scripts before committing.

GitHub Desktop will be used to review, stage, commit and push changes.

The developer must execute commits and pushes manually.

AI agents must never commit or push without explicit authorization.

---

## 5. Pull Requests and Merging

For significant features:

1. Create a feature branch.
2. Implement the feature.
3. Test the implementation.
4. Review modified files.
5. Commit the changes.
6. Push the branch.
7. Open a pull request.
8. Review the changes before merging into main.

Small documentation-only changes may be committed directly to main when appropriate.

---

## 6. Dataset Management

GitHub should contain code and documentation rather than unnecessarily large datasets.

- Keep original datasets in data/raw/.
- Keep intermediate outputs in data/interim/.
- Keep validated outputs in data/processed/.
- Ignore large or restricted datasets where appropriate.
- Document download links and acquisition instructions.
- Never commit credentials or private data.
- Use Git LFS only if a large file genuinely needs version control and the storage trade-off is understood.

Do not delete or replace an existing dataset without checking its purpose.

---

## 7. Before Pushing

Verify:

- No secrets or credentials are included.
- No unnecessary generated files are staged.
- Relevant scripts execute correctly.
- Tests pass where applicable.
- Documentation reflects the current implementation.
- The intended branch is selected.

---

## 8. AI-Assisted Development

AI tools may assist with:

- Project planning.
- Code implementation.
- Debugging.
- Data analysis.
- Documentation.
- Testing and review.

However:

- The developer must understand the code being added.
- AI-generated results must be verified.
- Do not accept fabricated data or unsupported analytical conclusions.
- Do not allow AI agents to commit or push automatically.
- Review changes before accepting them.

The developer remains responsible for the final implementation.
