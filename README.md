# 🚀 Blocker Check Automation Tool

An intelligent, time-saving solution that automates the **daily blocker check process** — a routine task often done manually by QA teams or developers. This tool saves valuable **time, focus, and human effort** by instantly identifying blockers through automated scripts every morning.

---

## 📌 Why I Built This

In fast-paced engineering teams, daily blocker checking (verifying which modules, builds, APIs, or pages are broken or inaccessible) is repetitive, time-consuming, and error-prone when done manually.

To eliminate this bottleneck, I built a **Blocker Check Automation Tool** that:
- Runs automatically every morning
- Checks critical UI elements, URLs, APIs, or functionality
- Logs results and alerts team members of any blockers found

> ✅ This frees up developers and QA analysts to focus on **deep testing and engineering**, rather than repeating routine manual steps every day.

---

## 🔍 What the Tool Does

- ⏰ **Runs on Schedule** (e.g. 9 AM daily using cron/job scheduler)
- 🌐 **Checks all critical pages/modules** (via Selenium, HTTP requests, or API endpoints)
- 🚨 **Detects blocker issues**: page not loading, errors, broken buttons, failed API responses, etc.
- 🧾 **Generates a summary report** (HTML, CSV, or log file)
- 📬 **Optional email/Slack alerts** to notify the team instantly

---

## 🧠 Tech Stack

| Component      | Tech Used              |
|----------------|------------------------|
| Language       | Python                 |
| Automation     | Selenium WebDriver     |
| Schedulers     | `cron`, Task Scheduler |
| Reporting      | Custom HTML log / Word |
| Future Scope   | Slack Bot Integration, React UI |

---

## 👨‍💻 My Contributions

- 🧠 Designed the entire logic and flow of the blocker check automation 
- 💻 Wrote **core Python scripts** to automate URL/module testing using LLM
- 🔢 Created **modular functions and reusable units** to handle various types of checks (UI/API)
- 📊 Integrated simple HTML/Word reporting for easy readability
- ⚙️ Built a scalable structure for adding more tests dynamically
- 🛠️ Continuously updated and improved based on team feedback

---


## 💡 Benefits

- ✅ **Saves hours** per week of manual QA time
- ✅ **Reduces cognitive load** on developers
- ✅ **Avoids delays** in identifying and escalating critical issues
- ✅ **Scalable & customizable** to any website or API

---

## 🚀 Future Enhancements

- 📬 Slack/Email alerts on failure
- 📅 Web UI to configure tests dynamically (using React or Flask)
- 📊 Dashboard with historical test results and graphs

---


