# TechMavericsTests

A complete, professional online examination website for **HTML5 — Technical Assessment**, built using clean HTML5, CSS3, and vanilla JavaScript in a single, lightweight static architecture.

---

## 📋 Assessment Overview

- **Title:** HTML5 — Technical Assessment
- **Total Questions:** 40 Multiple-Choice Questions
- **Total Marks:** 40 Marks (1 mark per correct answer)
- **Time Limit:** 45 Minutes (2700 seconds) live countdown
- **Pass Threshold:** 60% (24 / 40 Marks)
- **Negative Marking:** None (0 marks for incorrect or skipped answers)
- **Question Layout:** 4 options per question (A, B, C, D) with single choice selection

---

## 📚 Curriculum & Section Breakdown

The 40 questions are organized into 2 structured sections:

1. **Section 1: Easy (Q1–Q20):**
   - HTML basics, document structure (`<!DOCTYPE html>`, `<head>`, `<title>`, `<body>`), headings (`<h1>`–`<h6>`), paragraphs, images (`<img>`, `src`), hyperlinks (`<a>`, `href`), lists (`<ul>`, `<li>`), line/thematic breaks (`<br>`, `<hr>`), tables (`<tr>`, `<td>`), semantic emphasis (`<strong>`), and forms/inputs (`<form>`, `type="password"`).

2. **Section 2: Medium (Q21–Q40):**
   - Accessibility (`alt`), link targets (`target="_blank"`), multimedia (`<video>`, `controls`), semantic layout (`<main>`, `<nav>`), form grouping (`<fieldset>`, `<legend>`), HTML5 input types & attributes (`type="date"`, `required`, `<label>`, `method`, `placeholder`, `<select>`, `<option>`), stylesheets & metadata (`<link rel="stylesheet">`, `<meta>`), script `defer`, `<svg>`, and `id` vs. `class`.

---

## ⚡ EmailJS Automated Grading Notifications

This project integrates the official **EmailJS Browser SDK** to automatically dispatch the candidate's graded scorecard to the examiner's configured inbox upon exam completion.

### EmailJS Credentials
- **Public Key:** `mUoANnPLdaqJ-6Frf`
- **Service ID:** `service_8xdq3zc`
- **Template ID:** `template_as501fp`

### Payload Parameters Dispatched:
- `student_name`: Candidate's legal name
- `exam_name`: "HTML5 — Technical Assessment"
- `total_marks`: "40"
- `score`: Total marks obtained (e.g., `34`)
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
   git add index.html README.md
   git commit -m "Update exam to HTML5 Technical Assessment (40 questions, 45 mins)"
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
