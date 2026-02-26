# ⚡ ActionPulse — AI Meeting Intelligence

> Transform chaotic meeting notes into structured, actionable task lists in seconds — powered by Claude AI.

![ActionPulse Banner](https://img.shields.io/badge/Powered%20by-Claude%20AI-5b6aff?style=for-the-badge&logo=anthropic)
![Version](https://img.shields.io/badge/Version-1.0.0-35d07f?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-ff6b6b?style=for-the-badge)

---

## 🎯 Problem

Important tasks are constantly buried in unstructured meeting notes. Teams miss deadlines, responsibilities go unassigned, and hours of sync time produce zero structured output. ActionPulse solves this.

## ✨ Solution

A zero-dependency, browser-based AI tool that:
- **Accepts** uploaded files (`.txt`, `.md`, `.docx`, `.pdf`) **or** direct text paste
- **Extracts** action items, responsible persons, deadlines, priorities, and categories
- **Displays** results as interactive task cards with completion tracking
- **Exports** to CSV, JSON, or Markdown for integration with your workflow

---

## 🚀 Features

| Feature | Description |
|---|---|
| 📁 **File Upload** | Drag & drop or browse — supports `.txt`, `.md`, `.docx`, `.pdf` |
| 🤖 **AI Extraction** | Claude AI parses natural language to find tasks, owners, and dates |
| 🎯 **Priority Detection** | Auto-classifies High / Medium / Low based on urgency language |
| 🏷️ **Smart Categorization** | Tags items as Development, Design, Research, Communication, etc. |
| ✅ **Task Tracking** | Mark items complete directly in the interface |
| 📤 **Multi-format Export** | Download as CSV, JSON, or Markdown |
| 🔄 **Offline Fallback** | Regex-based extractor works even without an API key |

---

## 📸 Screenshots

```
┌─────────────────────┐  ┌─────────────────────────────────────┐
│  Meeting Input      │  │  Extracted Actions          5 items │
│                     │  │                                      │
│  [ Drop file here ] │  │  [3 High] [4 Assigned] [2 w/ Date] │
│                     │  │                                      │
│  [ Text area...   ] │  │  ● Fix auth bug (ASAP)      [HIGH]  │
│                     │  │    → Bob  |  Today  |  Development  │
│  Format  Priority   │  │                                      │
│  Context (optional) │  │  ● Login page redesign      [MED]   │
│                     │  │    → Alice  |  Friday  |  Design    │
│  [✦ Extract Items]  │  │                                      │
│                     │  │  [CSV] [JSON] [Markdown] [Copy]     │
└─────────────────────┘  └─────────────────────────────────────┘
```

---

## 🛠️ Setup

### Option 1: Zero-Setup (Recommended)

This is a fully client-side HTML app. No server, no build step, no dependencies.

```bash
git clone https://github.com/yourusername/actionpulse.git
cd actionpulse
open index.html   # macOS
# OR
xdg-open index.html   # Linux
# OR just double-click index.html in your file explorer
```

### Option 2: Serve locally

```bash
# Using Python
python3 -m http.server 8080

# Using Node.js
npx serve .

# Using VS Code
# Install "Live Server" extension → right-click index.html → Open with Live Server
```

---

## 🔑 API Configuration

ActionPulse uses the **Anthropic Claude API** for intelligent extraction.

1. Get your API key at [console.anthropic.com](https://console.anthropic.com)
2. The app is pre-configured to call the Anthropic API endpoint
3. If running in a claude.ai environment (like this demo), the API key is handled automatically
4. For standalone deployment, see [Backend Proxy Setup](#backend-proxy-setup) below

### Backend Proxy Setup (for standalone hosting)

To avoid exposing your API key in the browser, set up a lightweight proxy:

```javascript
// server.js (Express example)
const express = require('express');
const app = express();

app.use(express.static('.'));
app.use(express.json());

app.post('/api/extract', async (req, res) => {
  const response = await fetch('https://api.anthropic.com/v1/messages', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': process.env.ANTHROPIC_API_KEY,
      'anthropic-version': '2023-06-01'
    },
    body: JSON.stringify(req.body)
  });
  const data = await response.json();
  res.json(data);
});

app.listen(3000);
```

Then update the fetch URL in `index.html`:
```javascript
// Change this line:
const resp = await fetch('https://api.anthropic.com/v1/messages', { ... });

// To:
const resp = await fetch('/api/extract', { ... });
```

---

## 📋 Sample Meeting Notes

Try this example to see ActionPulse in action:

```
Sprint Planning — Q2 Week 3
Date: March 15, 2025
Attendees: Alice Chen, Bob Martinez, Sarah Kim, David Park

DECISIONS:
- Agreed to delay v2.0 launch to April 15th due to auth issues
- New design system will be adopted starting next sprint

ACTION ITEMS:
- Alice will complete the dashboard redesign mockups by Friday EOD
- Bob needs to fix the API authentication bug ASAP — it's blocking QA
- Sarah to schedule 5 user interviews before end of month
- David should review the new onboarding flow and share feedback by Wednesday
- Alice and Bob to pair on the payment integration this week
- Team to notify John (absent) about the new launch timeline

FOLLOW-UP:
- Bob will send the revised sprint velocity report to stakeholders tomorrow
- Sarah needs to update the product roadmap in Notion by next Monday
```

---

## 📤 Export Formats

### CSV
```csv
Task,Assignee,Deadline,Priority,Category,Notes
"Fix the API authentication bug","Bob Martinez","Today","high","Development","Blocking QA"
"Dashboard redesign mockups","Alice Chen","Friday EOD","medium","Design",""
```

### JSON
```json
[
  {
    "task": "Fix the API authentication bug",
    "assignee": "Bob Martinez",
    "deadline": "Today",
    "priority": "high",
    "category": "Development",
    "notes": "Blocking QA"
  }
]
```

### Markdown
```markdown
## 1. Fix the API authentication bug
- **Assignee:** Bob Martinez
- **Deadline:** Today
- **Priority:** high
- **Category:** Development
- **Notes:** Blocking QA
```

---

## 🗂️ Project Structure

```
actionpulse/
├── index.html              # Complete app (single file)
├── sample/
│   └── sample-meeting.txt  # Example meeting notes
├── README.md
├── LICENSE
└── .gitignore
```

---

## 🧠 How It Works

```
User Input (file/text)
       ↓
  Text Extraction
  (FileReader API)
       ↓
  Claude API Call
  (Structured prompt → JSON)
       ↓
  Parse & Validate
  (with regex fallback)
       ↓
  Render Task Cards
  + Stats Dashboard
       ↓
  Export (CSV/JSON/MD)
```

The AI prompt instructs Claude to return a strict JSON schema, ensuring consistent, parseable output. A regex-based fallback guarantees the app works offline or without an API key.

---

## 🤝 Contributing

Contributions are welcome!

```bash
# Fork the repo
git checkout -b feature/your-feature-name
git commit -m "feat: add your feature"
git push origin feature/your-feature-name
# Open a Pull Request
```

Ideas for contributions:
- [ ] Google Calendar / Notion integration
- [ ] Team dashboard with multiple meetings
- [ ] Recurring task detection
- [ ] Confidence scores per extraction
- [ ] Dark/light theme toggle
- [ ] Browser extension version

---

## 📄 License

MIT © 2025 — free to use, modify, and distribute.

---

<p align="center">Built with ♥ using Claude AI · <a href="https://console.anthropic.com">Get your API key</a></p>
