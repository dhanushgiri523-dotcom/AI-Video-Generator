AI Video Course Generator

An AI-powered educational video creation platform that transforms user-provided topics into structured learning videos with generated scripts, intelligent scene planning, text-to-speech narration and interactive learning features.

"Version" (https://img.shields.io/badge/version-1.0.0-blue)
"Platform" (https://img.shields.io/badge/platform-Web%20Application-purple)
"AI" (https://img.shields.io/badge/AI-Google%20Gemini-orange)
"Frontend" (https://img.shields.io/badge/frontend-React%20%2B%20TypeScript-blue)
"Backend" (https://img.shields.io/badge/backend-Node.js%20%2B%20Express-green)

1. Project Overview

AI Video Course Generator is a web-based application designed to simplify educational video creation. It combines generative AI, Natural Language Processing, automated slide rendering, speech synthesis and video processing to convert educational topics into narrated video lessons.

The platform provides two learning-content generation modes:

- Crash Course: A shorter, topic-focused learning experience.
- Full Course: A more comprehensive, multi-part learning experience.

The application also includes interactive quiz functionality and user-facing video management features.

2. Vision

To make educational content creation more accessible by using intelligent automation to transform complex learning topics into engaging, structured and multilingual video lessons.

3. Mission

- Simplify the creation of educational videos.
- Reduce the manual effort involved in preparing scripts, slides and narration.
- Use NLP techniques to identify and prioritize important concepts.
- Support multilingual educational content.
- Improve learning engagement through interactive assessments.
- Provide an integrated platform for generating and managing educational videos.

4. Problem Statement

Creating educational videos manually requires several activities, including researching topics, preparing scripts, organizing concepts, designing slides, recording narration and editing video content.

These activities can be time-consuming and require different technical skills.

This project addresses the problem by integrating AI-based content generation, NLP-based scene planning, automated slide creation, speech synthesis and video processing into one workflow.

5. Project Objectives

1. Generate educational scripts using generative AI.
2. Organize generated content into meaningful scenes.
3. Apply TextRank-based NLP techniques to prioritize important concepts.
4. Automatically create presentation slides.
5. Generate narration using text-to-speech technology.
6. Combine visual slides and narration into video output.
7. Support multiple languages.
8. Provide interactive quizzes and learning analytics.
9. Support user authentication and video management.

6. Key Features

Video Generation and Scene Planning

- AI-assisted educational script generation using Google Gemini.
- TextRank-based scene importance ranking.
- Crash Course and Full Course generation modes.
- Automated HTML slide creation and rendering using Puppeteer.
- Text-to-speech narration.
- Asynchronous generation pipeline with job progress tracking.
- Multilingual content generation support.

Interactive Learning

- AI-assisted quiz generation based on video content.
- Multiple-choice questions.
- Question explanations.
- Quiz score and performance tracking, subject to database configuration.

User Interface and Authentication

- Responsive React-based interface.
- Dashboard for accessing project features.
- User authentication through Supabase.
- Video library and learning-related dashboard sections.

Cloud Storage Integration

- Optional Google Drive OAuth integration.
- User-specific cloud video storage.
- Encrypted storage of OAuth refresh tokens.
- Video streaming support through the backend.

Note: Google Drive, quiz persistence and analytics depend on the corresponding external service configuration and database setup.

7. Technology Stack

Backend

- Node.js
- Express.js
- Google Gemini API
- JavaScript-based TextRank NLP implementation
- TF-IDF and cosine similarity
- PageRank power iteration
- Puppeteer
- Microsoft Edge TTS integration
- FFmpeg
- Google Drive API
- Supabase Admin SDK
- PostgreSQL
- AES-256-CBC token encryption

Frontend

- React
- TypeScript
- Vite
- Tailwind CSS
- Framer Motion
- Lucide React
- Axios
- Supabase JavaScript Client

Development Tools

- Visual Studio Code
- Git and GitHub
- npm
- Python (for the TTS engine)
- FFmpeg

8. System Architecture

flowchart TD
    A[User] --> B[React Frontend]
    B --> C[Express Backend]

    C --> D[Authentication Middleware]
    D --> E[Video Generation Pipeline]

    E --> F[Gemini Script Generation]
    F --> G[TextRank NLP Scene Planning]
    G --> H[Puppeteer Slide Rendering]
    H --> I[Text-to-Speech]
    I --> J[FFmpeg Video Assembly]

    J --> K[Generated MP4 Video]
    K --> L[Video Library]
    K --> M[Google Drive Integration]

    C --> N[Quiz Services]
    N --> O[Supabase PostgreSQL]

    D --> O

9. Video Generation Workflow

1. Topic Analysis: The system analyzes the requested educational topic.
2. Script Generation: Gemini generates structured educational content.
3. TextRank Scene Planning: NLP processing identifies important sentences and concepts.
4. Slide Generation: Puppeteer renders the structured scenes into slide frames.
5. Narration Generation: Text-to-speech generates audio narration.
6. Video Assembly: FFmpeg combines slide frames and narration into an MP4 video.
7. Output Management: The generated video is made available through the application's video management workflow.

10. TextRank-Based Intelligent Scene Selection

10.1 Introduction

TextRank is a graph-based ranking algorithm for Natural Language Processing inspired by the PageRank algorithm.

It can be used to estimate the relative importance of sentences by representing their relationships as a weighted graph.

10.2 Why TextRank Is Used

Educational scripts may contain introductory explanations, supporting information and important concepts.

TextRank provides an algorithmic prioritization layer to:

- Identify important sentences.
- Measure sentence relationships.
- Calculate relative importance scores.
- Support scene-level visual prioritization.
- Improve the organization of generated educational content.

10.3 TextRank Architecture

flowchart TD
    A[AI Generated Script] --> B[Sentence Segmentation]
    B --> C[Text Preprocessing]
    C --> D[TF-IDF Representation]
    D --> E[Cosine Similarity]
    E --> F[Weighted Sentence Graph]
    F --> G[PageRank Power Iteration]
    G --> H[Sentence Importance Scores]
    H --> I[Scene Planning]
    I --> J[Visual Emphasis]

10.4 Mathematical Foundation

A. TF-IDF Representation

Term Frequency:

[
TF(t,d)=\frac{f_{t,d}}{|d|}
]

Inverse Document Frequency:

[
IDF(t,D)=
\ln\left(1+\frac{|D|}{1+|{d\in D:t\in d}|}\right)+1
]

TF-IDF:

[
TFIDF(t,d)=TF(t,d)\times IDF(t,D)
]

B. Cosine Similarity

[
Sim(A,B)=\frac{A\cdot B}{|A||B|}
]

C. TextRank

[
WS(V_i)=(1-d)+d
\sum_{V_j\in In(V_i)}
\frac{W_{ji}}{\sum_{V_k\in Out(V_j)}W_{jk}}
WS(V_j)
]

The damping factor used in the documented algorithm is (d=0.85).

10.5 Scene Planning Output

The scene planner can use importance information such as:

- "importanceScore"
- "textRankRank"
- "visualEmphasis"
- "keyConcepts"

These values help prioritize important educational concepts during scene organization.

11. Supported Languages

The project is designed to support the following languages:

Language| Code
English| en
Hindi| hi
Kannada| kn
Tamil| ta
Telugu| te
Malayalam| ml
Bengali| bn
Marathi| mr

Voice availability depends on the configured TTS service.

12. Installation and Setup

Prerequisites

- Node.js 18 or later
- npm
- Python for the TTS engine
- FFmpeg
- Google Gemini API credentials
- Supabase project credentials

Clone the Repository

git clone https://github.com/dhanushgiri523-dotcom/AI-Video-Generator.git
cd AI-Video-Generator

Backend Setup

cd backend
npm install

Create a "backend/.env" file:

PORT=5000
GOOGLE_API_KEY=your_gemini_api_key

SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

FRONTEND_URL=http://localhost:5173
CORS_ORIGINS=http://localhost:5173

Add the Google Drive OAuth variables if that integration is being used:

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=http://localhost:5000/api/google-drive/callback
GOOGLE_DRIVE_ENCRYPTION_KEY=your_64_character_hex_key

Frontend Setup

Open another terminal:

cd frontend
npm install

Create a "frontend/.env" file:

VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_API_URL=http://localhost:5000/api

Install FFmpeg

Windows: Download FFmpeg from https://ffmpeg.org/download.html and add its "bin" directory to the system PATH.

macOS:

brew install ffmpeg

Linux:

sudo apt install ffmpeg

Run the Application

Start the backend:

cd backend
npm run dev

Start the frontend in a separate terminal:

cd frontend
npm run dev

Open the local frontend address shown by Vite, normally:

http://localhost:5173

13. Project Structure

AI-Video-Generator/
│
├── backend/
│   ├── scripts/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── routes/
│   │   └── services/
│   │       └── tts/
│   ├── generated/
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── app/
│   │   │   ├── components/
│   │   │   └── contexts/
│   │   └── styles/
│   └── package.json
│
├── supabase/
│   └── migrations/
│
├── README.md
├── DEPLOYMENT.md
├── RENDER_DEPLOY.md
├── docker-compose.yml
└── .gitignore

14. API Reference

Video Generation

Method| Endpoint| Purpose
POST| "/api/video/analyze"| Analyze a requested topic
POST| "/api/video/crash-course"| Start crash course generation
POST| "/api/video/full-course/part"| Generate a full-course part
GET| "/api/video/status/:jobId"| Check generation progress
GET| "/api/video/list"| Retrieve video list
POST| "/api/video/text-rank/analyze"| Analyze TextRank output

Quiz and Analytics

Method| Endpoint| Purpose
GET| "/api/quiz/:jobId"| Retrieve a quiz
POST| "/api/quiz/result"| Submit quiz results
GET| "/api/quiz/results"| Retrieve quiz history
GET| "/api/quiz/stats"| Retrieve quiz statistics

Google Drive

Method| Endpoint| Purpose
GET| "/api/google-drive/auth-url"| Generate OAuth authorization URL
GET| "/api/google-drive/callback"| Process OAuth callback
GET| "/api/google-drive/status"| Check connection status
GET| "/api/google-drive/stream/:fileId"| Stream a Drive video
POST| "/api/google-drive/disconnect"| Disconnect Google Drive

API availability and behavior should be confirmed against the current backend implementation.

15. Security Considerations

- Keep API keys and service-role credentials in environment variables.
- Never commit actual ".env" files.
- Use authentication middleware for protected API operations.
- Protect OAuth credentials and refresh tokens.
- Keep the Google Drive encryption key private.
- Use ".env.example" files containing placeholders rather than real credentials.

16. Testing and Validation

The project should be validated across the following areas:

- Frontend production build.
- Backend syntax and startup.
- AI script generation.
- TextRank scene planning.
- Slide rendering.
- TTS narration.
- FFmpeg video assembly.
- Authentication and database access.
- Quiz persistence and analytics.
- Google Drive OAuth and streaming.

17. Challenges and Technical Considerations

Some integration areas require external services and configuration. These include:

- Gemini API quota and model availability.
- TTS service availability and fallback behavior.
- Supabase schema and database connectivity.
- Google Drive OAuth configuration.
- Video processing dependencies and resource usage.

18. Future Enhancements

- Automatic subtitle generation.
- Additional slide themes and video templates.
- Custom narration voice selection.
- Advanced video editing.
- Additional learning analytics.
- Export and publishing integrations.
- Improved generation performance.
- More language and voice options.

19. Author and Project Acknowledgement

Dhanush Giri

GitHub: "@dhanushgiri523-dotcom" (https://github.com/dhanushgiri523-dotcom)

Repository: "AI Video Course Generator" (https://github.com/dhanushgiri523-dotcom/AI-Video-Generator)

This repository is maintained under my GitHub account. The project originated as collaborative development, and its existing Git history preserves the contributions of the original contributors.

20. Acknowledgements

- Google Gemini for AI-assisted content generation.
- Microsoft Edge TTS for speech synthesis.
- Puppeteer for automated slide rendering.
- FFmpeg for video processing.
- Supabase for authentication and database services.
- Open-source libraries and tools used in the application.

---

AI Video Course Generator — Transforming educational topics into structured video learning experiences.