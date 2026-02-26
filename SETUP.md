# ActionPulse — Setup Guide

## Step 1: Create the project folder

```bash
mkdir actionpulse
cd actionpulse
mkdir sample
```

---

## Step 2: Add the files

Download all files from this release and place them like this:

```
actionpulse/
├── index.html
├── README.md
├── LICENSE
├── .gitignore
├── SETUP.md
└── sample/
    └── sample-meeting.txt
```

---

## Step 3: Open the app

No install needed. Just open `index.html` in your browser:

**Mac:**
```bash
open index.html
```

**Windows:**
```bash
start index.html
```

**Linux:**
```bash
xdg-open index.html
```

Or serve it locally:
```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then visit: `http://localhost:8080`

---

## Step 4: Push to GitHub

```bash
git init
git add .
git commit -m "feat: initial release - ActionPulse meeting extractor"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/actionpulse.git
git push -u origin main
```

---

## Done!

Open `index.html`, paste your meeting notes, and click **Extract Action Items**.
