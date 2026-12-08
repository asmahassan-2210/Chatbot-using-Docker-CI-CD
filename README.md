# Groq AI Assistant (Flask Chatbot)

A lightweight web-based AI chatbot built with **Flask** and the **Groq Python SDK**, featuring a responsive Tailwind CSS chat interface, multi-turn conversation history, and `pytest` support for CI/CD workflows.

## Project Structure

```text
Docker (CI & CD)/
├── templates/
│   └── index.html        # Frontend chat UI
├── pytest_app/           # Automated unit & route tests (pytest)
├── app.py                # Flask backend & /chat API endpoint
├── requirements.txt      # Python dependencies
├── .env.example          # Sample environment variables
├── .gitignore            # Git ignore rules
└── README.md             # Project documentation

Prerequisites
Python 3.10+

A Groq API key from the Groq Console

Local Setup
Clone the repository

Bash
git clone <your-repo-url>
cd "Docker (CI & CD)"
Create and activate a virtual environment

Bash
python -m venv venv
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
# macOS / Linux
source venv/bin/activate
Install dependencies

Bash
pip install -r requirements.txt
Configure environment variables
Copy .env.example to .env and add your credentials:

Code snippet
GROQ_API_KEY=your_groq_api_key_here
GROQ_MODEL=openai/gpt-oss-120b
Run the application

Bash
python app.py
Open http://127.0.0.1:5000 in your browser.

API Endpoint
POST /chat
Accepts a JSON payload containing up to 20 conversation messages:

JSON
{
  "messages": [
    { "role": "user", "content": "Hello!" }
  ]
}
Success Response (200 OK):

JSON
{
  "response": "Hello! How can I help you today?"
}
Running Tests
Run the test suite with pytest:

Bash
pytest

## Screenshot

![Groq AI Assistant Chat UI](screenshot/Docker%20CICD.png)

## Author
ASMA HASSAN
