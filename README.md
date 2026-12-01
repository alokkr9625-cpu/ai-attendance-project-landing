# SnapClass — AI Powered Attendance System (Landing Page)

Landing page for **SnapClass**, an AI-powered classroom attendance system built with Flask, HTML, CSS, and JavaScript, and configured for Vercel deployment.

## Features Showcased

- **AI Face Analysis**: Identifies students from a single class photo using facial recognition.
- **Sequential Voice ID**: Matches real-time student voice biometrics when students say *"Present"*.
- **QR-Driven Roster**: Generates unique QR codes and course links for instant student enrollment.
- **Teacher & Student Journeys**: Step-by-step walkthroughs with UI screenshots covering login, course creation, FaceID/Voice ID attendance, biometric registration, and attendance records.
- **Tech Stack Overview**: Highlights the underlying SnapClass stack (Streamlit & Flask, FaceRecognition & Dlib, Resemblyzer & Librosa, and Supabase Cloud).

## Project Structure

```text
ai-attendance-project-landing/
├── app.py                  # Flask entry point serving the landing page
├── requirements.txt        # Python dependencies (flask, gunicorn)
├── vercel.json             # Vercel deployment configuration
├── static/
│   ├── css/
│   │   └── style.css       # Landing page styles and responsive layout
│   ├── fonts/
│   │   └── chison.ttf      # Custom font asset
│   ├── img/
│   │   ├── app_logo.png    # Navbar and footer brand logo
│   │   ├── logo.png        # Page favicon
│   │   └── demo/           # Teacher and student workflow screenshots
│   └── js/
│       └── script.js       # Scroll-reveal animations
└── templates/
    └── index.html          # Main landing page template
```

## Getting Started Locally

### Prerequisites

- Python 3.9+

### Installation & Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/alokkr9625-cpu/ai-attendance-project-landing.git
   cd ai-attendance-project-landing
   ```

2. **Create and activate a virtual environment (optional, recommended)**

   ```bash
   python -m venv .venv
   # Windows (PowerShell)
   .venv\Scripts\Activate.ps1
   # macOS / Linux
   source .venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Start the development server**

   ```bash
   python app.py
   ```

   Open `http://127.0.0.1:5002` in your browser.

## Deployment

### Production with Gunicorn

```bash
gunicorn app:app
```

### Vercel

The repository includes a [`vercel.json`](vercel.json) configuration using `@vercel/python` that routes all requests (`/(.*)`) to `app.py`. Connect the repository in Vercel to deploy automatically.
