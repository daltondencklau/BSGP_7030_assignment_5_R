# PROMPTS.md — Assignment 5b (R, AI-Generated)

This file documents the prompting used to generate `notebook.ipynb` in this repository, as
required for the Part B comparison in BSGP 7030 Assignment 5.

## High-level prompt given

The same message covered both Python and R in one shot:

> I am in a bioinformatics class and we are learning how to generate machine learning (ML)
> models. I completed part A without the use of AI, and part B is entirely AI. Here is the
> objective: "On an `ai/` branch in each repo, rebuild from scratch. Same dataset, same task, but
> you're doing a vibe-coding pass:
>
> 1. Open Cursor (or your tool) on a clean `ai/` folder.
> 2. Describe the goal in one paragraph: 'Given this dataset, build a notebook that loads it,
>    splits train/test, trains a few classifiers, evaluates them, and picks the best.
>    Reproducible env + README.'
> 3. Let the AI structure the project. Only intervene to fix things that break.
> 4. Commit `ai/notebook.ipynb`, `ai/environment.yml`, `ai/README_AI.md`, `ai/PROMPTS.md`.
>
> You're graded on: it runs end-to-end, performance is reasonable, the env reproduces." Please do
> not push or delete anything without my permission and let me know what questions you have.

No further direction was given on package choice, algorithm selection, notebook structure, or
environment contents for the R side beyond what's in the objective above — see
`ai/partA/PROMPTS.md` for how the Python side was framed from this same prompt.

## What the AI decided independently

- **Dataset:** iris flower dataset, matching the manual Part B submission.
- **Package:** `caret`, the standard R package for this kind of multi-model comparison workflow
  (matches the manual submission, which is consistent with both following the same well-known
  parallel R tutorial structure), plus `kernlab` and `randomForest` as backing packages for the
  SVM and random forest models.
- **Workflow structure:** package load → load data → summarize → visualize (boxplots, ellipse
  plot via `featurePlot`) → 10-fold cross-validated comparison of five models → final model fit
  and hold-out evaluation via `confusionMatrix`.
- **Algorithm choices:** LDA, CART, KNN, SVM (radial kernel), Random Forest.
- **Column naming:** the class column was named `species` throughout (lowercase, full word)
  rather than replicating the `name`/`Species` capitalization inconsistency that caused
  debugging friction in the manual notebook.

## Observations for the comparison writeup

The AI-generated R notebook also ran cleanly on the first execution, reaching 96.7% validation
accuracy with LDA as the strongest model. The manual R notebook required repeated debugging for
issues that were largely about session/data-loading state (header mismatches, factor levels,
inconsistent column naming) rather than R-language or package version issues per se. This
suggests that in R, at least in this case, code correctness was less of a bottleneck than
careful, consistent data handling — worth noting as a genuinely different failure mode than the
Python side's library-version drift.
