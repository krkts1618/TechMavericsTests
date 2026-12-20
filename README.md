# TechMavericsTests

A complete, professional online examination website for **Database & MongoDB — Week 1 (Assessment 1)**, built using clean HTML5, CSS3, and vanilla JavaScript in a single, lightweight static architecture.

---

## 📋 Assessment Overview

- **Title:** Database & MongoDB — Week 1 (Assessment 1)
- **Total Questions:** 40 Multiple-Choice Questions
- **Total Marks:** 100 Marks (2.5 marks per correct answer)
- **Time Limit:** 90 Minutes (5400 seconds) live countdown
- **Pass Threshold:** 60% (60.0 Marks / 24 correct answers)
- **Negative Marking:** None (0.0 marks for incorrect or skipped answers)
- **Question Layout:** 4 options per question (A, B, C, D) with single choice selection

---

## 📚 Curriculum & Section Breakdown

The 40 questions are organized into 7 core technical sections:

1. **Database Fundamentals (Q1–Q6):**
   - RDBMS table-based relationships and document-oriented NoSQL (`MongoDB`)
   - SQL vs. NoSQL data modeling differences
   - OLTP transactional workloads
   - ACID Atomicity guarantees and choosing MongoDB for flexible task metadata

2. **Database Design (Q7–Q12):**
   - Entities, attributes, and ER diagram cardinality
   - Primary keys vs. foreign keys
   - One-to-many ownership (`User` -> `Workspace`) and many-to-many join tables (`Membership`)

3. **MongoDB Schema Design (Q13–Q18):**
   - `_id` primary identifier and BSON binary document representation
   - Embedding vs. referencing decisions (bounded data vs. continuously growing comment histories)
   - Modeling many-to-many relationships with a `Membership` collection

4. **Normalization (Q19–Q23):**
   - Reducing redundancy and improving data integrity
   - 1NF (atomic values), 2NF (no partial dependencies), 3NF (no transitive dependencies)
   - Preventing update anomalies

5. **MongoDB CRUD Operations (Q24–Q29):**
   - `find()`, `insertMany()`, `updateOne()`, `deleteMany()`
   - Field projections (`_id: 0`) and descending sorting (`sort({ createdAt: -1 })`)

6. **MongoDB Operators (Q30–Q34):**
   - Query operators (`$in`, `$or`)
   - Update operators (`$set`, `$push`, `$pull`)

7. **Aggregation Pipelines (Q35–Q40):**
   - Pipeline stages: `$match`, `$group`, `$project`, `$lookup`, `$facet`
   - Grouping and counting tasks by status with `$sum`

---

## ⚡ EmailJS Automated Grading Notifications

This project integrates the official **EmailJS Browser SDK** to automatically dispatch the candidate's graded scorecard to the examiner's configured inbox upon exam completion.

### EmailJS Credentials
- **Public Key:** `mUoANnPLdaqJ-6Frf`
- **Service ID:** `service_8xdq3zc`
- **Template ID:** `template_as501fp`

### Payload Parameters Dispatched:
- `student_name`: Candidate's legal name
- `exam_name`: "Database & MongoDB — Week 1 (Assessment 1)"
- `total_marks`: "100"
- `score`: Total marks obtained (e.g., `85.0`)
- `percentage`: Percentage score (e.g., `85.0%`)
- `status`: `"PASSED"` or `"FAILED"`
- `correct_answers`: Correct response count
- `incorrect_answers`: Incorrect response count
- `unanswered_questions`: Skipped question count
- `submission_time`: Formatted timestamp
- `topic_breakdown`: Section-by-section performance breakdown
- `message`: Complete plaintext summary for standard email templates

---

## 🚀 Deployment Instructions for Vercel

Because this application is a lightweight, zero-dependency static site consisting of an `index.html` file, it can be deployed to Vercel in seconds with zero build configuration.

### Option A: Deploy via GitHub (Recommended)
1. Push this repository to GitHub:
   ```bash
   git remote add origin https://github.com/krkts1618/TechMavericsTests.git
   git push -u origin main
   ```
2. Go to **[vercel.com](https://vercel.com)** and sign in with GitHub.
3. Click **"Add New..."** > **"Project"**.
4. Select the **`TechMavericsTests`** repository from your GitHub repository list.
5. In the **Configure Project** screen:
   - **Framework Preset:** Leave as `Other` (or static).
   - **Root Directory:** `./`
   - **Build Command:** Leave blank (no build step required).
   - **Output Directory:** Leave blank (or `./`).
6. Click **"Deploy"**.
7. Vercel will instantly generate a live production URL.

---

## 💻 Local Usage
To view and take the exam locally, open `index.html` in any modern web browser:
```bash
# In Windows PowerShell
Start-Process index.html
```
