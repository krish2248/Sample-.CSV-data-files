# Sample CSV files

Small practice datasets for my [NumPy](https://github.com/krish2248/Numpy), [Pandas](https://github.com/krish2248/Pandas) and [Matplotlib](https://github.com/krish2248/Matplotlib) notebooks.

| File | Rows | Columns | Contents |
|---|---:|---:|---|
| `survey_results_public.csv` | 64,461 | 61 | Stack Overflow Developer Survey 2020 answers |
| `survey_results_schema.csv` | 85 | 2 | The question behind each survey column |
| `StudentsPerformance.csv` | 1,000 | 8 | Exam scores with student background |
| `data_science_student_marks.csv` | 497 | 8 | Marks by subject, with age and location |
| `Student_Marks.csv` | 100 | 3 | Courses taken, study time, marks. Good for a first regression |
| `Simple 100 Student Marks.csv` | 100 | 6 | Marks by subject |
| `Movieratingdata5.csv`, `Movieratingdata6.csv` | about 500 | 10 | Movie ratings, no header row |
| `Movieratingdata1.csv` to `Movieratingdata4.csv`, `Movierating_groupby.csv` | 10 to 12 | 5 to 6 | Tiny tables for merge and group-by practice |
| `Movieratingdata8.csv` | 9 | 4 | Budget and rating by genre and year |
| `saving.csv` | 5 | 4 | Dates and sales, for date parsing |

`Movieratingdata8 (1).csv`, `StudentsPerformance1.csv` and `survey_results_schema (1).csv` are exact copies.

```python
import pandas as pd

url = "https://raw.githubusercontent.com/krish2248/Sample-.CSV-data-files/main/Student_Marks.csv"
print(pd.read_csv(url).describe())
```

The survey data belongs to [Stack Overflow](https://survey.stackoverflow.co/) and is published under the Open Database License. I did not collect any of these files myself.
