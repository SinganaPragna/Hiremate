
# Hiremate – Automated Resume Screening & Application Tracking System

## 1. Project Overview

Hiremate is a web-based Resume Screening and Application Tracking System designed to simplify and improve the recruitment process. It helps recruiters identify suitable candidates by automatically analyzing resumes and comparing them with specific job descriptions using Natural Language Processing (NLP) techniques.

In traditional recruitment, recruiters spend considerable time manually reviewing multiple resumes to identify candidates whose skills, qualifications, and experience match job requirements. Hiremate addresses this challenge by automating the resume screening process and providing a more efficient way to evaluate candidates.

The application uses the Sentence Transformers model (all-MiniLM-L6-v2) to generate semantic embeddings from resumes and job descriptions. Cosine Similarity is then applied to measure the semantic similarity between them and generate matching scores.

Recruiters can use these scores to evaluate candidate relevance, shortlist potentially suitable applicants, and manage application statuses through a centralized platform.

## 2. Problem Statement

Recruiters often receive a large number of resumes for a single job opening. Manually reviewing each resume and comparing candidate qualifications with job requirements is time-consuming and requires significant effort.

Traditional keyword-based screening methods may also overlook suitable candidates when their skills or experience are described using different words or terminology.

Hiremate aims to overcome these challenges by introducing NLP-based semantic resume matching, automated candidate evaluation, and application tracking functionality.

## 3. Objectives

- Automate the initial resume screening process.
- Reduce the manual effort involved in reviewing multiple resumes.
- Match candidate resumes with relevant job descriptions.
- Apply NLP techniques to understand the semantic meaning of resume content.
- Generate similarity scores to support candidate evaluation.
- Provide an organized platform for managing candidate applications.
- Improve the efficiency of the recruitment workflow.

## 4. Key Features

- **User Registration and Login:** Provides separate access for candidates and recruiters through the application.

- **Job Role Selection:** Allows candidates to browse and select relevant job categories or roles before applying.

- **Resume Upload:** Enables candidates to upload their resumes along with the required personal and professional details while submitting job applications.

- **Job Description Management:** Allows recruiters to select a job role and provide or manage the corresponding job description.

- **Resume Parsing:** Extracts relevant textual information, skills, qualifications, and experience from uploaded resumes.

- **Semantic Resume Matching:** Uses Sentence Transformers (all-MiniLM-L6-v2) to understand and compare resume content with job description requirements.

- **Similarity Score Generation:** Applies Cosine Similarity to calculate matching scores between candidate resumes and job descriptions.

- **Candidate Evaluation:** Displays analyzed candidate information and matching scores in a structured table, helping recruiters identify suitable applicants.

- **Missing Skills Feedback:** Identifies skills required by the job description that are missing from a candidate's resume and provides feedback to help candidates understand areas for improvement.

- **Application Status Management:** Enables recruiters to review applications and update candidate application statuses.

- **Application Status Tracking:** Allows candidates to log in and view the current status of their submitted job applications.

- **Centralized Recruitment Management:** Provides an organized platform for recruiters to manage job roles, candidate applications, resume screening, and recruitment activities.


## 5. Technologies Used

| Category | Technologies |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MongoDB |
| NLP Service | Python, Flask |
| NLP Model | Sentence Transformers |
| Pre-trained Model | all-MiniLM-L6-v2 |
| Similarity Technique | Cosine Similarity |
| Cloud Storage | Cloudinary |

## 6. System Workflow

Hiremate follows a two-sided recruitment workflow involving candidates and recruiters.

### Candidate Workflow

1. Candidates register or log in to the Hiremate application.
2. Candidates browse and select the relevant job category or role.
3. Candidates enter their personal and professional details required for the job application.
4. Candidates upload their resumes and submit their applications.
5. The submitted application details and resumes are stored in the system.
6. Candidates can log in to view and track the status of their submitted applications.
7. Candidates receive missing skills feedback based on the comparison between their resumes and the selected job description, helping them identify skills that need improvement.

### Recruiter Workflow

1. Recruiters log in to the recruiter platform.
2. Recruiters select the specific job role or category for which they want to screen candidates.
3. Recruiters provide the corresponding job description, including the required skills and qualifications.
4. The system retrieves candidate resumes submitted under the selected job role.
5. The NLP service processes the resumes and job description using the Sentence Transformers model (all-MiniLM-L6-v2).
6. The model generates semantic embeddings, and Cosine Similarity calculates the similarity scores between resumes and the job description.
7. The system identifies relevant and missing skills by comparing candidate resume content with job requirements.
8. An analyzed candidate results table is displayed with candidate details, matching scores, and relevant skill information.
9. Recruiters review the results, shortlist suitable candidates, and update their application statuses.
10. Updated application statuses are available for candidates to view through their accounts.

## 7. Project Architecture

Hiremate follows a full-stack architecture consisting of a frontend, backend, database, and NLP processing service.

- **Frontend Layer:** React.js provides the user interface for resume uploads, job description management, candidate evaluation, and application tracking.
- **Backend Layer:** Node.js and Express.js handle application requests, business logic, and communication between the frontend, database, and NLP service.
- **Database Layer:** MongoDB stores application-related information and candidate records.
- **NLP Processing Layer:** Python and Flask handle resume and job description text processing, semantic embedding generation, and similarity calculations.
- **Cloud Storage Layer:** Cloudinary is used for cloud-based file storage.

## 8. Screenshots

### Login Page
![Login Page](screenshots/login.png)

### Dashboard
![Dashboard](screenshots/dashboard.png)

### Resume Upload
![Resume Upload](screenshots/resume-upload.png)

### Job Description
![Job Description](screenshots/job-description.png)

### Resume Matching Score
![Resume Matching Score](screenshots/matching-score.png)

### Application Tracking
![Application Tracking](screenshots/application-tracking.png)

## 9. Project Structure

```text
Hiremate/
│
├── frontend/
│   ├── src/
│   └── package.json
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   └── package.json
│
├── python-service/
│   ├── app.py
│   └── requirements.txt
│
├── screenshots/
│
├── .gitignore
└── README.md
```

*Note: Update the folder and file names above to match your actual project structure.*

## 10. Installation and Setup

### Prerequisites

- Node.js and npm
- Python 3.x
- MongoDB
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/SinganaPragna/Hiremate.git
cd Hiremate
```

### Step 2: Install Backend Dependencies

```bash
cd backend
npm install
```

### Step 3: Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

### Step 4: Set Up the Python NLP Service

Navigate to the Python service directory and install the required dependencies:

```bash
cd python-service
pip install -r requirements.txt
```

### Step 5: Configure Environment Variables

Create the required `.env` files and configure the environment variables needed by your application, such as:

- MongoDB connection string
- JWT secret
- Cloudinary credentials
- NLP service configuration

Never upload actual passwords, API keys, or secret credentials to GitHub.

### Step 6: Run the Application

Start the backend, frontend, and Python Flask service in their respective terminals using the commands configured in your project.

## 11. Future Enhancements

- Improve resume parsing accuracy and support additional resume formats.
- Introduce advanced candidate filtering based on skills and experience.
- Provide detailed recruitment analytics and reports.
- Enhance candidate recommendations using additional NLP techniques.
- Add advanced search and filtering capabilities.
- Improve the overall recruitment management experience.

