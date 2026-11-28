# Student Performance Dashboard -- Academic & Behavioral Insights

**Author:** Armin Khareghat\
**Tool:** Microsoft Power BI Desktop\
**Report pages:** 3

## 1. Project Overview

The Student Performance Dashboard is an interactive Power BI report for
exploring students' academic scores, attendance, and behavior records
across classes, sections, subjects, and terms.

### Objectives

-   Import and prepare four CSV datasets.
-   Create relationships using `StudentID`.
-   Build DAX measures for scores, attendance, and behavior.
-   Create report pages with KPI cards, charts, and detail tables.
-   Support student-level analysis and report navigation.
-   Document the project for GitHub submission.

## 2. Dataset Description

  -----------------------------------------------------------------------
  CSV file                Main columns            Purpose
  ----------------------- ----------------------- -----------------------
  `Students.csv`          `StudentID`, `Name`,    Student master details
                          `Gender`, `Class`,      
                          `Section`               

  `Scores.csv`            `StudentID`, `Subject`, Academic scores
                          `ExamType`, `Score`,    
                          `MaxScore`, `Term`      

  `Attendance.csv`        `StudentID`, `Date`,    Attendance records
                          `Status`, `Reason`      

  `Behavior.csv`          `StudentID`, `Date`,    Behavior records
                          `BehaviorType`, `Notes` 
  -----------------------------------------------------------------------

### Suggested GitHub folder structure

``` text
Student_Performance_Dashboard/
├── README.md
├── Student_Performance_Dashboard.pbix
├── Students.csv
├── Scores.csv
├── Attendance.csv
├── Behavior.csv
└── Screenshots/
    ├── page-1-academic-overview.png
    ├── page-2-behavioral-analysis.png
    └── page-3-student-profile.png
```

Keep the CSV files with the PBIX if the report uses local file paths.
Update source paths when opening the project on another computer.

## 3. Data Cleaning and Modeling

Data is imported through Power BI's Text/CSV connector and prepared in
Power Query.

### Cleaning checklist

-   Review and standardize column names.
-   Set appropriate text, numeric, and date data types.
-   Check blank rows, errors, and missing values.
-   Review missing score values before deciding how to handle them.
-   Ensure `StudentID` uses compatible data types across all tables.

### Relationship model

Use `Students` as the student lookup table. Create one-to-many
relationships from `Students[StudentID]` to the matching `StudentID`
columns in `Scores`, `Attendance`, and `Behavior`.

``` mermaid
flowchart TD
    S["Students<br/>StudentID, Name, Gender, Class, Section"]
    SC["Scores<br/>StudentID, Subject, ExamType, Score, MaxScore, Term"]
    A["Attendance<br/>StudentID, Date, Status, Reason"]
    B["Behavior<br/>StudentID, Date, BehaviorType, Notes"]
    S -->|"1 to many: StudentID"| SC
    S -->|"1 to many: StudentID"| A
    S -->|"1 to many: StudentID"| B
```

**Validation:** Confirm `Students[StudentID]` is unique and is on the
one side of each relationship. If it contains duplicates, resolve them
before creating one-to-many relationships.

## 4. DAX Measures

Create the following measures in the indicated tables. Column names must
match the imported model.

### 4.1 Percentage Score --- `Scores`

``` dax
% Score =
DIVIDE(
    SUM(Scores[Score]),
    SUM(Scores[MaxScore]),
    0
)
```

Format as Percentage.

### 4.2 Average Score --- `Scores`

``` dax
Average Score =
AVERAGE(Scores[Score])
```

### 4.3 Attendance Percentage --- `Attendance`

``` dax
Attendance % =
DIVIDE(
    CALCULATE(
        COUNTROWS(Attendance),
        Attendance[Status] = "Present"
    ),
    COUNTROWS(Attendance),
    0
)
```

Format as Percentage. This calculation treats each attendance row as one
attendance record.

### 4.4 Behavior Count --- `Behavior`

``` dax
Behavior Count =
COUNTROWS(Behavior)
```

### 4.5 Performance Category --- `Scores`

``` dax
Performance Category =
SWITCH(
    TRUE(),
    [% Score] >= 0.80, "High",
    [% Score] >= 0.40, "Medium",
    "Low"
)
```

The measure classifies percentage scores as High (80% or above), Medium
(40% to below 80%), or Low (below 40%), based on the current visual
filter context.

### 4.6 Total Students --- `Students`

``` dax
Total Students =
DISTINCTCOUNT(Students[StudentID])
```

## 5. Report Pages and Visualizations

### Page 1 --- Academic Overview

**Purpose:** Summarize student count, attendance, scores, and academic
performance.

  -----------------------------------------------------------------------
  Visual                              Fields / measure
  ----------------------------------- -----------------------------------
  KPI --- Total Students              `[Total Students]`

  KPI --- Attendance %                `[Attendance %]`

  KPI --- Average Score               `[Average Score]`

  Bar chart --- Average Scores by     `Scores[Subject]`,
  Subject and Class                   `[Average Score]`,
                                      `Students[Class]`

  Line chart --- Performance Trend by `Scores[Term]`, `[Average Score]`,
  Term                                optionally `Scores[Subject]` as
                                      legend

  Donut chart --- Behavior Types      `Behavior[BehaviorType]`,
  Distribution                        `[Behavior Count]`

  Student-wise score table            Student details, subject, score,
                                      maximum score, `% Score`
  -----------------------------------------------------------------------

