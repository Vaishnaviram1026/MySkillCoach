MySkillCoach
BUSI 293 | Team-Developed Career Readiness Solution

MySkillCoach is an AI-powered career readiness web application that helps students evaluate their skills against role-specific requirements, identify skill gaps, and plan their professional development.
Project Background
MySkillCoach is an original, team-developed initiative created as part of the BUSI 293 course, which emphasizes identifying real-world problems and developing practical solutions.

Our team identified a challenge faced by students: understanding how their existing skills align with industry requirements and determining what skills they need to develop to become career-ready.

To address this challenge, we conceptualized, designed, and developed MySkillCoach, an AI-powered web application that helps bridge the gap between students' current capabilities and evolving job market requirements.

The project was collaboratively developed by a two-member team, from problem identification and solution conceptualization to application development and testing.
Project Team
- [Team Member 1 Name]
- [Team Member 2 Name]
Features
- User registration and login with hashed passwords
- PDF and Word resume upload and preview
- Eight career paths
- Dynamic role-specific technical and visualization skill requirements (target: 10 unique skills) using Groq and optional live JSearch job data
- JSON-mode AI responses with error handling
- Repeat resume assessments using Analyze Another Resume
- Resume skill detection and suggested proficiency levels
- Editable skill assessments with autosave
- Level-based skill gap analysis and career readiness score
- Personalized learning resources, review topics and soft skill recommendations
- Dashboard and persistent user profiles
Supported career paths
Business Analyst, Marketing Analyst, Finance Analyst, Project Manager, Prompt Engineer, Data Analyst, Product Manager, and Operations Manager.
Technology stack
Component	Technology
Backend	Python, Flask
Frontend	HTML, CSS, Jinja templates
Database	SQLite, Flask-SQLAlchemy
AI	Groq, openai/gpt-oss-120b
Job data	JSearch API via OpenWeb Ninja
Resume parsing	pdfplumber, python-docx, Mammoth
Skill detection	Regular expressions and keyword-based heuristics
NLP dependency	spaCy (model loaded at startup)


Installation
Install Git and Python before starting. Python 3.11 is a suggested starting environment; dependency compatibility has not yet been tested.
1. Clone the repository
On GitHub, open the MySkillCoach repository, click Code, select HTTPS, and copy the repository URL. Open a terminal in the folder where you want to save the project and run:
git clone https://github.com/YOUR_USERNAME/MySkillCoach.git
cd MySkillCoach
Replace the example URL with the actual repository URL copied from GitHub. If the repository is private, you must have access and authenticate with GitHub. Run the remaining commands from the cloned repository root.
2. Create a virtual environment
python -m venv .SkillCoach
Windows PowerShell:
.\.SkillCoach\Scripts\Activate.ps1
macOS/Linux:
source .SkillCoach/bin/activate
3. Install dependencies
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m spacy download en_core_web_sm
4. Configure environment variables
Create a .env file in the repository root using .env.example as a template:
SECRET_KEY=replace-with-a-random-secret
GROQ_API_KEY=your_groq_api_key
JSEARCH_API_KEY=your_jsearch_api_key
Generate a Flask secret key
Run the following command in your terminal:
python -c "import secrets; print(secrets.token_hex(32))"
Copy the generated value into SECRET_KEY in your .env file.
Obtain a Groq API key (Required)
1. Visit the Groq Console.
2. Sign up or log in.
3. Open the API Keys page.
4. Create a new API key and name it MySkillCoach.
5. Copy the generated key and replace your_groq_api_key in your .env file.
Groq powers skill generation, gap analysis and learning recommendations. The openai/gpt-oss-120b model is hosted by Groq; a separate OpenAI API key is not required.
Obtain a JSearch API key (Optional but recommended)
1. Visit OpenWeb Ninja.
2. Sign up or log in to your account.
3. Open your account dashboard and locate the JSearch API.
4. Select an available plan that suits your usage and obtain your API key from the dashboard.
5. Copy the key and replace your_jsearch_api_key in your .env file.
JSearch provides live job postings. If you do not have a JSearch key, leave JSEARCH_API_KEY= empty. If job descriptions cannot be retrieved, the application uses AI-generated role requirements based on role hints rather than live job data.

Dashboard labels, available plans, pricing and API usage limits may change.
Security notes
- Each user should generate their own API keys and secret key.
- Never commit your .env file or share credentials publicly.
- Ensure .env is listed in .gitignore.
- Restart Flask after changing environment variables.
5. Run the application
python app.py
On first launch, this initializes the SQLite tables. Open http://127.0.0.1:5000/ if using this command.

For the local testing configuration on port 8000, stop the initial server with Ctrl+C, then run:
python -u -m flask --app app run --host 127.0.0.1 --port 8000 --no-reload --no-debugger
Open http://127.0.0.1:8000/ in your browser.
Project structure
Suggested repository layout (move the PDFs into docs/ if they are still in the repository root):
MySkillCoach/
├── app.py
├── static/
│   └── style.css
├── templates/
│   ├── analysis.html
│   ├── dashboard.html
│   ├── login.html
│   ├── skills.html
│   └── upload.html
├── docs/
│   ├── MySkillCoach.pdf
│   └── PROJECT_SCOPE.pdf
├── uploads/              # Created when resumes are saved
├── instance/             # Local SQLite database
├── .SkillCoach/         # Local virtual environment, not committed
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
How it works
1. Register or log in.
2. Select a career goal and upload a PDF or DOCX resume.
3. Retrieve live job descriptions through OpenWeb Ninja JSearch when available, and use Groq to generate a target of 10 unique role-specific skills. Use AI-generated role requirements if live job data is unavailable.
4. Detect required skills in the resume and estimate proficiency using keyword-based rules.
5. Review and adjust skill levels.
6. View the readiness score, skill gaps and learning recommendations.
7. Click Analyze Another Resume to upload a new resume and repeat the assessment, or update skill levels.
Readiness scoring
Skill levels are represented numerically: Missing = 0, Beginner = 1, Mid (Intermediate) = 2, Advanced = 3.

For each required skill, the contribution is min(current level / required level, 1). The readiness percentage is the rounded average of these contributions multiplied by 100. Skills exceeding the target do not compensate for gaps elsewhere.
Status	Meaning
Strong	Above the required level
Met	At the required level
Gap	Below the required level
Missing	No skill level selected


Current limitations
- Resume proficiency estimates are heuristic and should be reviewed by the student.
- Scanned, image-only resumes are not supported by the current text extraction flow.
- AI output and learning recommendations may be inaccurate or outdated. The model is instructed to return exactly 10 unique skills, but the actual count may vary.
- Live job data depends on JSearch availability; fallback requirements are not live market evidence.
- Historical progress tracking across assessments is not fully implemented.
- The score is a skill-alignment indicator, not a guarantee of employment.
- The application is currently configured for local development. Disable debug mode and review authentication, upload validation, privacy and security before public deployment.
Privacy
Uploaded resumes and extracted text are stored locally by the application. Role requirements and skill summaries are sent to the configured external AI service. Keep resumes, local databases and credentials out of version control.
Project status
Functional prototype in development and local testing. The resume assessment workflow and live JSearch integration have been reported working in local tests. Production deployment and clean-environment dependency compatibility have not been verified. See the project scope PDF for planned functionality.