# Data-Driven Teacher Performance Evaluation

Capstone project for Applied Data Science with AI (RevoU x ITB) by Zikra Aditia.

## Problem
Every year the foundation appraises teacher performance, and the scores drive promotion, demotion, and allowances. So far these scores are used as-is, without ever checking whether they truly reflect teaching quality.

## Questions
1. Do teacher appraisal scores align with their students' learning gains?
2. If a score marks an effective teacher, does the foundation retain them, or is it losing its best teachers?

## Data (2024)
- Teacher performance appraisal
- Student report-card grades (two points, to measure learning gains)
- Teacher salary
- Teacher-exit status and reasons

Scope: teaching staff only. Excluded: TK (kindergarten), BK (counselors), principals, and non-teaching staff.

Privacy note: raw data is not uploaded to this repository. Only anonymized/aggregated or sample data is published.

## Method
- Angle 1 (alignment): multiple linear regression, comparing teacher scores with student learning gains.
- Angle 2 (retention, optional): logistic regression, checking whether high-performing teachers tend to leave.

## Assumption
The project assumes the appraisal instrument is already valid; scores are taken as given and compared against student results.

## Repository structure
- data/ : data (raw not uploaded; processed holds cleaned anonymized data)
- notebooks/ : analysis notebooks
- docs/ : data dictionary and AI-use log

## Status
Milestone 1 (Problem & Evidence Brief) complete. Analysis is done in Milestone 2.
