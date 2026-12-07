# Data Description: Student Placement

The file has **10,000 rows** and **12 columns**. There are no missing values. Exact duplicate rows: 0.

| Column | Type | Non-null | Values / range | Meaning |
|---|---|---|---|---|
| StudentID | integer | 10,000 | 1 to 10000 | Running student number. |
| CGPA | decimal | 10,000 | 6.5 to 9.1 | Cumulative grade point average. |
| Internships | integer | 10,000 | 0, 1, 2 | Number of internships completed. |
| Projects | integer | 10,000 | 0, 1, 2, 3 | Number of projects completed. |
| Workshops/Certifications | integer | 10,000 | 0, 1, 2, 3 | Number of workshops or certifications completed. |
| AptitudeTestScore | integer | 10,000 | 60 to 90 | Score on an aptitude test. |
| SoftSkillsRating | decimal | 10,000 | 3 to 4.8 | Soft skills rating. |
| ExtracurricularActivities | text | 10,000 | No, Yes | Whether the student took part in extracurricular activities (Yes or No). |
| PlacementTraining | text | 10,000 | No, Yes | Whether the student took placement training (Yes or No). |
| SSC_Marks | integer | 10,000 | 55 to 90 | Marks in the secondary school exam (SSC). |
| HSC_Marks | integer | 10,000 | 57 to 88 | Marks in the higher secondary exam (HSC). |
| PlacementStatus | text | 10,000 | NotPlaced, Placed | Outcome: Placed or NotPlaced. This is the column to predict. |

## Things to know before using it

- `PlacementStatus` is the target. Check how balanced the two classes are before choosing a metric.
- The ranges are narrow and evenly spread (for example CGPA only runs from 6.5 to 9.1), so the data looks tidy and evenly spread. Treat the findings as practice on this dataset, not as a statement about students in general.
