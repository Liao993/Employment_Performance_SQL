# Employee Performance Analysis with SQL

What actually relates to pay, performance and satisfaction at work? I used SQL to test common assumptions against 100,000 employee records. Several of them did not hold.

**Stack:** SQL · DuckDB · Python · Jupyter

![Employment overview](Employment.png)

## What I found

| Assumption | What the data shows |
| --- | --- |
| Education drives pay | Barely. Average monthly pay runs from 6,398 to 6,432 across all education levels. |
| Job title drives pay | Yes. Averages run from 4,545 for technicians to 7,799 for engineers. |
| Better performers earn more | Yes. Average pay rises at every step, from 5,422 at score 1 to 7,398 at score 5. |
| Overtime lowers satisfaction | No. The average is 3.00 with overtime and 2.97 without. |
| Remote work reduces sick days | No. The average stays between 6.97 and 7.04 days at every level of remote work. |
| More training lifts performance | No. There is no measurable relationship. |

Some department-level results look like patterns at first, but the gaps are tiny. I read them as noise. The even spread also suggests that the dataset was generated for practice, so treat this as a demonstration of method and not as evidence about real workplaces.

## What the analysis covers

The [notebook](employee_analysis.ipynb) has five sections: pay, work-life balance, engagement, resignation and retention, and diversity.

| SQL technique | Where I used it |
| --- | --- |
| Window averages and standard deviation | Finding salaries far from the norm for the same job and department |
| `RANK` and `ROW_NUMBER` | Comparing groups within each department |
| `LAG` | Year-over-year change in headcount |
| `COUNT(*) FILTER` | Counting new, current and leaving staff in one pass |
| Common table expressions | Breaking multi-step questions into readable parts |

**Why DuckDB?** It runs analytical SQL directly on a CSV file with no server to set up, which suits a dataset of this size.

## The data

Each row is one employee, with 20 columns covering role, pay, hours, training, satisfaction and resignation. There are nine departments and seven job titles.

![Dataset columns](data_info.png)

## Run it

```bash
git clone https://github.com/Liao993/Employment_Performance_SQL.git
cd Employment_Performance_SQL
pip install duckdb jupyter
jupyter notebook employee_analysis.ipynb
```

## Credit

The data is the [Employee Performance and Productivity dataset](https://www.kaggle.com/datasets/mexwell/employee-performance-and-productivity-data) on Kaggle.

---

Built by **Henry Liao**, data and analytics engineer. More projects on my [GitHub profile](https://github.com/Liao993), and I write about data and AI engineering on [Medium](https://medium.com/@lhungen).
