We used **"AI Usage and Student Academic Performance Analysis"** from [Kaggle](https://www.kaggle.com/datasets/ranaghulamnabi/ai-usage-and-student-academic-performance-analysis/data) (`ai_student_impact_dataset.csv`): **50,000 students**, **16 columns**, no missing values in the columns we used.

| Group | Columns | Used? |
|---|---|---|
| Student information | `Major_Category` (STEM, Medical, Business, Humanities, Arts), `Year_of_Study` (Freshman → Graduate) | Yes |
| Academic performance | `Pre_Semester_GPA`, `Post_Semester_GPA`, `Skill_Retention_Score` (0–100) | Yes |
| AI usage behavior | `Weekly_GenAI_Hours`, `Primary_Use_Case`, `Prompt_Engineering_Skill`, `Tool_Diversity`, `Paid_Subscription`, **`Perceived_AI_Dependency`** | Dependency only, as the **outcome** |
| Study habits | `Traditional_Study_Hours` | Yes |
| Institutional & psychological | `Institutional_Policy` (Encouraged / Allowed With Citation / Strict Ban), `Anxiety_Level_During_Exams` (1–10), `Burnout_Risk_Level` (Low / Medium / High) | Yes |

**Outcome:** `Perceived_AI_Dependency`, a 1–10 self-rating (mean 3.50, median 3).

**Why we left out the other AI-usage columns:** hours of AI use, number of tools and prompting skill are close to being measures of dependency themselves, so predicting dependency from them would be circular. They are also not things a school would normally know about a student.

## Pre-processing

| Step | What we did | Why |
|---|---|---|
| Major | STEM=0, Medical=1, Business=2, Humanities=3, Arts=4 | Roughly ordinal data, seeing as the years progress one after the other. |
| Year | Freshman=1 … Graduate=5 | Year has a natural order |
| Burnout & policy | Linear regression and gradient boosting: yes/no indicator columns (baselines: Low burnout, Encouraged policy). Random forest: one ordered column (0, 1, 2) | Indicators give each level its own effect in a linear model; trees can split an ordered column at any level |
| GPA change | `Post_Semester_GPA − Pre_Semester_GPA` | Separates how strong a student was from how their semester went |
| Anxiety term | `(anxiety − 8)²` if anxiety ≥ 8, else 0 (linear regression) | Lets the anxiety effect curve upward at the top of the scale |
| Split | 80% training (40,000) / 20% test (10,000) | Measures performance on students the model never saw |

Code: the encoding cells are at the top of each notebook in our [repository](https://github.com/ElectricTubaphone/CSE2600_Group_Project).

## Why the data is relevant and believable

**Relevant:** it has a dependency score, the school's AI policy, and psychological and academic measures for the same 50,000 students, which is exactly what our question needs. The size lets even small effects be estimated precisely.

**Believable:** values stay in realistic ranges (GPAs between 1.0 and 4.0, study hours between 1 and 36 per week), and GPA changes modestly over a semester (standard deviation 0.19), as it would for real students.

**Caution:** Kaggle does not say how the data was collected, and the round row count, consecutive IDs and complete columns suggest it may be **simulated**. Dependency, anxiety and burnout are also **self-reported**. We treat our findings as hypotheses to test on documented survey data.