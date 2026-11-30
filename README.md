# studypilot-ai
Automated personalized study planner built with n8n, Google Gemini AI, and Google Workspace

## 🔄 Architecture Flow

```text
Google Form (Student Input)
        │
        ▼
Google Sheets Trigger (Detects New Row)
        │
        ▼
n8n AI Agent + Google Gemini Chat Model (Generates Day-by-Day Plan)
        │
        ▼
Google Sheets (Saves Plan to Database)
        │
        ▼
Gmail (Sends Formatted HTML Study Plan Email)
