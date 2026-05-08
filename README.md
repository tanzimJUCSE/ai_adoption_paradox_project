# The AI Adoption Paradox

**Final project theme:** AI usage, AI ecosystem growth, and AI misuse/risk incidents  
**Main question:** As generative AI tools become more available, what patterns can we observe in real-world AI incident reporting?

This project is designed as a graduate-level Jupyter Notebook report. It uses Python to collect, clean, analyze, visualize, and interpret open-source datasets related to the rapid growth of AI tools and documented AI failures or misuse.

## Project summary

The project investigates the tension between AI adoption and AI risk. Instead of only asking whether AI is popular, the notebook asks a more mature data science question:

> As the generative AI ecosystem expands, do documented AI incident reports show increasing or changing patterns of risk?

The notebook analyzes:

1. **Generative AI Tools & Platforms 2025**  
   A structured open dataset of generative AI tools, including release year, category, API availability, open-source status, and modality information.

2. **AI Incident Database**  
   A public database of real-world AI incidents, harms, failures, and misuse reports. The notebook first attempts to use the public GraphQL API and also supports the official AIID snapshot archives if API access changes.

## Why this is a strong final project

This project demonstrates many course concepts:

| Course concept | Where it appears in the project |
|---|---|
| Data cleaning | Standardizes dates, text fields, boolean values, missing values, and inconsistent column names |
| Data aggregation | Groups tools and incidents by year, category, risk keyword, and modality |
| Visualization | Produces bar charts, line charts, and comparison plots |
| Sequential analysis | Studies incident counts and tool releases over time |
| Text pattern matching | Uses regular expressions to identify risk themes such as bias, privacy, hallucination, fraud, safety, copyright, and misinformation |
| Slicing | Compares categories, years, and risk groups |
| Feature engineering | Creates release-era buckets, risk flags, incident year, text length, and normalized trend indices |
| Sampling | Draws reproducible samples of incident reports for qualitative review |
| Simulation | Models possible future incident-reporting scenarios under different growth assumptions |

## Repository structure

```text
ai_adoption_paradox_project/
├── notebooks/
│   └── ai_adoption_paradox.ipynb
├── data/
│   ├── raw/
│   │   └── .gitkeep
│   └── processed/
│       └── .gitkeep
├── outputs/
│   └── figures/
│       └── .gitkeep
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Data sources

### 1. Generative AI Tools & Platforms 2025

- Repository: `https://github.com/tarekmasryo/genai-tools-platforms-data`
- Dataset file used by the notebook: `data/Generative AI Tools - Platforms 2025.csv`
- License: CC BY 4.0 according to the source repository README.

### 2. AI Incident Database

- Main site: `https://incidentdatabase.ai`
- Public GraphQL endpoint: `https://incidentdatabase.ai/api/graphql`
- Snapshot archive page: `https://incidentdatabase.ai/research/snapshots/`
- The AIID snapshot page states that weekly snapshots are provided in JSON, MongoDB, and CSV formats for stable academic/NLP research use.

## How to run this project

### 1. Clone or download this folder

```bash
git clone <your-repo-url>
cd ai_adoption_paradox_project
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**macOS/Linux**
```bash
source .venv/bin/activate
```

### 3. Install requirements

```bash
pip install -r requirements.txt
```

### 4. Open the notebook

```bash
jupyter notebook notebooks/ai_adoption_paradox.ipynb
```

Then run the cells from top to bottom.

## Notes on reproducibility

The notebook downloads the generative AI tools dataset directly from GitHub.

For the AI Incident Database, the notebook first attempts to use the public GraphQL API. If the API schema changes or network access is unavailable, use the official AIID snapshot page and place the extracted CSV files into:

```text
data/raw/aiid_snapshot/
```

The notebook contains fallback logic that searches local CSV files for incident/report-like tables.



