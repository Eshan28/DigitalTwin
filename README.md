# Digital Twin (Ollama edition)

A chatbot that answers visitors as **your digital twin**. It speaks in the first person, using your LinkedIn profile, a written summary, and optional extra facts you add yourself. It runs entirely on your own machine with a local [Ollama](https://ollama.com) model, so your profile data never leaves your computer for the chat itself.

Built as a step-by-step Jupyter notebook: every step is a small cell you can run and inspect.

## Features

- **Answers as you**, in plain text, using only the facts you provide. It says "I don't know" rather than inventing answers.
- **Remembers the conversation** within a session (configurable history length).
- **Captures leads.** When a visitor gives a real email address and asks to be contacted, the twin sends you a push notification via [Pushover](https://pushover.net).
- **Logs questions it can't answer**, so you can see what visitors actually want to know.
- **Privacy by default.** Phone numbers and email addresses are stripped from your source text before the model sees it.
- **Abuse-resistant notifications.** A built-in hourly cap stops visitors from flooding your phone.
- **Local-only web UI** built with Gradio.

## How it works

```mermaid
flowchart LR
    V[Visitor] -->|question| UI[Gradio chat UI<br/>127.0.0.1 only]
    UI --> C[chat()]
    C --> P[System prompt<br/>summary + LinkedIn + extra facts<br/>contact details redacted]
    P --> M[Local Ollama model]
    M -->|plain answer| C
    M -->|tool call| T{Tools}
    T -->|valid email| N1[Pushover: new lead]
    T -->|unanswered question| N2[Pushover: question log]
    C -->|plain-text reply| UI
```

The model is given two tools, `record_user_details` and `record_unknown_question`. Tool arguments are validated, unexpected fields are dropped, and notifications are rate-limited.

## Project structure

```
DigitalTwin/
├── digital_twin.ipynb     # The whole app, as 23 small steps
├── requirements.txt       # Python dependencies
├── .env.example           # Template for your Pushover keys (copy to .env)
├── .gitignore             # Keeps secrets and personal data out of git
├── SECURITY.md            # How to report issues and handle secrets
└── twin/
    ├── summary.txt        # Your short written bio (committed)
    ├── Linkedin.pdf       # Your LinkedIn export (git-ignored, add it yourself)
    └── extra_about_me.txt # Optional extra facts, e.g. education (git-ignored)
```

## Prerequisites

- Python 3.10 or newer
- [Ollama](https://ollama.com/download) installed and running
- A model pulled with Ollama. The default is `llama3.2:3b`, which runs on most laptops.
- Optional: a Pushover account (free trial available) for phone notifications

## Setup

1. **Install Ollama and pull the model**

   ```bash
   ollama pull llama3.2:3b
   ```

2. **Clone the repository and enter the folder**

   ```bash
   git clone https://github.com/<your-username>/DigitalTwin.git
   cd DigitalTwin
   ```

3. **Add your personal files** (they are not in the repository on purpose)

   - Export your LinkedIn profile as a PDF and save it as `twin/Linkedin.pdf`.
   - Edit `twin/summary.txt` so it describes you in your own words.

4. **Create a virtual environment and install dependencies**

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

5. **Configure notifications (optional)**

   ```bash
   cp .env.example .env             # Windows: copy .env.example .env
   ```

   Then open `.env` and add your `PUSHOVER_USER` and `PUSHOVER_TOKEN`. If you skip this step, the twin still works, but leads and unanswered questions are not forwarded to your phone.

6. **Run the notebook from inside the `DigitalTwin` folder**

   Open `digital_twin.ipynb` in Jupyter, VS Code, or Cursor, and run the cells from top to bottom. The chat UI opens at `http://127.0.0.1:7860`.

## Configuration

All settings live in **Step 4** of the notebook:

| Setting | Default | What it does |
|---|---|---|
| `MODEL` | `llama3.2:3b` | Any Ollama model. Larger models (`llama3.1:8b`, `qwen2.5:7b`) follow tool rules more reliably if your hardware allows. |
| `NUM_CTX` | `8192` | Context window. Must fit the profile and the conversation. |
| `TEMPERATURE` | `0.3` | Lower values give more factual, less creative answers. |
| `MAX_HISTORY_MESSAGES` | `30` | How many past messages are sent back to the model. |
| `MAX_TOOL_ROUNDS` | `3` | Safety limit on tool-call loops. |
| `SEND_TEST_PUSH` | `False` | Set to `True` to send a test notification in Step 7. |
| `MAX_PUSHES_PER_HOUR` | `20` | Hourly cap on notifications, set in Step 6. |
| `OWNER_NAME` | `Eshan Thakur` | The name the twin uses. |

## Adding more about yourself

Add facts to `twin/extra_about_me.txt`, one per line, then re-run from **Step 12** onward:

```text
Education: B.E. Computer Engineering, University of Mumbai (2021-2025).
Post-graduate diploma: PG-DAC, C-DAC (Aug 2025 - Feb 2026).
```

> **Warning:** everything in this file, the summary, and the PDF can be repeated to any visitor who asks. Only add information you would publish on your website.

## Privacy and data handling

- **Chat data stays local.** Visitor messages go to your local Ollama model. Nothing is sent to a cloud LLM.
- **Lead data goes to Pushover.** When a visitor shares an email, that email, their name and a short note are sent to Pushover so you receive them on your phone. Tell visitors this if you publish the twin.
- **Contact details are redacted.** Phone numbers and email addresses are removed from the profile text before it enters the model's prompt, so the twin cannot repeat them.
- **Personal files are excluded from git.** `twin/*.pdf` and `twin/extra_about_me.txt` are in `.gitignore`.

## Security notes

- Secrets are read from `.env` only. Never commit `.env`.
- The web UI is bound to `127.0.0.1`. Do not set `share=True` or bind to `0.0.0.0` without adding authentication.
- Visitor text is capped in length before it becomes a notification. Notifications are capped per hour.
- See [SECURITY.md](SECURITY.md) for how to report a problem.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Could not reach Ollama` | Start the Ollama app, or run `ollama serve` in a terminal. |
| `Model 'llama3.2:3b' is not installed` | Run `ollama pull llama3.2:3b`. |
| `Missing .../twin/Linkedin.pdf` | Run the notebook from the `DigitalTwin` folder, and add your PDF to `twin/`. |
| `Pushover is not configured` | Add your keys to `.env` and re-run Step 3. Notifications are skipped until then. |
| `Notification limit reached` | More than 20 notifications in the last hour. Wait, or raise `MAX_PUSHES_PER_HOUR`. |
| The twin gives vague or wrong answers | Use a larger model, or add the missing facts to `extra_about_me.txt`. |
| The twin calls a tool when it shouldn't | Use a larger model. The tool rules in the system prompt are strict but small models can still slip. |

## Roadmap

- Automated tests for the reply cleaner, the redaction, and the tool handlers
- Pinned dependency versions (`requirements.lock`)
- Optional authentication for public deployment
- Export of visitor questions to a CSV file

## Acknowledgements

Started as the first project of an agentic AI engineering course. The architecture, tool-calling pattern and Pushover integration follow that course's approach, adapted for a fully local Ollama setup.

## License

No license has been chosen yet. Until one is added, all rights are reserved by the author.
