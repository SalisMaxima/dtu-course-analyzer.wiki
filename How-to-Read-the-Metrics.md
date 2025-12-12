# 📊 Understanding the Data

The DTU Course Analyzer uses **Percentiles** for most metrics. This means the numbers tell you how a course compares to *all other courses* at DTU.

### 1. Average Grade (Gennemsnit)
* **Type:** Raw Value (-3 to 12 scale).
* **What it means:** The historical average grade from past exams.
* **Note:** The dashboard also calculates an "Average Grade Percentile" (`avgp`), ranking the course against others (e.g., 90% means the grade is in the top 10% of all courses).

### 2. Percent Passed (Beståelsesprocent)
* **Type:** Raw Value (0-100%).
* **What it means:** The percentage of registered students who actually passed the exam.
* **Interpretation:** A low number (< 80%) indicates a high risk of failing.

### 3. Workload Score
* **Type:** **Percentile** (0-100).
* **How it works:** The code inverts the student evaluations so that **Less Work = Higher Score**.
* **How to read it:**
    * **High Score (e.g., 90%):** The course is **Very Light**. It requires less work than 90% of other courses.
    * **Low Score (e.g., 10%):** The course is **Very Heavy**. It requires more work than 90% of other courses.
    * *Think of this as a "Lightness Score".*

### 4. 🍺 Lazyscore
* **Type:** **Percentile** (0-100).
* **The Formula:** `Pass Rate Percentile` + `Workload Score`.
* **How to read it:**
    * **100%:** The "Holy Grail." High pass rates combined with a very light workload.
    * **0%:** The "Grind." High failure rates combined with a very heavy workload.

### 5. Course Rating (Quality Score)
* **Type:** **Percentile** (0-100).
* **Source:** Student evaluations ("Overall, I think the course was good").
* **How to read it:**
    * **90%:** Students rated this course higher than 90% of all other courses at DTU.
    * **50%:** Average satisfaction.

---

## 🟢 Color Coding Legend
The extension uses a dynamic color scale based on these percentiles:
* **Green:** High Percentile (Good grades, High satisfaction, **Light** workload).
* **Red:** Low Percentile (Low grades, Low satisfaction, **Heavy** workload).