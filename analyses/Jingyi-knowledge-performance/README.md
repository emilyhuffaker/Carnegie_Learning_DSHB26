# What Carries Across Mathematics Lessons?

**Jingyi Zhou · UW–Madison · Data Science in Human Behavior · Fall 2026**

This analysis examines how much a MATHstream assessment score tells us about a student's performance on other lessons. It asks whether scores vary across lessons after accounting for student differences, whether those differences persist within SkillStream and LessonStream, and how much evidence there is for students having particular strengths on specific lessons.

## Files and scope

This guide covers `analyses/Jingyi-knowledge-performance/` in the Carnegie Learning capstone repository. The other team analyses are independent.

| File | Purpose |
| --- | --- |
| `README.md` | Data requirements, setup, model comparisons, and checks against the report |
| `work_analysis.qmd` | Quarto source for the R analysis. Start here to inspect or run the code. |

## Required data

Obtain authorized access to the anonymized Carnegie Learning workbooks through the project team. Keep them and any student-level exports outside the public repository. The field names below use the cleaned R column names.

| Workbook | Unit | Fields used |
| --- | --- | --- |
| `attempt-data-anon.xlsx` | One assessment attempt | `userid_anon`, `attemptid`, `friendlyname`, `score`, `scoremaximum`, `createddate` |
| `caliper-bromp-data-anon-cleaned.xlsx` | One platform event | `student_id_anon`, `attempt_id`, `question_id` |

Several events can refer to one assessment attempt. Derive a single content grade per student and attempt before joining the two files. Check for conflicting mappings and verify that the join preserves the number of attempt rows. For middle-school content, C01, C02, and C03 correspond to grades 6, 7, and 8. These labels describe the material.

## Run the analysis

The commands below assume the folder layout above. The package list comes from the earlier analysis notebook. Check the setup and import chunks in `work_analysis.qmd` for any additional packages or updated paths.

1. Install R, Quarto, and optionally RStudio. In the R console, install the analysis and rendering packages.

   ```r
   install.packages(c(
     "knitr", "rmarkdown", "readxl", "janitor", "dplyr", "tidyr",
     "stringr", "ggplot2", "lme4", "pbkrtest"
   ))
   ```

2. Open `work_analysis.qmd`. Point the input paths at the two local workbooks. If the document defines a `data_dir` parameter, set it to their parent folder. Check that any output directory is writable and private.
3. Start a fresh R session and select **Render** in RStudio, or run these commands in a terminal from the repository root.

   ```sh
   cd analyses/Jingyi-knowledge-performance
   quarto render work_analysis.qmd --to html
   ```

4. Open the rendered HTML report. Check that the model comparisons and figures ran. If bootstrap tests are optional, enable them for the full analysis. Record the random seed and number of simulations. Use `sessionInfo()` in the document to capture package versions. Review convergence warnings and failed simulations before interpreting the tests.

## How the analysis works

- **Eligibility.** Keep scored LessonStream and SkillStream attempts with valid student and attempt IDs, a named lesson, a mapped grade, and a positive maximum score. Exclude missing scores. The variable `course` denotes a named lesson.
- **Figures.** For each student and lesson, keep the earliest eligible scored attempt by creation date. Plot the percentage of available points earned. Show adjusted averages with uncertainty by lesson, then plot paired scores for the two lessons with the most students in common.
- **Models.** Compare a student-only mixed model with one that also includes lesson and student-by-lesson random intercepts. Test the interaction separately by comparing the full model with one that already includes student and lesson intercepts. Within each stream, test whether adding a lesson intercept improves fit.
- **Scoring assumption.** A binomial model treats earned and unearned points as counts of successes and failures. Verify how partial credit and item weights work before interpreting these as counts of correct and incorrect responses.

## Checks against the capstone report

Use the counts below to check filtering before comparing model results. They apply to the first-attempt figures. The exploratory analysis of repeat participants used a separate sample of 49 attempts from 20 students.

| Check | Reported result |
| --- | --- |
| First eligible score per student and lesson | 111 records, 87 students, 17 lessons |
| Students represented in only one lesson | 67 of 87 |
| Largest overlap between two lessons | 5 students, for slope and y-intercept and scientific notation |
| Joint addition of lesson and student-by-lesson terms | Bootstrap p = .0098 |
| Lesson differences within each stream | SkillStream p = .011 and LessonStream p = .067 |
| Student-by-lesson term after accounting for students and lessons | No statistically significant improvement |

Bootstrap results can vary with the seed and number of successful simulations. The two within-stream tests do not directly compare the size of lesson differences between streams.

## How to build on this work

Start with a pair of lessons that require the same mathematical operation. Record which students completed both, identify which steps the videos demonstrated, and compare performance on new items that require those steps. With enough overlap, hold out one lesson for each student and test whether their previous scores improve predictions beyond the lesson average.
