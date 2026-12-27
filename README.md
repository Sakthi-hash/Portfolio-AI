# ECE & Embedded Systems AI Portfolio — Echo AI ⚡

An interactive AI-powered portfolio built with **Python**, **Streamlit**, and **Google Gemini 3.5 Flash Lite**, showcasing Sakthikrishna G's Electronics & Communication Engineering (ECE) background, embedded hardware projects, industry internships, and student leadership milestones.

- **Live Portfolio:** https://sakthikrishna-echo-ai.publicvm.com
- **Render Mirror:** https://portfolio-ai-us1k.onrender.com

## Key Features
- **Echo AI Recruiter Assistant:** Streaming RAG assistant (`ask_ai_stream`) grounded strictly on [resume.txt](resume.txt) and [edit_details.py](edit_details.py), with multi-turn context, pinned chat input, and automatic scroll-on-submit.
- **Featured Engineering Projects:** 5 ECE, Embedded, IoT, and ML projects (including Autonomous Fault Isolation Grid, UBA-funded Solar Precision Irrigation System, Ultrasonic Radar, Li-Fi Communication Model, and Smart Crop Yield Predictor) with prototype & site galleries.
- **Hands-On Internships:** 4 ECE industry internships (Coimbatore International Airport, Vasantha Advanced Systems, Brigade LED 2025, and Brigade LED Diploma 2023) with on-site proof galleries.
- **Academic Deliverables & Leadership:** Tabbed Undergraduate (B.E.) and Diploma (Polytechnic) deliverables plus the 3-Day Post-Pandemic Long Industrial Visit Coordinator spotlight.
- **Performance & Deployment Ready:** In-memory Pillow image caching/compression, cached CSS/resume reads, lazy-loaded Gemini client, and Docker + Render Blueprint support ([Dockerfile](Dockerfile), [render.yaml](render.yaml)).

## Tech Stack
- **Frontend & Server:** Python 3.11, Streamlit
- **AI Engine:** Google Gemini 3.5 Flash Lite (`google-generativeai`)
- **Image Optimization:** Pillow
- **Container & Hosting:** Docker, Render

## Project Structure
```text
├── app.py                     # Main Streamlit landing page & Echo AI chat interface
├── edit_details.py            # Structured portfolio data & AI temperature settings
├── resume.txt                 # Detailed resume knowledge base for Echo AI RAG
├── assets/
│   ├── css/style.css          # Custom dark glassmorphic styling & chat layout
│   └── img/                   # Profile, project, internship, and presentation photos
├── Dockerfile                 # Production non-root Docker image (binds $PORT / 7860)
├── render.yaml                # Render Blueprint configuration
└── requirements.txt           # Python dependencies
```

## Local Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/Sakthi-hash/Portfolio-AI.git
   cd Portfolio-AI
   ```
2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   .\venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Set your Gemini API key (either via `.streamlit/secrets.toml` or environment variable):
   ```bash
   set GEMINI_API_KEY=your_api_key_here
   ```
4. Launch the app:
   ```bash
   streamlit run app.py
   ```

## Docker Run
```bash
docker build -t echo-ai-portfolio .
docker run -p 7860:7860 -e GEMINI_API_KEY="your_api_key_here" echo-ai-portfolio
```

---
*Built by Sakthikrishna G.*
