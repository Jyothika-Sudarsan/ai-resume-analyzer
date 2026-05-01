# 🤖 AI Resume Analyzer

## 📌 Overview

The **AI Resume Analyzer** is a web-based application that evaluates resumes and provides intelligent, job-specific feedback.

It analyzes resumes based on:

* 🎯 Job Title
* 🏢 Company Role
* 📋 Job Requirements

The system generates **structured scores and actionable insights** to help users improve their resumes for specific job applications.

## 🚀 Features

* 📄 Upload and analyze resumes
* 🎯 Job-specific evaluation (role + company + requirements)
* 🤖 AI-powered feedback using Puter API
* 📊 Detailed scoring system:

  * Tone & Style
  * Content Quality
  * Structure
  * Skills
  * ATS Score
* 🔐 Authentication using Puter
* ☁️ Cloud storage via Puter
* ⚡ Fast UI with React + Zustand

## 🧪 Tech Stack

* **Frontend:** React (Vite)
* **State Management:** Zustand
* **Backend Services:** Puter (Auth + AI API + Cloud Storage)
* **Language:** TypeScript 
## 📂 Project Structure

```bash
ai-resume-analyzer/
├── app/
├── public/
├── package.json
├── vite.config.ts
├── README.md
```

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/Jyothika-Sudarsan/ai-resume-analyzer.git
cd ai-resume-analyzer
```

### 2. Install dependencies

```bash
npm install
```

### 3. Run the application

```bash
npm run dev
```

👉 Open in browser:

```
http://localhost:5173
```



## 📊 How It Works

1. User selects **job role, company, and requirements**
2. Resume is uploaded and stored using **Puter cloud storage**
3. Resume content is analyzed using **Puter AI APIs**
4. System generates:

   * Section-wise scores
   * ATS compatibility score
   * Improvement suggestions
5. Results are displayed in an intuitive dashboard



## 📈 Future Improvements

* Add real-time resume editing suggestions
* Improve AI scoring accuracy
* Support multiple job domains
* Deploy as a scalable web application


