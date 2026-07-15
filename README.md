# 🤖 AI-Powered Job Search Automation using n8n

> An intelligent workflow that automates job searching, resume-job matching, personalized outreach, and application tracking using AI.

![n8n](https://img.shields.io/badge/n8n-Automation-orange)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-yellow)
![Groq](https://img.shields.io/badge/Groq-LLM-blue)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Overview

Searching and applying for jobs manually every day is repetitive and time-consuming.

This project automates the entire process by:

- Searching multiple job portals
- Filtering jobs based on target roles
- Matching each job against a resume using AI
- Generating personalized application emails
- Sending email automatically (when recruiter email is available)
- Logging every application in Google Sheets
- Sending Telegram notifications for every matched opportunity

The workflow is built completely in **n8n** with external APIs and AI integration.

---

## 🚀 Features

### 🔍 Automated Job Search

Searches jobs from:

- Adzuna (India)
- Arbeitnow
- RemoteOK
- Jobicy

---

### 🎯 Smart Job Filtering

Matches only relevant roles such as:

- Data Analyst
- Business Analyst
- BI Analyst
- Reporting Analyst
- Junior Data Analyst

---

### 🧠 AI Resume Matching

Uses **Groq Llama 3.3 70B** to:

- Calculate resume-job match score
- Explain why the job is a good fit
- Generate a personalized cold application email

---

### 📧 Automated Email Outreach

If a recruiter email is available:

- Creates a tailored email
- Sends it automatically via Gmail

Otherwise:

- Sends a Telegram notification for manual application.

---

### 📊 Application Tracker

Every application is automatically stored in Google Sheets including:

- Company
- Job Title
- Match Score
- Status
- Source
- Job URL

---

### 📱 Telegram Integration

Receive instant notifications whenever:

- A new matching job is found
- An email has been sent
- Manual action is required

---

## 🏗 Workflow

```
Schedule Trigger
        │
        ▼
Search Jobs
(Adzuna + Arbeitnow + RemoteOK + Jobicy)
        │
        ▼
Normalize & Filter Jobs
        │
        ▼
Resume Matching using AI
(Groq LLM)
        │
        ▼
Match Score
        │
        ├───────────────┐
        ▼               ▼
Email Available?      No Email
        │               │
        ▼               ▼
Send Gmail      Telegram Notification
        │
        ▼
Log to Google Sheets
```

---

## 🛠 Tech Stack

| Category | Technology |
|----------|------------|
| Automation | n8n |
| AI | Groq API (Llama 3.3 70B) |
| Language | JavaScript |
| Email | Gmail API |
| Database | Google Sheets |
| Notifications | Telegram Bot API |
| Job Sources | Adzuna, Arbeitnow, RemoteOK, Jobicy |

---

## ⚙️ Setup

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/ai-job-search-automation.git
```

---

### 2. Import Workflow

Open n8n

Import

```
telegram_job_automation.json
```

---

### 3. Configure Credentials

Create credentials for:

- Gmail
- Telegram
- Google Sheets
- Groq API
- Adzuna API

---

### 4. Update Resume

Inside the **Resume & Config** node update:

- Resume
- Name
- Email
- Target Roles
- Telegram Chat ID

---

### 5. Execute Workflow

Run manually or enable the daily scheduler.

## 🔮 Future Improvements

- LinkedIn Jobs integration
- Recruiter email finder
- Duplicate application detection
- ATS resume customization
- Cover letter generation
- OpenAI support
- Dashboard for analytics
- Slack notifications

---

## 🎯 Learning Outcomes

This project demonstrates:

- Workflow Automation
- REST API Integration
- AI Prompt Engineering
- JavaScript
- Business Process Automation
- Job Search Automation
- LLM Integration
- Google Workspace APIs
- Telegram Bot Development

---

## 🤝 Contributing

Contributions, feature requests, and suggestions are welcome.

Feel free to fork this repository and submit a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Sumit Upadhyay**

Data Analytics Enthusiast

- LinkedIn: [https://linkedin.com/in/your-profile](https://www.linkedin.com/in/sumit-upadhyay-0b48632b8/)
- GitHub: [https://github.com/yourusername](https://github.com/sumitup2003)

---

⭐ If you found this project useful, consider giving it a star!
