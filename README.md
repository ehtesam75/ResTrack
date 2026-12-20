# ResTrack - Student Result Tracking & Analysis System

<div align="center">

![ResTrack Logo](static/icons/ResTrack-192x192.png)

**Record, analyze, and visualize student exam performance, with live timed exams and a points-based reward system.**

[![Django](https://img.shields.io/badge/Django-5.1.4-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

[Features](#-features) • [Live Exams](#-live-exam-center) • [Grading & Points](#-grading--points) • [Rankings](#-rankings--leaderboards) • [Quick Start](#-quick-start) • [Deployment](#-deployment--caching)

</div>

## 🎯 Overview

**ResTrack** turns grade tracking into an engaging, gamified experience. Teachers record results, run live timed exams, and review analytics. Students see their progress, rankings, and points, and earn rewards for strong performance. Teacher and student roles get separate interfaces with matching permissions.

## ✨ Features

### For Teachers

- **Live Exam Center**: schedule online or offline exams with custom duration and countdown timers, grant bonus time, view student submissions with attempt tracking, and manage question paper PDFs
- **Dashboard & Analytics**: real-time overview, grade distribution, subject performance, and trend analysis
- **Student Management**: create accounts, edit profiles and class info, and track individual progress
- **Exam Entry**: record single results or bulk-upload via CSV, with optional question paper PDF
- **Subject Organization**: create and manage subjects with performance tracking
- **Points Management**: track lifetime points, points spent, and withdrawals
- **Leaderboards**: overall, subject-wise, and monthly rankings
- **Custom Grading**: adjustable CQ and MCQ grading scales

### For Students

- **Exam Participation**: join online or offline exams with a live countdown, submit answer sheets, and get automatic timer extensions when bonus time is granted
- **Exam Documents**: look up any exam by ID to get its question paper and marked answer paper
- **Personal Dashboard**: performance metrics, rankings, and points balance (earned, spent, remaining)
- **Progress & Subject Analysis**: improvement charts over time, breakdowns by subject and exam type, and comparison with class averages
- **Achievements**: monthly wins, subject tops, and excellence rate
- **Mobile Access**: full functionality on smartphones

### Platform

- Role-based authentication (Teacher / Student)
- Live exam status and timers via AJAX polling with automatic page reload on status change
- PDF upload and access for question papers and answer sheets
- Interactive Chart.js visualizations
- Advanced filtering by student, subject, date, and more
- Responsive UI built with Tailwind CSS
- Installable as a Progressive Web App (PWA)

## 🛠️ Technology Stack

| Layer | Technologies |
|-------|--------------|
| **Backend** | Django 5.1.4, Django ORM with custom model methods, Django auth, PostgreSQL (production) / SQLite (development) |
| **Frontend** | Tailwind CSS 3.4, Chart.js, Lucide Icons, Font Awesome, Vanilla JS |
| **Hosting & Storage** | Render (web service), Neon PostgreSQL, WhiteNoise (static files), Cloudinary (media), python-dotenv |

## ⏱️ Live Exam Center

### Exam Status Flow

**Upcoming** → **Running** → **Submission** *(online only)* → **Finished**

### Creating an Exam (Teachers)

Go to **Exam Center** → **Create New Exam** and fill in:

| Field | Notes |
|-------|-------|
| Exam ID | Unique identifier students use to find the exam |
| Class & Subject | Chosen from your existing subjects |
| Mode / Type | Online or Offline / CQ or MCQ |
| Date & Time | When the exam starts |
| Duration | Writing time in minutes |
| Submission Window | Online only: time for students to upload answers |
| Question Paper | Online only: PDF, required, max 1 MB |

**Teacher controls**
- Grant bonus time during a running exam or the submission window (1-10 minutes per grant)
- Monitor the live countdown and participant list
- Download student submissions once an online exam finishes

**Limits**
- At most 3 active (non-finished) exams at a time
- Only upcoming exams can be edited or deleted

### Taking an Exam (Students)

Open **Exam Center**, find your exam by ID or from the list, and click **View Exam**. The countdown runs live, shows elapsed time, extends automatically with bonus time, and reloads the page when the status changes.

- **Online:** view the question paper while the exam is **Running**, write your answers on paper, then upload your answer sheet during **Submission** (PDF, ZIP, or RAR, max 10 MB). You get up to 3 attempts, and the latest one is final.
- **Offline:** attend in person at the scheduled time. The timer helps you track remaining time, and no submission is needed.

## 📊 Grading & Points

### Grading Scales

Scales are percentage-based and customizable. Defaults:

| Grade | CQ | MCQ | Points | Color |
|-------|----|-----|:------:|-------|
| Superb | ≥ 85% | ≥ 93% | +20 | Green |
| Good | 70-84.99% | 77-92.99% | +15 | Lime |
| Average | 50-69.99% | 55-76.99% | 0 | Yellow |
| Poor | 33-49.99% | 40-54.99% | -10 | Amber |
| Fail | 20-32.99% | 30-39.99% | -15 | Red |
| Horrible | < 20% | < 30% | -20 | Dark Red |

> MCQ thresholds are higher because MCQ exams typically allow higher scores.

### Points & Rewards

- **Exam points:** every exam awards -20 to +20 points based on its grade, and points accumulate over time.
- **Monthly winner bonus:** the #1 student of the month earns **40 points**. Eligibility requires ≥ 40% attendance and ≥ 3 exams that month.
- **Value:** **1 point = 1 BDT**. Points can be spent on rewards, and teachers track and approve withdrawals.
- **Excellence rate:** the share of exams scoring high. The threshold is ≥ 80% for CQ and ≥ 85% for MCQ.

## 🏆 Rankings & Leaderboards

| Leaderboard | Ranked by | Notes |
|-------------|-----------|-------|
| **Overall** | Lifetime points (exam + bonus) | Updates automatically as exams are recorded |
| **Subject** | Average score in the subject | Minimum 3 exams to appear |
| **Monthly** | Monthly average score | Resets each month; #1 earns the 40-point bonus |
| **Best Student per Subject** | Weighted average that accounts for exam type | Shown on the dashboard and leaderboard page |

## 🚀 Quick Start

**Teachers**
1. Sign up as a teacher, complete your profile, and optionally set your grading scales.
2. Create student accounts (username and password) and add your subjects.
3. Schedule live exams in **Exam Center**, or record results with **Add Exam** (single or CSV bulk).
4. Review the dashboard, subject performance, grade distribution, points, and rankings.

**Students**
1. Log in with the credentials your teacher gave you.
2. Check your dashboard for performance, rankings, and points balance.
3. Join exams in **Exam Center** and fetch papers via **Exam Documents**.

## 📝 License

Licensed under the MIT License. See [LICENSE](LICENSE) for details.