The exam instructions specify conditional formatting for the score
table: green for scores above 80% and red for scores below 40%.

### Page 2 --- Behavioral Analysis

**Purpose:** Explore attendance and behavior records.

  -----------------------------------------------------------------------
  Visual                              Fields / measure
  ----------------------------------- -----------------------------------
  KPI --- Attendance %                `[Attendance %]`

  KPI --- Behavior Records            `[Behavior Count]`

  Donut chart --- Behavior Types      `Behavior[BehaviorType]`,
  Distribution                        `[Behavior Count]`

  Attendance status chart             `Attendance[Status]`, count of
                                      attendance records

  Attendance details table            `Attendance[StudentID]`, date,
                                      status, reason
  -----------------------------------------------------------------------

### Page 3 --- Student Profile

**Purpose:** Present an individual student's academic, attendance, and
behavior details.

  Visual                 Fields
  ---------------------- ---------------------------------------------------------
  Student information    StudentID, Name, Gender, Class, Section
  Academic performance   Subject, ExamType, Score, MaxScore, `% Score`
  Attendance history     Date, Status, Reason
  Behavior history       Date, BehaviorType, Notes
  KPI cards              `[Average Score]`, `[Attendance %]`, `[Behavior Count]`

The page is intended to be opened through a StudentID drillthrough
action. Add `Students[StudentID]` to the Drill-through filters well and
test that the selected student's records are filtered correctly.

## 6. Interactivity

The exam specification requests: - **Slicers:** Class, Section, Subject,
and Term. - **Drillthrough:** Individual student profile. -
**Tooltips:** Mini charts or metrics. - **Bookmarks:** Switch between
Academic and Behavioral views.

### Interaction flowchart

``` mermaid
flowchart TD
    R["Open Power BI Report"]
    R --> P1["Academic Overview"]
    R --> P2["Behavioral Analysis"]
    P1 --> F["Apply Class, Section, Subject, or Term slicers"]
    P1 --> D["Select a student record"]
    D --> DP["Drillthrough to Student Profile"]
    P2 --> T["Explore attendance and behavior visuals"]
    P1 --> BM["Bookmark navigation"]
    BM --> P2
    DP --> P1
```

### Drillthrough setup

1.  Open the `Student Profile` page.
2.  Add `Students[StudentID]` to the Drill-through filters well.
3.  Enable **Keep all filters** if appropriate.
4.  Right-click a student row or data point on another page.
5.  Select **Drill through → Student Profile**.
6.  Confirm the profile visuals show only the selected student's data.

### Bookmark setup

1.  Configure the Academic view and add a bookmark named
    `Academic View`.
2.  Configure the Behavioral view and add a bookmark named
    `Behavioral View`.
3.  Add buttons and assign the corresponding bookmark actions.
4.  Test both buttons.

### Tooltip setup

Create a tooltip page, enable **Allow use as tooltip** in page
information, add relevant KPI cards or a small chart, and assign the
tooltip page to the required visual.

## 7. End-to-End Workflow

``` mermaid
flowchart TD
    A["Start Project"]
    B["Load four CSV datasets"]
    C["Clean data in Power Query"]
    D["Create StudentID relationships"]
    E["Create DAX measures"]
    F["Build Academic Overview"]
    G["Build Behavioral Analysis"]
    H["Build Student Profile and Drillthrough"]
    I["Add slicers, tooltips, bookmarks"]
    J["Validate visuals and filters"]
    K["Save PBIX and project files"]
    L["Upload to GitHub"]
    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L
```

## 8. Final Submission Checklist

-   [ ] All four CSV files are loaded.
-   [ ] Data types, blank rows, errors, and missing values are reviewed.
-   [ ] Relationships use the correct `StudentID` keys.
-   [ ] Required DAX measures return sensible results.
-   [ ] Page 1 contains the required academic visuals and KPI cards.
-   [ ] Page 2 contains attendance and behavior analysis.
-   [ ] Page 3 is tested using an individual StudentID drillthrough.
-   [ ] Class, Section, Subject, and Term slicers are configured.
-   [ ] Tooltips and bookmarks are configured and tested.
-   [ ] Conditional formatting is applied to the student score table.
-   [ ] The PBIX file opens and refreshes successfully.
-   [ ] README, PBIX, datasets, and screenshots are included in GitHub.

## 9. Screenshots

Save the report images in the `Screenshots/` folder using these
filenames:

``` markdown
![Academic Overview](Screenshots/page-1-academic-overview.png)
![Behavioral Analysis](Screenshots/page-2-behavioral-analysis.png)
![Student Profile](Screenshots/page-3-student-profile.png)
```

## 10. Tools and Technologies

-   Microsoft Power BI Desktop
-   Power Query
-   DAX (Data Analysis Expressions)
-   CSV datasets
-   Git and GitHub
-   Mermaid flowcharts

## 11. Author

**Armin Khareghat**

*Student Performance Dashboard --- Academic & Behavioral Insights.*

------------------------------------------------------------------------

*This README describes the project and intended report functionality.
Verify each relationship, measure, slicer, tooltip, bookmark, and
drillthrough action in the final `.pbix` file before submission.*
