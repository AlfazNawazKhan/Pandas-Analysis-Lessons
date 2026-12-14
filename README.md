# Pandas Analysis Lessons

A Claude skill that creates beginner-friendly pandas lessons as Jupyter notebooks. Each notebook teaches one topic, with a worked example, practice exercises, answers, and a recap.

It is written for a complete beginner to pandas, and it uses realistic example data with a `division` column (Rajshahi, Khulna, Barishal, and so on).

## What it produces

One `.ipynb` file per lesson:

1. Loading and inspecting data
2. Cleaning missing values and duplicates
3. Filtering and sorting
4. groupby and aggregation
5. Merging and joining tables
6. Pivot tables and summaries

Each notebook has a goal, a short plain-language explanation, a worked example with output, two or three exercises, answers, and a recap.

## Requirements

- Claude with skills enabled.
- Jupyter Notebook, JupyterLab, VS Code, or Google Colab to open the `.ipynb` files.
- Python with `pandas` installed, if you want to run the notebooks on your own computer:

```bash
pip install pandas jupyter  # install pandas and Jupyter for running the lessons
```

## Installing the skill

1. Download `SKILL.md` and keep it in a folder named `pandas-analysis-lessons`.
2. Add the folder as a skill in your Claude settings, or upload it where your team manages skills.
3. Start a new chat, so the skill is loaded.

## Using the skill

- To get one lesson: "Make a pandas lesson on groupby."
- To get the whole course: "Make all six pandas lessons."
- To use your own data: upload a CSV file and say "Use this file for the lesson."

## Running a notebook

1. Open the notebook in Jupyter or Colab.
2. Run the cells from top to bottom, using **Shift + Enter**.
3. Try the exercises in the blank cells before you look at the answers.

## Suggested order

Start with lesson 1 and go in order. Lessons 4 to 6 build on the cleaning and filtering from lessons 2 and 3.

## Limits

- The example data is fictional. It is for learning, not for real analysis.
- The lessons use only the most common pandas functions, so they do not cover every option.
- Always check the output of an exercise yourself, instead of only reading the answer.

## Feedback

If a lesson is unclear or an answer does not match its exercise, say so in the chat and ask for a corrected notebook.
