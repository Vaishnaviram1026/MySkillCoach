
# MySkillCoach

**BUSI 293 | Team-Developed Career Readiness Solution**

MySkillCoach is an AI-powered career readiness web application that helps students evaluate their skills against role-specific requirements, identify skill gaps, and plan their professional development.

## Project Background

MySkillCoach is an original, team-developed initiative created as part of the BUSI 293 course, which emphasizes identifying real-world problems and developing practical solutions.

Our team identified a challenge faced by students: understanding how their existing skills align with industry requirements and determining what skills they need to develop to become career-ready.

To address this challenge, we conceptualized, designed, and developed MySkillCoach, an AI-powered web application that helps bridge the gap between students' current capabilities and evolving job market requirements.

The project was collaboratively developed by a two-member team, from problem identification and solution conceptualization to application development and testing.

### Project Team

- Team Member 1 Vaishnavi Kunapareddy
- Team Member 2 Ziyan Chen

## Features

- User registration and login with hashed passwords
- PDF and Word resume upload and preview
- Eight supported career paths
- Dynamic role-specific technical and visualization skill requirements using Groq and live JSearch job data
- AI-generated requirements targeting 10 unique skills for each career goal
- JSON-mode AI responses with error handling
- Resume skill detection and suggested proficiency levels
- Editable skill assessments with autosave
- Level-based skill gap analysis and career readiness score
- Personalized learning resources, review topics, and soft skill recommendations
- Dashboard and persistent user profiles
- Multiple resume assessments using the Analyze Another Resume feature

## Supported Career Paths

- Business Analyst
- Marketing Analyst
- Finance Analyst
- Project Manager
- Prompt Engineer
- Data Analyst
- Product Manager
- Operations Manager

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | HTML, CSS, Jinja templates |
| Database | SQLite, Flask-SQLAlchemy |
| AI | Groq, openai/gpt-oss-120b |
| Job Data | JSearch API via OpenWeb Ninja |
| Resume Parsing | pdfplumber, python-docx, Mammoth |
| Skill Detection | Regular expressions and keyword-based heuristics |
| NLP Dependency | spaCy (model loaded at startup) |

## Installation and Setup

### Prerequisites

- Python (Python 3.11 is suggested)
- Git
- Groq API account
- OpenWeb Ninja account (optional but recommended)

### 1. Clone the Repository

Open the MySkillCoach repository on GitHub, click **Code**, select **HTTPS**, and copy the repository URL.

Open a terminal and run:

```bash
git clone https://github.com/Vaishnaviram1026/MySkillCoach
cd MySkillCoach
```

### 2. Create a Virtual Environment

```bash
python -m venv .SkillCoach
```

Activate the virtual environment.

**Windows PowerShell:**

```powershell
.\.SkillCoach\Scripts\Activate.ps1
```

**macOS/Linux:**

