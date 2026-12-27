# TechMavericsTests

A complete, professional online examination website for **Database & MongoDB — Week 1 (Assessment 1)**, built using clean HTML5, CSS3, and vanilla JavaScript in a single, lightweight static architecture.

---

## 📋 Assessment Overview

- **Title:** Database & MongoDB — Week 1 (Assessment 1)
- **Total Questions:** 60 Multiple-Choice Questions
- **Total Marks:** 60 Marks (1 mark per correct answer)
- **Time Limit:** 45 Minutes (2700 seconds) live countdown
- **Pass Threshold:** 60% (36 / 60 Marks)
- **Negative Marking:** None (0 marks for incorrect or skipped answers)
- **Question Layout:** 4 options per question (A, B, C, D) with single choice selection

---

## 📚 Curriculum & Section Breakdown

The 60 questions are organized into 3 structured sections:

1. **Section 1 — Conceptual questions (Q1–Q30):**
   - Topic 1: Database fundamentals (Q1–Q4)
   - Topic 2: Database design (Q5–Q8)
   - Topic 3: MongoDB schema design (Q9–Q12)
   - Topic 4: Normalization (Q13–Q15)
   - Topic 5: MongoDB CRUD (Q16–Q18)
   - Topic 6: MongoDB operators (Q19–Q21)
   - Topic 7: Aggregation pipelines (Q22–Q25)
   - Topic 8: Indexing fundamentals (Q26–Q30)

2. **Section 2 — Application-oriented questions (Q31–Q50):**
   - Topic 1: Database fundamentals and design (Q31–Q34)
   - Topic 2: MongoDB CRUD and operators (Q35–Q40)
   - Topic 3: Aggregation pipelines (Q41–Q45)
   - Topic 4: Indexing and query performance (Q46–Q50)

3. **Section 3 — Debugging questions (Q51–Q60):**
   - Easy debugging (Q51–Q55)
   - Medium debugging (Q56–Q60)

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
- `total_marks`: "60"
- `score`: Total marks obtained (e.g., `52`)
- `percentage`: Percentage score (e.g., `86.7%`)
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
   git add index.html README.md
   git commit -m "Update exam to 60 questions and 45-minute timer"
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
