# Campus Flow Ticket

A lightweight, command-line campus technical support ticket manager built with Python. It stores tickets in JSON and can send a new ticket description to an AI provider for possible causes, troubleshooting steps, and recommended investigation.

## Features

- Create support tickets from the terminal
- Validate that ticket title and description are not empty
- Store tickets locally in `tickets.json`
- Generate sequential ticket IDs
- Analyze ticket descriptions with Gemini, OpenAI, OpenRouter, or Hugging Face
- Display clear provider, key, save, and API error messages

## Requirements

- Python 3.12 or newer
- An API key for at least one supported AI provider

Python packages:

- `google-genai`
- `openai`
- `huggingface_hub`

## Installation

```bash
git clone https://github.com/Elnas56/Campus-Flow-Ticket.git
cd Campus-Flow-Ticket
python -m venv .venv
```

Activate the virtual environment:

**Windows (PowerShell)**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS/Linux**

```bash
source .venv/bin/activate
```

Install the dependencies:

```bash
python -m pip install google-genai openai huggingface_hub
```

## Configuration

Set the environment variable for your chosen provider:

| Provider | Environment variable |
|---|---|
| Gemini | `GEMINI_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` |
| Hugging Face | `HF_TOKEN` |

**Windows (PowerShell)**

```powershell
$env:GEMINI_API_KEY="your-api-key"
```

**macOS/Linux**

```bash
export GEMINI_API_KEY="your-api-key"
```

Replace `GEMINI_API_KEY` with the appropriate variable for the provider you plan to use.

## Usage

Run the application:

```bash
python main.py
```

Enter a ticket title and description when prompted. After saving the ticket, choose one of the four AI providers:

```text
Choose an AI provider:
1. Gemini
2. OpenAI
3. OpenRouter
4. Hugging Face
```

## Ticket Storage

Tickets are stored in `tickets.json` as a JSON array. Each ticket contains:

```json
{
  "id": "T023",
  "title": "Printer issue",
  "description": "The library printer is not responding"
}
```

## Project Structure

```text
Campus-Flow-Ticket/
├── main.py            # Ticket creation and AI analysis application
├── test_provider.py   # API-key configuration check for providers
├── tickets.json       # Existing ticket records
└── README.md
```

## Provider Configuration Test

To verify that a Gemini API key is available to the current environment:

```bash
python test_provider.py
```

The script prints `Key detected` or `Key unavailable`. To test another provider, change the `provider` value in `test_provider.py`.

## Security

- Never commit API keys or expose them in source code.
- Store keys in environment variables or a local secrets manager.
- AI-generated troubleshooting suggestions should be reviewed before use.

## License

No license has been specified for this project. All rights are reserved unless a license is added by the repository owner.
