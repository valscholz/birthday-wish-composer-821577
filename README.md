# Birthday Vibe Messenger (Joe-Inspired, Policy-Safe)

People want a personalized, fun birthday message evoking Joe Rogan’s high-level vibe (conversational, curious, fitness/curiosity/comedy-forward) about a user-provided topic, without impersonating or directly imitating a living public figure. The agent must generate a copy-ready greeting that clearly disclaims it is not written by Joe Rogan and complies with public-figure imitation policies.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

## Usage

```bash
python run.py "Your input message here"
```

## Development

This agent is built using the OpenAI Agents SDK and follows canonical patterns from the official documentation.

### Files
- `agent.py` - Main agent implementation
- `run.py` - Command-line interface
- `requirements.txt` - Dependencies
- `.env.example` - Environment configuration template
