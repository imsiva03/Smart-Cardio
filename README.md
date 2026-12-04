# Smart Cardio (CardioSense)

Smart Cardio is a prototype web application for cardiac patient monitoring and patient–doctor communication. It analyzes patient health messages, assigns a severity label, and displays patient records and conversations in a doctor monitoring panel.

The project demonstrates how natural language processing (NLP), simple risk scoring, and a lightweight web application can support a simulated remote monitoring workflow.

> **Important:** This is an educational prototype, not a medical device or emergency response service. It does not contact doctors, nurses, ambulances, or emergency services. Do not use it for actual clinical decisions or patient care.

## Features

- **Patient portal:** Search for a patient ID, view stored vital signs, send health updates, and read doctor replies.
- **Doctor panel:** Browse and filter patients by status, view health information and conversation history, and send replies.
- **Hybrid text classification:** Combines a weighted sentiment lexicon and a Naive Bayes classifier to categorize messages as `NORMAL`, `CONCERNING`, or `EMERGENCY`.
- **Risk scoring:** Updates a patient risk indicator using the message classification and stored systolic blood pressure, cholesterol, and heart rate.
- **Simulated alerts:** Records concerning and emergency messages in the database and displays emergency feedback in the patient portal.
- **Persistent records:** Stores patient information, messages, alert records, and doctor notes in SQLite.

## Technology stack

| Layer | Technology |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Text analysis | Rule-based lexicon and Naive Bayes (Python standard library) |
| Database | SQLite |
| Data import | CSV |
| Optional WSGI server | Gunicorn |

## Getting started

### 1. Prerequisites

- Python 3 (3.11 or newer recommended; the project does not pin a Python version)
- Git
- A web browser

### 2. Clone and install

```bash
git clone https://github.com/imsiva03/Smart-Cardio.git
cd Smart-Cardio
python -m venv .venv
```

Activate the virtual environment for your operating system.

**Windows (Command Prompt):**

```bat
.venv\Scripts\activate.bat
```

**macOS/Linux:**

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

### 3. Prepare sample patient data

The original `cardio.csv` dataset is not included in this repository. The application can start without it, but its patient lists will initially be empty.

Create a file named `cardio.csv` in the project root (next to `app.py`) using the example below. These are fictional demonstration records, not real patient data.

```csv
Patient_ID,Age,Gender,Heart_Rate,BP_Systolic,BP_Diastolic,Cholesterol_Level,Sentiment,Alert_Level,Doctor_Feedback
PT-1,50,Female,72,120,80,185,NORMAL,NORMAL,Demo record
PT-2,60,Male,82,135,85,210,CONCERNING,NURSE,Demo record
```

The application automatically creates `cardiosense.db` and imports the CSV on startup if the patients table is empty. Adding or changing CSV rows after the database has been populated does not automatically update existing records.

### 4. Start the application

```bash
python app.py
```

Open either interface in your browser:

| Interface | Local URL |
| --- | --- |
| Patient portal | http://127.0.0.1:5000/ |
| Doctor panel | http://127.0.0.1:5000/doctor |

Press `Ctrl+C` in the terminal to stop the server.

## Try the demo

1. Open the patient portal and select `PT-1` from the patient list.
2. Enter a fictional health update, such as `I feel good today.`
3. Open the doctor panel in a separate browser tab.
4. Select the same patient to view the message and status.
5. Send a demonstration reply from the doctor panel and return to the patient portal to see the reply appear.

The two portals periodically refresh data through the Flask API. Messages are entered in the web interface; there is no external SMS gateway.

## Architecture

```mermaid
flowchart TD
    P[Patient portal] <-->|HTTP / JSON| A[Flask API]
    D[Doctor panel] <-->|HTTP / JSON| A
    A --> S[Text analysis]
    S --> L[Weighted lexicon]
    S --> N[Naive Bayes]
    L --> M[Severity decision]
    N --> M
    M --> R[Heuristic risk update and alert records]
    R --> DB[(SQLite database)]
    A <--> DB
    C[Local cardio.csv] -->|Initial import| DB
```

Text alternative: Both browser portals communicate with Flask. A submitted message is evaluated by two text classifiers, and their results are combined into a severity label. Flask updates the risk indicator and saves messages and any alert records to SQLite. The CSV provides initial patient records.

## How message analysis works

1. The lexicon identifies weighted positive and negative words, intensity modifiers, and alert keywords.
2. Naive Bayes calculates class scores using predefined class priors and word likelihoods.
3. If the classifiers agree, their shared label becomes the final result. If they disagree, the more severe label is selected.
4. The backend updates the patient's status and heuristic risk score, stores the message, and creates a simulated alert for concerning or emergency labels.

The classifier probabilities and risk scores are not validated medical probabilities. The repository contains fixed classifier values, not a model training or evaluation pipeline.

## Project structure

```text
Smart-Cardio/
├── app.py                # Flask routes, classification and risk updates
├── database.py           # SQLite schema and initial CSV import
├── sentiment.py          # Lexicon and Naive Bayes classifiers
├── count.py              # Optional word-frequency analysis of local CSV
├── templates/
│   ├── dashboard.html    # Patient portal
│   └── doctor.html       # Doctor monitoring panel
├── requirements.txt      # Flask and Gunicorn dependencies
├── HOW_TO_RUN.txt        # Original local setup instructions
├── procfile.txt          # Gunicorn launch command reference
└── .gitignore            # Excludes patient CSV, database and Python caches
```

The local `cardio.csv` and generated `cardiosense.db` files are intentionally excluded from version control.

## API overview

| Method | Endpoint | Purpose |
| --- | --- | --- |
| GET | `/api/patients` | List patients and latest message information |
| GET | `/api/patients/<patient_id>` | Fetch a patient record |
| POST | `/api/analyze` | Analyze and store a message, update status and risk |
| GET | `/api/sms/<patient_id>` | Fetch recent patient messages |
| GET | `/api/alerts` | List unresolved alert records |
| GET | `/api/stats` | Fetch aggregate patient and alert counts |
| POST | `/api/doctor-reply` | Store a doctor's reply |
| GET | `/api/doctor-reply/<patient_id>` | Fetch recent doctor replies |
| POST | `/api/notes` | Store a doctor note |

These endpoints are provided for local demonstration. They do not implement authenticated patient or clinician access.

## Current limitations

- The application has no clinical validation, published accuracy metrics, or calibration of its severity and risk scores.
- Text analysis uses a small English word vocabulary and does not reliably understand negation, context, misspellings, or multilingual messages.
- Emergency and nurse notifications are simulated database entries and interface messages; no external notification or dispatch service is connected.
- Vital signs come from imported data; live device measurements are not integrated.
- Access controls, patient isolation, and production-grade privacy and security protections are not implemented. Use synthetic data only in a controlled local environment.
- The repository does not include the original dataset, pinned dependency versions, or an automated test suite.

## Future improvements

- Add a bundled synthetic sample dataset and automated tests.
- Evaluate classifier performance on appropriately sourced, labeled data.
- Improve text interpretation and handle uncertainty explicitly.
- Add authentication, role-based access, data validation, and audit logging.
- Improve keyboard navigation, accessible labels, and screen-reader support.
- Clearly separate simulated alerts from any future, properly validated notification integration.

## Contributing 

Suggestions and bug reports can be shared through the [repository's Issues page](https://github.com/imsiva03/Smart-Cardio/issues).


**Repository:** [imsiva03/Smart-Cardio](https://github.com/imsiva03/Smart-Cardio)
