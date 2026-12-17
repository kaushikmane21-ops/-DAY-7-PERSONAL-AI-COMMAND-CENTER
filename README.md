# -DAY-7-PERSONAL-AI-COMMAND-CENTER
# Day 7 — Personal AI Command Center

A lightweight workflow that takes unstructured multimodal inputs (a photo, a PDF brief, and a messy brain-dump) and converts them into a structured, 4-column action tracker for Google Sheets.

## What It Does
1. **Inputs:** 1 photo, 1 PDF (`day7_ai_command_center_brief.pdf`), and 1 messy brain-dump.
2. **Processing:** Runs through a custom AI helper (`prompt.md`) to extract dates, topics, next actions, and status.
3. **Output:** A clean Markdown/CSV table ready to paste into Google Sheets: `Date | Topic | Top Action | Status`.

## Folder Structure
```text
day7-ai-command-center/
├── README.md
├── prompt.md
└── day7_ai_command_center_brief.pdf
