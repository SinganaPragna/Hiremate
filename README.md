
# Hiremate – Resume Screening & Application Tracking System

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

- **Resume Upload:** Allows recruiters to upload candidate resumes through the web application.
- **Job Description Management:** Enables recruiters to add and manage job descriptions.
- **Resume Parsing:** Extracts relevant textual information from uploaded resumes.
- **Semantic Resume Matching:** Uses Sentence Transformers to understand and compare resume and job description content.
- **Similarity Score Generation:** Applies Cosine Similarity to calculate matching scores.
- **Candidate Evaluation:** Helps recruiters identify candidates whose profiles are relevant to job requirements.
- **Application Tracking:** Allows recruiters to manage and monitor candidate application statuses.
- **Centralized Management:** Provides an organized interface for handling recruitment-related information.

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

1. The recruiter accesses the Hiremate web application.
2. The recruiter uploads candidate resumes.
3. The recruiter provides the relevant job description.
4. The backend processes the uploaded resume and communicates with the Python Flask NLP service.
5. The system extracts the relevant textual information from the resume.
6. The Sentence Transformers model (all-MiniLM-L6-v2) converts the resume and job description text into semantic embeddings.
7. Cosine Similarity measures the similarity between the generated embeddings.
8. The system generates a matching score to help evaluate candidate relevance.
9. Recruiters can review candidate information and manage application statuses.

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

