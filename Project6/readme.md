[README.md](https://github.com/user-attachments/files/37070133/README.md)
# Student Performance Dashboard -- Academic & Behavioral Insights

An interactive Power BI project for exploring student academic
performance, attendance, and behavioral patterns across classes,
sections, subjects, and terms.

## Project Overview

This dashboard brings academic, attendance, and behavioral information
together to support student-level and class-level analysis. It is
designed to help users identify performance patterns, review attendance,
understand behavior records, and explore individual student profiles.

**Tool:** Microsoft Power BI Desktop\
**Report file:** `Student_Performance_Dashboard.pbix`\
**Report canvas:** 1280 × 720 (16:9)\
**Theme:** Blue, teal, and light grey\
**Project duration:** 2.5--3 hours\
**Project marks:** 50

## Objectives

-   Analyse student scores by subject, class, exam type, and term.
-   Monitor attendance and absence patterns.
-   Understand the distribution and frequency of behavior records.
-   Compare student performance using performance categories.
-   Provide interactive filtering and student-level drillthrough.

## Dataset

The project brief specifies four CSV datasets:

  File               Main fields
  ------------------ -----------------------------------------------------
  `Students.csv`     StudentID, Name, Gender, Class, Section
  `Scores.csv`       StudentID, Subject, ExamType, Score, MaxScore, Term
  `Attendance.csv`   StudentID, Date, Status, Reason
  `Behavior.csv`     StudentID, Date, BehaviorType, Notes

The report model uses fact and dimension tables, including:

-   `Dim_Students`
-   `Dim_Date`
-   `Dim_PerformanceCategory`
-   `Fact_Scores`
-   `Fact_Attendance`
-   `Fact_Behavior`
-   `_Measures` (measure table)

The CSV source files are not included in this repository unless added
separately. Use the original project datasets when refreshing the
report.

## Dashboard Pages

The Power BI report contains the following visible report pages:

### 1. Overview

A summary of the student population and key academic, attendance, and
behavior indicators. It includes KPI cards and high-level comparisons.

### 2. Academic Analysis

Explores student scores across subjects, classes, terms, and exam types.
It includes performance comparisons and student score details.

### 3. Attendance Insights

Summarises attendance patterns, present and absent records, attendance
percentages, and absence reasons.

### 4. Behavioral Insights

Explores behavior records by type and time, including behavior
distribution and related summary indicators.

### 5. Student Profile

A drillthrough page for viewing an individual student's information and
related academic, attendance, and behavioral details.

### Tooltip Pages

The report also contains hidden tooltip pages: - `TT_Subject` -
`TT_Attendance` - `TT_Behavior`

These provide additional contextual information when users hover over
supported report visuals.

## Interactivity

The report is designed to support:

-   Slicers for Class, Section, Subject, and Term.
-   Cross-filtering between visuals.
-   Student-level drillthrough to the Student Profile page.
-   Report-page tooltips for subject, attendance, and behavior details.
-   Page navigation for moving between report sections.
-   Reset-filter and bookmark-based navigation where configured in the
    report.

## Key Measures and Calculations

The project brief requires the following calculations:

  -----------------------------------------------------------------------
  Measure / Field                     Purpose
  ----------------------------------- -----------------------------------
  `% Score`                           Score divided by MaxScore

  Average Score per Subject           Calculates the average score for
                                      each subject

  Attendance %                        Calculates the proportion of
                                      attendance marked Present

  Behavior Count per Type             Counts behavior records for each
                                      behavior type

  Performance Category                Classifies average percentage score
                                      into High, Medium, or Low using
                                      conditional logic
  -----------------------------------------------------------------------

The report also uses summary indicators such as total students, average
score percentage, attendance percentage, total behavior records, and
high-performing student count.

**Note:** The exact thresholds for High, Medium, and Low should be
checked in the DAX definitions in Power BI before interpreting the
categories.

## How to Open the Project

1.  Install or open **Microsoft Power BI Desktop**.
2.  Open `Student_Performance_Dashboard.pbix`.
3.  If Power BI prompts for data-source locations, update the paths to
    the supplied CSV files.
4.  Select **Refresh** to reload the data.
5.  Check that the visuals and measures update correctly.

## Suggested Validation Checks

Before presenting or submitting the report:

-   Confirm that all fact and dimension relationships are active and use
    the intended keys.
-   Check data types, missing values, and duplicate StudentIDs where
    appropriate.
-   Validate the DAX calculations for score percentage and attendance
    percentage.
-   Confirm the High / Medium / Low performance thresholds.
-   Test all slicers and visual interactions.
-   Test the Student Profile drillthrough.
-   Test each report-page tooltip.
-   Verify conditional formatting: green for scores above 80% and red
    for scores below 40%, as required by the project brief.
-   Confirm that all pages display correctly after refreshing the data.

## Deliverables

-   `Student_Performance_Dashboard.pbix` -- interactive Power BI report.
-   `README.md` -- project overview, page descriptions, dataset details,
    and usage notes.
-   Optional: short documentation describing insights found in the data.

## Evaluation Criteria

  Component                            Marks
  --------------------------------- --------
  Data Modeling & Cleaning                10
  DAX Calculations                        10
  Visualizations & Storytelling           15
  Slicers, Filters & Drillthrough         10
  Optional Features                        5
  **Total**                           **50**

## Author

**Name:** Pranjali Pandya 
**Course / Department:** Btech in Bioinformatics

