# SmartQuery AI: Text-to-SQL Generator

![SmartQuery-AI start screen](docs/screenshot.png)

A Streamlit app that turns natural-language questions into SQL queries. Upload an Excel file, and the app reads its column names so the model can write queries that match your table.

## Features

- Choose the model provider: Gemini, Together AI, or an OpenAI-backed LangChain agent
- Upload an `.xlsx` file to extract the table's columns
- Generate SQL from a plain-English question
- Query history, and export of the generated SQL as a `.sql` file

## Run locally

```bash
pip install -r requirements.txt
streamlit run test.py
```

Enter the API key for the provider you choose in the app.

## Deploy to Streamlit Community Cloud

1. Go to [share.streamlit.io](https://share.streamlit.io) and sign in with GitHub.
2. Click **Create app**, pick this repository, branch `main`, and main file `test.py`.
3. Click **Deploy**. API keys are entered in the app itself, so no secrets are needed.

## Tech stack

Python · Streamlit · Google Gemini · Together AI · LangChain · openpyxl

## Status

Prototype. Review generated SQL before running it against real data.

## License

[MIT](LICENSE)
