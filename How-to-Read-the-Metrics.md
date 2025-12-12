# 📊 Understanding the Data

The DTU Course Analyzer injects a statistics box into every course page. Here is a breakdown of exactly what each number means and how it is calculated.

---

## 1. Average Grade (Gennemsnit)
This is the historical average grade for the course, calculated across all available past exams. It uses the Danish 7-step scale:
* **Scale:** -3, 00, 02, 4, 7, 10, 12.
* **Interpretation:**
    * **> 9.0:** Very high average. Students generally perform well.
    * **~ 7.0:** Standard performance.
    * **< 4.0:** Low average. The exam is historically difficult.

## 2. Pass Percent (Beståelsesprocent)
The percentage of registered students who actually passed the exam.
* **Significance:** This is often the best indicator of "risk." A course might have a decent average grade (e.g., 7.0) but a low pass rate (e.g., 60%), meaning those who pass do well, but many fail.
* **📉 Warning Sign:** If this is below **75-80%**, be prepared for a high failure rate.

## 3. Workload (Arbejdsbelastning)
This score comes directly from student course evaluations ("Hvor stor var arbejdsbelastningen?").
* **Scale:** 1 (Very Low) to 5 (Very High).
* **2.5:** The "Standard" workload. Matches the ECTS points perfectly.
* **> 4.0:** **Heavy.** Expect to spend significantly more time than the ECTS points suggest.
* **< 2.0:** **Light.** The course generally requires less time than average.

## 4. 🍺 Lazyscore
Our custom, fan-favorite metric. It helps you find courses that offer the "Best Bang for your Buck."
* **The Formula:** It rewards courses with **High Grades** and **Low Workload**.
* **100%:** The ultimate "Lazy" course (Easy ECTS, High Grades).
* **0%:** The ultimate "Grind" (Very hard work, Low Grades).

## 5. Course Rating (Quality Score)
Based on the student evaluation question: "Overall, I think the course was good."
* **Unit:** Percentile.
* **Interpretation:** A score of **90%** means this course is rated higher than 90% of all other courses at DTU.

---

## 🟢 Color Coding
We use a dynamic color scale to help you scan quickly:
* **Green:** Excellent stat (e.g., High Grade, High Pass Rate, Low Workload).
* **Yellow:** Average / Neutral.
* **Red:** Warning / Difficult (e.g., Low Pass Rate, Very High Workload).