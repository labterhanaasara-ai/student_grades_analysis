# student_grades_analysis

Small pandas project to look at student grades from a class of 30. Calculates averages, finds the top/bottom scorers, and compares grades between genders.

## Files

- `student_grades_analysis.ipynb` - the analysis
- `students.csv` - the data (name, age, gender, math, english, final exam scores)

## What it does

- adds an average column (math + english + final exam) / 3
- finds who had the highest/lowest average
- finds who scored highest in math, english, and the final exam separately
- counts how many males/females are in the class
- compares average scores by gender
- sorts everyone by average, high to low
- lists anyone who's failing (average below 50)

## Running it

Just needs pandas:

```
pip install pandas
```

Then open `student_grades_analysis.ipynb` in Jupyter and run all cells.
