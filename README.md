# Wayspire Student Engagement — EDA & Visualization

Business Analytics Major Project.

EDA on mock Wayspire student data — enrollment, quiz scores, attendance, completion status, fees —
to pull out insights on engagement and completion patterns.

## About the data

No real dataset was provided with the brief, so I generated a mock CSV (263 rows) matching the
structure described in the assignment, with realistic messiness built in on purpose: a few
duplicate rows, inconsistent casing on Program names, ~6% missing quiz scores, and some
out-of-range attendance/quiz values, so the cleaning steps in the notebook actually do something.

## What's in here

- Data cleaning: dedupe, fix string casing, convert dates, fill missing quiz scores using the
  completion-status group mean (not the overall mean, since dropouts and completers have very
  different quiz score baselines)
- Outlier treatment: capped attendance/quiz score to a valid 0-100 range — these were invalid
  entries, not genuine extreme values worth keeping
- Charts: enrollment by program, completion status pie chart, quiz score distribution, attendance
  vs quiz score scatter, top states by enrollment, enrollment trend over time, fees/project
  submission by completion status, quiz score by program
- Key insights pulled from the data: attendance and quiz score correlate at ~0.65, dropped students
  have a noticeably higher unpaid-fees rate, enrollment spikes around Jan and Jun-Jul

## Caveat

This is synthetic data built to match the brief, not a real Wayspire export — the specific numbers
don't mean anything outside this exercise, but the analysis approach is the same one I'd run on
real data.

## Tools

Python, pandas, numpy, matplotlib, seaborn
