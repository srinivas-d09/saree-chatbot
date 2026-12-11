# Saree Shop RAG Chatbot (laptop friendly)

Local: embeddings + Chroma search. Cloud: Gemini (free tier) or Claude writes the answers.

## Setup (Windows)
```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env      (then paste your free Gemini key from aistudio.google.com/apikey into .env)
python ingest.py            (builds the search index; re-run after editing the CSVs)
streamlit run app.py
```

## Make it yours
- `data/sarees.csv`: one row per saree. Price and stock are re-read live on every question.
- `data/faq.csv`: replace every "EDIT ME" answer with your real policies.
- Edit `SYSTEM_PROMPT` in `app.py` for shop name and tone.

## Notes
- First run downloads the embedding model (about 470 MB) once.
- Set a monthly spend limit in the Anthropic console.
- Budget filters ("under 10000") are parsed from the message; other numeric logic is not.
