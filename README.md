# AI Resume Screening & Optimization

**Leveraging Generative AI for Candidate Screening and Automated Resume Optimization**

A Streamlit web app that uses Google Gemini on both sides of hiring. Job seekers can check and improve their resume against a job description. Recruiters can screen a whole stack of resumes at once and download the shortlist as an Excel file.

## Two portals

### Student portal (for job seekers)

| Feature | What it does |
|---|---|
| **Resume analysis** | Upload your resume and paste a job description. Get an HR-style review, advice on skills to build, the keywords you're missing and a percentage match, or ask your own question. |
| **Skill gap analysis** | Lists the skills the job needs that you don't have yet, with learning resources, time estimates, a priority order and an action plan. |
| **Interview preparation** | Practice questions for technical, behavioral, system design or case study interviews, with what the interviewer is looking for, sample answers and common mistakes. |
| **Project portfolio builder** | Rewrites a project description for the job you're applying to (STAR format, impact, skills shown) and generates a portfolio web page you can download. |
| **Career path** | A five-year plan: short, medium and long-term goals, skills and certifications to get, and industry trends to watch. |

### Industry portal (for recruiters)

1. Paste the job description and upload all the resumes (PDF).
2. Describe who you're looking for in plain English, for example: *"Screen the resumes with ATS score more than 40%, who have graduated from top institutions like …"*
3. Gemini scores each resume against the job (ATS match %) and pulls out the candidate's college, CGPA, certifications and email.
4. The candidates who match are listed on screen, and you can download them as an Excel file.

## Built with

Python · Streamlit · Google Gemini (`gemini-2.0-flash`) · PyPDF2 · pandas · openpyxl · python-dotenv

## Run it on your computer

1. Install [Python 3.11](https://www.python.org/downloads/) or newer.
2. Download the code and install what it needs:
   ```bash
   git clone https://github.com/SNitinChowdary/AI-Resume-Screening.git
   cd AI-Resume-Screening
   pip install -r requirements.txt
   ```
3. Get a free Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).
4. Open the `.env` file and replace `GEMINI_API_KEY` with your key:
   ```
   GOOGLE_API_KEY="your-key-here"
   ```
   Keep your key private. Don't commit or upload `.env` after you've put your real key in it.
5. Start the app. It opens in your browser at http://localhost:8501:
   ```bash
   streamlit run main.py
   ```

You can also run it in **GitHub Codespaces** without installing anything: the repository includes a dev container that installs the requirements and starts the app.

## Files

| File | What it is |
|---|---|
| `main.py` | Home page where you pick the student or industry portal |
| `single_pdf.py` | Student portal: resume analysis, skill gaps, interview prep, portfolio builder, career path |
| `multiple_pdf.py` | Industry portal: bulk resume screening and Excel export |
| `requirements.txt` | Python packages the app needs |
| `.env` | Where your Gemini API key goes |
| `.devcontainer/` | Setup for GitHub Codespaces |

## Author

**Sakhamuri Nitin Chowdary**: [LinkedIn](https://www.linkedin.com/in/nitin-chowdary-sakhamuri-205b49292/) · [GitHub](https://github.com/SNitinChowdary)
