# Calendar Event Extractor

> Two AI agents that turn a plain message into a structured calendar event. One is basic, the other can call a tool to check dates.

![Python](https://img.shields.io/badge/python-3.13+-3776AB?logo=python&logoColor=white) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## How it works

```mermaid
flowchart LR
    T1[Simple message] --> B[Basic agent]
    T2[Longer email] --> A[Advanced agent]
    A <-->|validate_date| V[Date tool]
    B --> M[LLM on Groq]
    A --> M
    M --> E[Event name, date, people, place, description]
```

- **Basic agent:** reads the text and describes the event.
- **Advanced agent:** does the same, but passes dates through a `validate_date` tool that converts common formats to `YYYY-MM-DD`.
- If a message mentions several events, the agents focus on the main one. Missing details are left out rather than guessed.

## Tech stack

Python, OpenAI Agents SDK, Groq (OpenAI-compatible API)

## Getting started

```bash
git clone https://github.com/Mad-iii/Agentic-ai-basicoutput-Calender-Extractor.git
cd Agentic-ai-basicoutput-Calender-Extractor
pip install openai-agents python-dotenv
export GROQ_API_KEY=your_key        # PowerShell: $env:GROQ_API_KEY="your_key"
python basicoutput.py
```

The script runs both agents on two sample messages and prints the results. To try your own text, edit `simple_text` or `complex_text` in `main()`.

## Notes

- The model is set to `llama-3.3-70b-versatile` near the top of `basicoutput.py`. If Groq no longer serves it, change that line to a current model ID.
- `09/08/2025` style dates are read as month first.

## License

MIT. See [LICENSE](LICENSE).
