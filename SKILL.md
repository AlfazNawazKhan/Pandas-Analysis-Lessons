---
name: pandas-analysis-lessons
description: Creates beginner-friendly pandas lessons as Jupyter notebooks (.ipynb), one per topic, covering loading and inspecting data, cleaning missing values and duplicates, filtering and sorting, groupby and aggregation, merging and joining tables, and pivot tables and summaries. Use this whenever the user asks to learn pandas, wants a pandas lesson or exercise, asks for a Jupyter notebook for data analysis, or mentions teaching or practicing groupby, merge, pivot_table, or data cleaning in Python, even if they only say "teach me pandas" or "make a lesson on dataframes".
---

# Pandas Analysis Lessons

This skill writes one Jupyter notebook per lesson for a learner who is a complete beginner to pandas. Each notebook explains a concept in plain language, shows it in code, and ends with practice exercises and their answers.

## Lesson topics

Only create lessons for these six topics, unless the user asks for another one:

1. Loading and inspecting data
2. Cleaning missing values and duplicates
3. Filtering and sorting
4. groupby and aggregation
5. Merging and joining tables
6. Pivot tables and summaries

If the user asks for the whole course, make the six notebooks in the order above. Each notebook should be usable on its own.

## Level

The learner is a complete beginner to pandas. Assume they know what a Python variable and a list are, and nothing more. Define each new word (DataFrame, index, column, NaN) the first time it appears. Introduce one idea at a time. Avoid jargon such as "vectorised" or "method chaining" unless the lesson explains it.

## Example data

Every notebook uses a DataFrame with about 20 rows, each row a person or record with several columns of detail. Include a `division` column whose values are Bangladeshi divisions, such as Rajshahi, Khulna, Barishal, Dhaka, Chattogram, Sylhet, Rangpur, and Mymensingh. Keep the same example dataset across the lessons where it makes sense, so the learner sees the same names and divisions again. Make the data realistic: include a few missing values and duplicate rows in the cleaning lesson, and keep the rest of the lessons clean enough to focus on the new idea.

## Notebook structure

Each notebook has this order of cells:

1. **Title and goal**: one markdown cell with the lesson title and one sentence on what the learner will be able to do after it.
2. **Concept**: a short markdown explanation in plain language, with no more than three short paragraphs.
3. **Worked example**: code cells that build or load the example data and then demonstrate the concept, with the output shown.
4. **Try it**: two to three practice exercises in markdown, each with a blank code cell below it.
5. **Answers**: the solutions in code cells, each preceded by a short markdown line saying which exercise it answers.
6. **Recap**: a bullet list of the three to five things to remember.

## Code style

Every code line that is not obvious gets an inline comment with a hashtag-style explanation. Write comments as short phrases, not full sentences:

```python
import pandas as pd  # load the pandas library and use the short name pd

df = pd.read_csv("students.csv")  # read a CSV file into a DataFrame called df
df.head()  # show the first 5 rows so you can check the data
```

Keep each code cell to about 10 lines or fewer, so the learner can run and check one step at a time.

## Building the notebook

Write the notebook as a valid `.ipynb` file using `nbformat`. Build a list of cells, where markdown cells are text and code cells contain the code, then save the file. Name each file with the lesson number and topic, for example `/mnt/user-data/outputs/pandas-lessons/01-loading-and-inspecting-data.ipynb`.

```python
import nbformat as nbf  # library for creating notebook files

nb = nbf.v4.new_notebook()  # start an empty notebook
nb.cells = [  # list of cells that make up the lesson
    nbf.v4.new_markdown_cell("# Lesson 1: Loading and inspecting data"),  # title cell
    nbf.v4.new_code_cell("import pandas as pd  # load pandas"),  # code cell
]
nbf.write(nb, "/mnt/user-data/outputs/pandas-lessons/01-loading-and-inspecting-data.ipynb")  # save the notebook
```

Before presenting a notebook, check that it opens and that every code cell runs in order from top to bottom. Run it with `nbconvert --execute` if available, or run the code cells in a Python process to confirm there are no errors. Keep the outputs in the notebook so the learner can see the results even without running it.

## Presenting the files

Save all notebooks in `/mnt/user-data/outputs/pandas-lessons/`, then present them with `present_files`. In the reply, give one line per notebook with its name and what it covers, and say which lesson is recommended first.

## Quality checks

- Every code cell runs without error, in order.
- Every exercise has an answer, and every answer produces the output the exercise asks for.
- Every new term is defined the first time it is used.
- The example data has about 20 rows and a `division` column.
- No lesson uses a pandas feature that a later lesson is needed to explain.

## Edge cases

- **The user asks for a lesson on something outside the six topics**: offer to add it as a new topic, and do not create it silently.
- **The user has their own CSV**: use their data in the worked example only if they share it, and keep the exercises on the same data.
- **The user asks for a chat-only lesson**: give the concept and one example in markdown in the reply, and offer the notebook as an option.
