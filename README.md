
## Environment Variables

The application uses environment variables to securely manage database credentials and API configuration.

Create a `.env` file in the project root directory using `.env.example` as a reference.

Configure the following variables:

| Variable | Description |
|---|---|
| DB_HOST | MySQL database host |
| DB_PORT | MySQL database port |
| DB_USER | MySQL username |
| DB_PASSWORD | MySQL password |
| DB_NAME | Database name |
| DB_SSL_CA | SSL certificate path |
| GEMINI_API_KEY | Google Gemini API key |

**Important:** Never upload your actual `.env` file or expose API keys and database passwords on GitHub.

## Project Structure

```text
speech-to-text/
│
├── app.py
├── README.md
├── requirements.txt
├── .env.example
├── templates/
├── static/
├── certs/
└── tests/
```

## Usage

1. Start the Flask application.
2. Open the application in your browser.
3. Allow microphone access when prompted.
4. Select your preferred language.
5. Start speaking and view the generated transcription.
6. Save and manage your transcription history.

## Security

- Store sensitive credentials in environment variables.
- Keep the `.env` file out of version control.
- Never share your Gemini API key publicly.
