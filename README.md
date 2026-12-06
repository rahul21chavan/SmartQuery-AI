# SmartQuery AI: Text-to-SQL Generator

A Streamlit app that turns natural-language questions into SQL queries. Upload an Excel file, and the app reads its column names so the model can write queries that match your table.

## Features

- Choose the model provider: Gemini, Together AI, or an OpenAI-backed LangChain agent
- Upload an `.xlsx` file to extract the table's columns
- Generate SQL from a plain-English question
- Query history, and export of the generated SQL as a `.sql` file

## Run locally

```bash
pip install -r re.txt
streamlit run test.py
```

Enter the API key for the provider you choose in the app.

## Tech stack

Python · Streamlit · Google Gemini · Together AI · LangChain · openpyxl

## Status

Prototype. Review generated SQL before running it against real data.

## License

[MIT](LICENSE)
