# AI-Powered Resume Evaluator

An LLM-powered Resume Evaluator that automates resume parsing, candidate analysis, and job-description matching using Python and Cloudflare Workers AI.

The application extracts structured information from PDF and DOCX resumes, compares candidate profiles against a given job description, generates match scores with reasoning, and ranks candidates based on their relevance to the role.

## Overview

Recruitment often involves manually reviewing multiple resumes to identify candidates who best match a job description.

This project simplifies that process by using Large Language Models (LLMs) to extract relevant candidate information and evaluate how closely each resume aligns with the job requirements.

It processes multiple resumes, generates structured candidate profiles, evaluates their compatibility with a job description, and displays the highest- and lowest-matching candidates.

## Key Features

- **Multiple Resume Support:** Processes PDF and DOCX resume files.
- **Automated Information Extraction:** Extracts candidate names, contact details, skills, experience, education, projects, and certifications.
- **Job Description Analysis:** Extracts required skills, preferred skills, responsibilities, and educational requirements.
- **LLM-Powered Matching:** Uses an LLM to compare candidate profiles against job requirements.
- **Structured Data Validation:** Uses Pydantic models to validate extracted information.
- **Match Scoring:** Generates candidate match percentages from 0 to 100.
- **Candidate Evaluation:** Identifies matching skills, missing skills, and experience suitability.
- **Candidate Ranking:** Displays the top two and lowest two candidates based on their scores.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Cloudflare Workers AI | LLM inference API |
| Meta Llama 3.3 70B | Resume parsing and candidate evaluation |
| OpenAI Python SDK | API client compatible with the Cloudflare AI endpoint |
| Pydantic | Structured data validation |
| pypdf | PDF text extraction |
| python-docx | DOCX text extraction |
| JSON | Structured LLM responses |
| python-dotenv | Environment variable management |
| uv | Python dependency and environment management |

## System Architecture

The application follows a multi-stage LLM processing pipeline.

1. **Input Stage:** Reads a predefined job description and resumes from the local resumes directory.
2. **Document Processing:** Extracts text from PDF and DOCX files.
3. **Job Description Parsing:** Sends the job description to the LLM and extracts structured job requirements.
4. **Resume Parsing:** Sends each resume's extracted text to the LLM to generate a structured candidate profile.
5. **Data Validation:** Validates the extracted information using Pydantic models.
6. **Candidate Matching:** Compares the structured resume data with the job requirements.
7. **Scoring and Evaluation:** Generates a match percentage, matching skills, missing skills, and a final verdict.
8. **Ranking:** Sorts candidates and displays the top two and lowest two candidates.

## Project Structure

```text
day5_miniproject/
│
├── resume_evaluator.py       # Main application
├── README.md                 # Project documentation
├── pyproject.toml            # Project dependencies and configuration
├── uv.lock                   # Dependency lock file
├── .python-version           # Python version configuration
├── .gitignore                # Git ignore rules
│
├── src/
│   └── day5_miniproject/
│       └── __init__.py
│
└── resumes/                  # Local resume files (not committed)
    ├── candidate_1.pdf
    ├── candidate_2.docx
    └── ...
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd day5_miniproject
```

### 2. Install uv

If uv is not already installed:

```bash
brew install uv
```

### 3. Install Dependencies

```bash
uv sync
```

### 4. Configure Environment Variables

Create a `.env` file in the project root:

```env
CLOUDFLARE_API_KEY=your_cloudflare_api_key
CLOUDFLARE_ACCOUNT_ID=your_cloudflare_account_id
```

You need a Cloudflare account with access to Workers AI.

**Security:** Never commit your `.env` file or expose API credentials publicly.

### 5. Add Resumes

Create a directory named `resumes` in the project root:

```bash
mkdir -p resumes
```

Place the candidate resumes inside this directory.

Supported formats:

- PDF
- DOCX

### 6. Run the Application

```bash
uv run python resume_evaluator.py
```

Alternatively, after activating the virtual environment:

```bash
python resume_evaluator.py
```

## LLM Configuration

The project uses Cloudflare Workers AI through an OpenAI-compatible Python client.

**Configured model:**

```text
@cf/meta/llama-3.3-70b-instruct-fp8-fast
```

The application uses the model for two major tasks:

- Job Description Parsing: Extracting structured job requirements.
- Resume Evaluation: Extracting candidate information and evaluating job compatibility.

The model returns JSON responses, which are parsed and validated using Python and Pydantic.

## Evaluation Output

For every processed resume, the application generates:

- Candidate information
- Matching skills
- Missing important skills
- Experience requirement status
- Overall match percentage
- Final evaluation verdict

The application then sorts the candidates by their match scores and displays:

- Top 2 Candidates
- Lowest 2 Candidates

## Future Improvements

Potential improvements planned for future versions:

- Improve resume extraction accuracy, especially for complex and scanned PDFs.
- Add more robust handling of missing or malformed LLM responses.
- Improve candidate name and contact information extraction.
- Introduce a more consistent and explainable scoring mechanism.
- Add support for additional document formats.
- Build a web-based interface for uploading resumes and job descriptions.
- Store candidate evaluation history in a database.
- Add evaluation metrics and test cases to measure matching accuracy.

## Limitations

- The current application uses a predefined job description in the source code.
- Resume files must be placed in the local `resumes/` directory.
- Extraction quality depends on the document text and LLM response.
- Match scores are LLM-generated and should be treated as decision-support estimates, not definitive hiring decisions.
- The current version is a command-line application and does not include a web interface.

## Disclaimer

This project is intended for educational and experimental purposes. Candidate rankings should not be used as the sole basis for recruitment decisions. Human review is essential.

## Author

**Arshpit Kharbanda**

AI / ML Enthusiast | Aspiring AI Engineer

---

*Built with Python, Pydantic, and Cloudflare Workers AI.*