# POPROX News Article Annotation Tool

A web-based annotation tool developed as part of the POPROX research project to understand relationships between news articles.

The tool allows multiple participants to independently annotate 100 pairs of news articles using three categories:

- **Same Story** – Both articles cover the same news story or event.
- **Related** – Articles are connected but cover different stories or events.
- **Unrelated** – Articles have no meaningful relationship.

## Live Application

[Access the Annotation Tool](https://story-aware-recommendation-nzeyeqskjwq5dmevp6fof8.streamlit.app/)

## Features

- Independent annotation for multiple participants.
- Automatic saving of responses.
- Unique resume codes to continue annotation later.
- Progress tracking and optional comments.
- Individual and combined Excel exports.
- Admin dashboard to monitor annotation progress.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend development |
| Flask | Application logic |
| HTML, CSS, JavaScript | User interface |
| Streamlit Community Cloud | Deployment and hosting |
| Supabase Storage | Persistent data storage |
| OpenPyXL | Excel file management |

## How to Use

1. Open the deployed application.
2. Enter your name and click **Start Annotating**.
3. Save your unique resume code.
4. Read both articles and select the appropriate label.
5. Continue until all 100 article pairs are annotated.

Responses are automatically saved, allowing participants to resume their work at any time.

## Keyboard Shortcuts

| Key | Action |
|---|---|
| `1` | Same Story |
| `2` | Related |
| `3` | Unrelated |
| `←` | Previous pair |
| `→` | Next pair |

## Run Locally

```bash
pip install -r requirements.txt
streamlit run streamlit_app.py
```

## Deployment

The application is deployed using **Streamlit Community Cloud**, with Supabase Storage for persistent storage of annotation results.

## Research Purpose

The collected annotations are used to evaluate human agreement in identifying relationships between news articles and explore their potential application in personalized news recommendation systems.

## Author

**Vedangi Deepak Deshpande**  
University of Minnesota Twin Cities  
POPROX Research Project | GroupLens Research
