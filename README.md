# Upwork AI Job Finder (n8n)
Gmail par aane wali Upwork job emails ko AI se score karke achhi jobs save aur alert karta hai.

![Workflow](workflow.png)

## Workflow
1. Gmail Trigger: job email receive karta hai
2. Code: job ka data nikalta hai
3. Remove Duplicates: dobara aayi jobs hatata hai
4. Groq LLM: job ko 1-10 score deta hai
5. If: score ki condition check karta hai
6. Google Sheets + Gmail: job save karke email bhejta hai

## Setup
JSON import karein, Gmail, Groq aur Google Sheets connect karein.