```bash
source .SkillCoach/bin/activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

### 4. Configure Environment Variables

Create a `.env` file in the project root directory using `.env.example` as a template.

Add the following environment variables:

```env
SECRET_KEY=your_generated_secret_key
GROQ_API_KEY=your_groq_api_key
JSEARCH_API_KEY=your_jsearch_api_key
```

#### Generate a Flask Secret Key

Run the following command in your terminal:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

Copy the generated secret key and assign it to `SECRET_KEY` in your `.env` file.

#### Obtain a Groq API Key (Required)

Groq powers AI-based skill generation, career readiness analysis, and personalized learning recommendations.

1. Visit the [Groq Console](https://console.groq.com/).
2. Sign up or log in to your account.
3. Navigate to the [API Keys page](https://console.groq.com/keys).
4. Click **Create API Key**.
5. Enter a name such as `MySkillCoach`.
6. Copy the generated API key.
7. Add the key to your `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
```

MySkillCoach uses the `openai/gpt-oss-120b` model hosted by Groq. A separate OpenAI API key is not required.

#### Obtain a JSearch API Key (Optional but Recommended)

JSearch provides live job postings to help generate role-specific skill requirements based on current job market data.

1. Visit [OpenWeb Ninja](https://www.openwebninja.com/).
2. Sign up or log in to your account.
3. Navigate to your account dashboard.
4. Locate the JSearch API.
5. Select an available plan that suits your usage.
6. Obtain your API key from the dashboard.
7. Add the key to your `.env` file:

```env
JSEARCH_API_KEY=your_jsearch_api_key
```

If JSearch is not configured or job descriptions cannot be retrieved, the application uses AI-generated role requirements based on predefined role hints instead of live job market data.

If you do not have a JSearch API key, leave the variable empty:

```env
JSEARCH_API_KEY=
```

API usage limits, dashboard options, and pricing depend on the provider's available plans.

#### Important Security Notes

- Each user should generate their own API keys and Flask secret key.
- Never share API keys publicly.
- Never commit the `.env` file to GitHub.
- Ensure `.env` is included in `.gitignore`.
- Restart the Flask application after modifying environment variables.

### 5. Run the Application

Run the following command for the initial application startup:

```bash
python app.py
```

This initializes the SQLite database tables.

Open the following URL in your browser:

http://127.0.0.1:8000/

Alternatively, after the database has been initialized, stop the server using `Ctrl+C` and run the application on port 8000:

```bash
python -u -m flask --app app run --host 127.0.0.1 --port 8000 --no-reload --no-debugger
```

Open the following URL:

http://127.0.0.1:8000/

## Project Structure

```text
MySkillCoach/
│
├── app.py
│
├── static/
│   └── style.css
│
├── templates/
│   ├── analysis.html
│   ├── dashboard.html
│   ├── login.html
│   ├── skills.html
│   └── upload.html
│
├── uploads/
├── instance/
├── .SkillCoach/
|
│── docs/
|     ├── MySkillCoach.pdf
|     ├── PROJECT_SCOPE.pdf
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```

### Directory and File Descriptions

| File or Directory | Description |
|---|---|
| app.py | Main Flask application and backend logic |
| static/ | CSS and frontend styling |
| templates/ | HTML and Jinja templates |
| uploads/ | Locally stored uploaded resumes |
| instance/ | Local SQLite database |
| .SkillCoach/ | Python virtual environment |
| .env.example | Environment variable configuration template |
| .gitignore | Files and directories excluded from Git |
| requirements.txt | Python project dependencies |
| README.md | Project documentation and setup instructions |
| MySkillCoach.pdf | Project documentation |
| PROJECT_SCOPE.pdf | Project scope and planned functionality |

The `uploads/`, `instance/`, and `.SkillCoach/` directories are local directories and should not be committed to GitHub.

## How It Works

### Step 1: User Registration and Login

Students create an account or log in to an existing account. Passwords are securely hashed before being stored in the database.

### Step 2: Career Goal Selection and Resume Upload

Students select their desired career path and upload a resume in PDF or DOCX format.

### Step 3: Role-Specific Skill Generation

The application retrieves live job descriptions through the JSearch API when available.

Groq analyzes the job descriptions and generates a target of 10 unique technical and visualization skills relevant to the selected career goal, along with their required proficiency levels.

If live job data is unavailable, the application generates role-specific requirements using AI and predefined role hints.

### Step 4: Resume Skill Detection

The application extracts text from the uploaded resume and identifies relevant skills using regular expressions and keyword-based heuristics.

Suggested proficiency levels are generated based on the available resume information.

### Step 5: Skill Assessment

Students review the detected skills and adjust their proficiency levels based on their actual knowledge and experience.

### Step 6: Career Readiness Analysis

The application compares the student's current skill levels with the required proficiency levels for the selected career path.

It generates:

- Career readiness percentage
- Skill strengths
- Matched skills
- Skill gaps
- Missing skills
- Personalized learning resources
- Recommended review topics
- Soft skill recommendations

### Step 7: Repeat Assessment

Students can select **Analyze Another Resume** to upload a new resume, explore another career path, or reassess their skills.

## Readiness Scoring

Skill proficiency levels are represented numerically.

| Proficiency Level | Numerical Value |
|---|---:|
| Missing | 0 |
| Beginner | 1 |
| Mid (Intermediate) | 2 |
| Advanced | 3 |

For each required skill, the contribution is calculated as:

```text
Skill Contribution = min(Current Level / Required Level, 1)
```

The overall career readiness percentage is calculated as:

```text
Readiness Score = Average of Skill Contributions × 100
```

The resulting percentage is rounded.

Skills exceeding the required proficiency level do not compensate for skill gaps in other areas.

### Skill Assessment Status

| Status | Meaning |
|---|---|
| Strong | Current proficiency exceeds the required level |
| Met | Current proficiency matches the required level |
| Gap | Current proficiency is below the required level |
| Missing | No skill proficiency level is selected |

The readiness score represents the student's skill alignment with the selected career goal and is not a guarantee of employment.

## Current Limitations

- Resume proficiency estimates are based on keyword-based heuristics and should be reviewed by the student.
- Scanned or image-only resumes are not supported by the current text extraction process.
- AI-generated skill requirements and learning recommendations may be inaccurate or outdated.
- The AI model is instructed to generate exactly 10 unique skills, but the actual number may vary.
- Live job market data depends on JSearch API availability and usage limits.
- AI-generated fallback requirements do not represent verified live job market data.
- Historical progress tracking across multiple assessments is not fully implemented.
- The career readiness score is a skill-alignment indicator rather than a guarantee of employment.
- The application is currently configured for local development.
- Authentication, upload validation, privacy, and security should be reviewed before public deployment.

## Privacy and Data Security

MySkillCoach stores uploaded resumes, extracted resume text, and user profiles locally.

Role requirements and skill assessment summaries are sent to the configured external AI service for analysis and recommendation generation.

To protect user privacy:

- Do not commit uploaded resumes to GitHub.
- Do not commit local SQLite databases.
- Do not commit API keys or environment variables.
- Do not share personal user information publicly.
- Keep sensitive files and directories excluded through `.gitignore`.

## Project Status

MySkillCoach is a functional prototype developed collaboratively as part of the BUSI 293 course.

The application has been successfully tested in a local development environment, including resume uploads, live JSearch integration, AI-powered skill generation, skill gap analysis, career readiness scoring, and repeated resume assessments.

Production deployment and dependency compatibility in a fresh environment have not yet been verified.

Refer to `PROJECT_SCOPE.pdf` for additional information about the project scope and planned functionality.
