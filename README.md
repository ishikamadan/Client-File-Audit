# Client-File-Audit

## Project Overview
This project simulates a real-world client file cleanup and CRM data preparation 
task — auditing a 1,000 record dataset, identifying data quality issues, 
automating fixes, and flagging records that require manual review.

## Issues Found & Fixed

| Column | Issue | Action |
|--------|-------|--------|
| Patient Name | Whitespace & inconsistent casing | Auto-fixed |
| Medication | ALL CAPS casing | Auto-fixed |
| Visit Date | 5 different date formats | Standardized to YYYY-MM-DD |
| Age | Word values ("forty") + missing | Auto-converted |
| Email | Placeholder fake addresses | Marked as missing |
| Phone Number | Blank & placeholder numbers | Marked as missing |
| Condition | 206 missing values | Flagged for manual review |
| Cholesterol | 231 missing values | Flagged for manual review |
| Blood Pressure | 166 missing values | Flagged for manual review |

## Files
- `healthcare_data_cleaned.ipynb` — full audit notebook with commentary
- `healthcare_messy_data.csv` — original raw dataset
- `healthcare_data_cleaned.csv` — cleaned dataset ready for CRM import
- `audit_log.csv` — record of all issues found and actions taken

## Tools Used
Python, Pandas, Jupyter, VS Code
