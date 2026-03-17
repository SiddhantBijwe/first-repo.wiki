# 10-Week Internship Training Plan
**Siddhant Bijwe | ML Intern (Computer Vision)**
PragyaWorks · Engineering – Product Development
Reporting to: Shridhar Karandikar, Founder

---

## Overview

| Detail | Info |
|---|---|
| Duration | 10 Weeks |
| Mode | Remote |
| Stack | Python, OpenCV, TensorFlow, Git |
| Focus | Medical Imaging – Wrist, Hip, Shoulder Analysis |

---

## Phase 1 — Foundation (Weeks 1–2)

**Theme: Technical Setup & Core Concepts**

### [[Week 1]] · Environment & Git
- Set up Python dev environment (Conda / venv)
- Install OpenCV, TensorFlow, Jupyter
- Git basics: clone, commit, push, branching : https://www.udemy.com/course/github-actions-the-complete-guide/
- Submit: `setup_verified.md` — screenshot + notes
- VS Code  : https://www.udemy.com/course/mastering-visual-studio-code/
- Open CV : https://www.udemy.com/course/computer-vision-course-on-opencv/
- TensorFlow : https://www.udemy.com/course/tensorflow-developer-certificate-machine-learning-zero-to-mastery/

### [[Week 2]] · OpenCV Fundamentals
- Filtering, Thresholding, Contours
- TensorFlow intro: Tensors, Layers, Neural Network architecture
- Complete 2 mini-exercises (one OpenCV, one TF)

**[[Milestone 1 ✅]]** Dev environment ready. Git workflow established. Mini-exercises submitted via PR.

---

## Phase 2 — Image Processing (Weeks 3–4)

**Theme: Preprocessing Clinical Images**

### [[Week 3]] · Anatomical Image Cleaning
- Apply OpenCV to normalize Wrist, Hip, Shoulder images
- Noise reduction techniques on clinical datasets
- Script: `preprocess.py` — batch normalization

### [[Week 4]] · ROI & Edge Detection
- Region of Interest (ROI) extraction scripts
- Edge detection on anatomical samples
- Document approach in `image_processing_notes.md`

**Milestone 2 ✅** Preprocessing pipeline working on sample dataset. ROI extraction script reviewed and merged.

---

## Phase 3 — Model Development (Weeks 5–7)

**Theme: CNN Design & Training**

### [[Week 5]] · CNN Architecture Design
- Design CNN architecture for joint classification in TensorFlow
- Review reference papers / architecture choices
- Draft: `model_design_doc.md`

### [[Week 6]] · Dataset Augmentation & Training
- Implement augmentation (flip, rotate, crop)
- Train model on anatomical samples
- Log: training runs, loss curves

### [[Week 7]] · Hyperparameter Tuning
- Experiment with learning rate, batch size, dropout
- Track experiments (Weights & Biases or CSV log)
- Submit: best model checkpoint + metrics report

**Milestone 3 ✅** Trained CNN model with documented accuracy metrics. Experiment log reviewed by mentor.

---

## Phase 4 — Collaboration & Agile (Week 8)

**Theme: Team Workflows & Documentation**

### [[Week 8]] · Agile + GitHub Collaboration
- Attend Scrum ceremonies: standup, sprint planning, retrospective
- Raise and review Pull Requests with team
- Write / update: architecture decision record (ADR) or setup guide

**Milestone 4 ✅** At least 2 PRs raised, reviewed, and merged. One documentation contribution committed.

---

## Phase 5 — Prototype & Validation (Weeks 9–10)

**Theme: End-to-End Pipeline & Demo**

### [[Week 9]] · ML Pipeline Integration
- Build end-to-end pipeline: input image → preprocessing → model → output
- Test with unseen samples
- Fix edge cases, handle errors

### [[Week 10]] · Validation & Demo Prep
- Measure accuracy, precision, recall on test set
- Prepare demo for stakeholders (slides or Jupyter notebook)
- Submit final project report

**Milestone 5 ✅** Working prototype demonstrated. Final report submitted. Internship complete.

---

## Milestone Summary

| # | Milestone | Target Week |
|---|---|---|
| 1 | Dev setup + Git workflow + mini-exercises | Week 2 |
| 2 | Preprocessing pipeline + ROI scripts | Week 4 |
| 3 | Trained CNN + experiment log + metrics | Week 7 |
| 4 | PRs merged + documentation contributed | Week 8 |
| 5 | End-to-end prototype + final report + demo | Week 10 |

---

## Expectations
- Regular attendance and agreed work schedule
- Proactive approach to learning and problem-solving
- Confidentiality of code, designs, and business information
- Active participation in code reviews and standups

---

## What PragyaWorks Offers
- Hands-on real-world product development experience
- Mentorship from experienced professionals
- Certificate of Completion
- Letter of Recommendation (based on performance)

---
