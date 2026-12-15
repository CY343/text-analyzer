# Text Analyzer

A full-stack web app that classifies the sentiment of any text as positive or negative and keeps a history of past analyses.

## Screenshot

![Text Analyzer screenshot](docs/screenshot.png)

## Tech Stack

- **Frontend:** React (Vite), JavaScript
- **Backend:** Python, FastAPI
- **Database:** SQLite with SQLAlchemy
- **NLP model:** DistilBERT (`distilbert-base-uncased-finetuned-sst-2-english`), a pretrained model loaded through Hugging Face `transformers`

## How It Works

1. The user types text in the React page and clicks Analyze.
2. React sends `POST /analyze` with the text as JSON.
3. FastAPI runs the text through the sentiment model, saves the result in SQLite, and returns the label and score.
4. On page load (and after each analysis), React calls `GET /history` and displays the saved results.

The model is pretrained. My work is the application around it: the API, database, and frontend, including request validation with Pydantic, loading and error states, and CORS configuration.

## Run Locally

**Requirements:** Python 3.12, Node.js

### Backend

```powershell
cd backend
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn main:app --reload --port 8080
```

The first start downloads the model (about 250 MB). The SQLite file `analyzer.db` is created automatically.
API docs: http://127.0.0.1:8080/docs

### Frontend

In a second terminal:

```powershell
cd frontend
npm install
npm run dev
```

Open http://localhost:5173

## API Endpoints

| Method | Path       | Description                                   |
|--------|------------|-----------------------------------------------|
| GET    | `/`        | Health check                                  |
| POST   | `/analyze` | Body: `{"text": "..."}`. Returns label, score |
| GET    | `/history` | Returns saved analyses, newest first          |

## What I Learned

- **How a frontend and backend communicate.** React sends HTTP requests with JSON to FastAPI, which validates the data with Pydantic, runs the model, and saves results with SQLAlchemy. Testing endpoints in FastAPI's `/docs` page before building the UI made debugging much easier.
- **CORS.** My first request from React (port 5173) to FastAPI (port 8080) was blocked by the browser. I fixed it by adding `CORSMiddleware` on the backend and learned why browsers enforce this.
- **Reading errors.** I debugged a 500 error by reading the last line of the traceback, and found that a misspelled column name and a misplaced line of code were the causes.
- **React state and effects.** I used `useState` to store input, results, and loading/error status, and `useEffect` to load saved history from the database when the page opens.

## Future Improvements

- Evaluate the model on a labeled dataset and report accuracy, precision, and recall
- Compare against a simple baseline (TF-IDF + logistic regression)
- Add neutral/low-confidence handling
- Deploy the app online
