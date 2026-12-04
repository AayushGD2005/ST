# Software Testing Portfolio
## Library Management System
Subject: Software Testing. Academic year: 2026–2027.

| Team member | USN |
|---|---|
| Aakash Raghu | 1MS23IS002 |
| DHRUVA PATIL | 1MS23IS038 |
| AAYUSH DINESH | 1MS23IS003 |

Objectives: plan a test effort, apply four test-design techniques, execute reproducible cases, document a defect, and demonstrate automation with mutation testing.

The included application is an in-memory Python library circulation prototype. It covers catalogue entry/search, membership eligibility, issue/return, inventory availability and overdue fines. It is not a deployed library product.

## Run from this folder
```sh
python3 05_Test_Automation/run_tests.py baseline
python3 05_Test_Automation/run_tests.py final
python3 05_Test_Automation/run_tests.py mutant
```
Baseline deliberately injects an off-by-one fine defect without editing the final source; mutant deliberately weakens the loan limit. Failures in those two modes are expected. Final mode must pass. Results are overwritten only for the selected mode.

## Contents
01_Test_Plan: scope and requirements. 02_Test_Case_Design: executable cases and techniques. 03_Test_Execution: per-case actual results. 04_Defect_Reports: defect and retest. 05_Test_Automation: runner. 06_Test_Reports: run summaries and report. 07_Screenshots: rendered execution evidence. Application: system under test.

## GitHub handoff
No remote repository has been created or uploaded. Create an empty repository named Software-Testing-Portfolio, then run:
```sh
git init
git add .
git commit -m "Add library testing portfolio and execution evidence"
git branch -M main
git remote add origin YOUR_REPOSITORY_URL
git push -u origin main
```
Replace YOUR_REPOSITORY_URL with the actual remote. Future changes should use meaningful commits; do not fabricate historical progress.
