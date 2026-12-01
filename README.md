<div align="center">
  <h1>🎯 Prepora</h1>
  <p><strong>AI voice mock interviews with ML-picked questions and scored feedback</strong></p>

  <img src="https://img.shields.io/badge/-Next.js_15-black?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/-scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/-Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white" alt="Firebase" />
</div>

---

## Overview

Prepora runs a spoken mock interview. You pick a role, experience level, tech stack and interview type. An AI interviewer asks questions out loud, you answer by voice, and you get scored feedback on both content and delivery.

The questions and scores come from Python ML models in `ml_models/`, which the Next.js API routes call. Most interview apps send everything to an LLM instead.

## Features

- **Voice interview:** questions are spoken with ElevenLabs / Deepgram text-to-speech, and answers are transcribed with Deepgram speech-to-text (browser Web Speech API as a fallback)
- **ML question selection:** a TF-IDF + cosine-similarity recommender picks questions that match the role, stack, difficulty and interview type
- **Speech scoring:** each answer is scored for filler words, repetition, pauses, speaking pace, vocabulary richness and structure
- **Outcome prediction:** a Random Forest / Logistic Regression model, trained on about 53k candidate interview records, predicts how the interview would go
- **Dashboard:** Firebase Auth sign-in, onboarding, past interviews with a feedback page for each, analytics, achievements and a profile page

## How the ML works

| Model | File | Data | Method |
|---|---|---|---|
| Question recommender | `ml_models/question_recommender.py` | `dataset/Software Questions.csv` (~380 questions, with category + difficulty) | Text cleaning → TF-IDF (1,000 features) → cosine similarity, filtered by category and difficulty |
| Interview predictor | `ml_models/interview_predictor.py` | `dataset/Data - Base.csv` (~53k candidate records: fluency, confidence and other ratings) | Random Forest (100 trees, depth 10) and Logistic Regression on an 80/20 split; the more accurate one is kept |
| Speech analyzer | `ml_models/speech_analyzer.py` | Transcribed answer text + duration | Filler-word rate, repetition, pause rate, words per minute, vocabulary and sentence-structure checks → quality and confidence scores |

`ml_models/train_simple_pipeline.py` trains all three models and saves them as `.pkl` files in `ml_models/trained_models/`. The API routes run the Python scripts (`generate_questions.py`, `analyze_speech.py`, `interview_predictor.py`) as subprocesses. More detail is in [`ml_models/README.md`](ml_models/README.md) and [`HOW_ML_MODELS_WORK.md`](HOW_ML_MODELS_WORK.md).

## Tech stack

| Area | Tools |
|---|---|
| Frontend | Next.js 15 (App Router), TypeScript, Tailwind CSS, shadcn/ui |
| ML | Python, pandas, scikit-learn, NLTK / TextBlob |
| Voice | Deepgram (speech-to-text + text-to-speech), ElevenLabs (text-to-speech) |
| Data & auth | Firebase Firestore, Firebase Auth, Firebase Admin SDK |

## Getting started

### Prerequisites

- Node.js 18+
- Python 3.8+
- A Firebase project, plus Deepgram and ElevenLabs API keys

### 1. Clone and install

```bash
git clone https://github.com/Harsh-Tandel27/prepora.git
cd prepora
npm install
```

### 2. Set up the Python models

The API routes call `ml_models/venv_mac/bin/python`, so the virtual environment **must be named `venv_mac`**:

```bash
cd ml_models
python3 -m venv venv_mac
source venv_mac/bin/activate
pip install -r requirements.txt
python train_simple_pipeline.py   # writes the .pkl files to ml_models/trained_models/
cd ..
```

> On Windows, the routes need `venv_mac/Scripts/python.exe` instead. Either edit the path in `app/api/**/route.ts`, or use WSL.

### 3. Environment variables

Create a `.env.local` file in the project root:

```env
# Firebase (client)
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=
NEXT_PUBLIC_FIREBASE_PROJECT_ID=
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
NEXT_PUBLIC_FIREBASE_APP_ID=
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=

# Firebase Admin (server)
FIREBASE_ADMIN_PROJECT_ID=
FIREBASE_ADMIN_CLIENT_EMAIL=
FIREBASE_ADMIN_PRIVATE_KEY=

# Voice
DEEPGRAM_API_KEY=
NEXT_PUBLIC_ELEVENLABS_API_KEY=

# App
NEXT_PUBLIC_BASE_URL=http://localhost:3000
```

### 4. Run

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Usage

1. Sign up and open **Create Interview**.
2. Choose the role, level, tech stack, interview type (technical, behavioral, system design, case study or mixed) and number of questions.
3. Start the interview. Listen to each question, answer out loud, and submit when you're done.
4. Open the feedback page to see your content scores, your speech-quality and confidence scores, and the predicted outcome.

## Project structure

```
prepora/
├── app/
│   ├── (auth)/                 sign-in / sign-up
│   ├── (root)/                 dashboard, interview creation, interview + feedback pages
│   └── api/
│       ├── interview/generate  ML question generation
│       ├── feedback/generate   speech analysis + outcome prediction
│       ├── ml/                 direct model endpoints
│       ├── deepgram/           speech-to-text and text-to-speech
│       └── tts/                ElevenLabs text-to-speech
├── components/                 VoiceInterview, InterviewForm, UI components
├── lib/                        server actions and utilities
├── firebase/                   client + admin SDK setup
├── ml_models/                  Python models, training and inference scripts
├── dataset/                    training data (questions + candidate records)
└── types/, constants/, public/
```
