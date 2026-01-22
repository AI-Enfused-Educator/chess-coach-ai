# Chess Coach AI

An AI-powered chess coach that analyzes your Chess.com games and provides personalized coaching to help you improve.

## Overview

Chess Coach AI is a command-line tool that fetches your games from Chess.com, analyzes them using Stockfish engine, and provides natural language coaching insights powered by Large Language Models. Get detailed explanations of your mistakes, learn strategic concepts, and track your improvement over time.

## Features

- **Game Fetching**: Automatically retrieve your games from Chess.com
- **Deep Analysis**: Powered by Stockfish chess engine for accurate position evaluation
- **AI Coaching**: Natural language explanations and coaching advice using LLMs
- **Pattern Recognition**: Identify recurring mistakes and weaknesses in your play
- **Progress Tracking**: Monitor your improvement over time
- **Interactive CLI**: Easy-to-use command-line interface

## Tech Stack

- **Language**: Python 3.10+
- **Chess Engine**: Stockfish
- **Chess Library**: python-chess
- **API Integration**: Chess.com Public API
- **AI/LLM**: Configurable (OpenAI, Anthropic Claude, or others)
- **CLI Framework**: Click or Typer

## Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/chess-coach-ai.git
cd chess-coach-ai

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Download Stockfish (instructions TBD)
```

## Usage

```bash
# Analyze your recent games
chess-coach analyze --username your_chess_username

# Get coaching insights
chess-coach coach --game-id 12345678

# View your improvement stats
chess-coach stats
```

## Configuration

Create a `.env` file with your configuration:

```env
CHESS_COM_USERNAME=your_username
LLM_API_KEY=your_api_key
LLM_PROVIDER=anthropic  # or openai
STOCKFISH_PATH=/path/to/stockfish
```

## Project Status

This project is currently in initial development.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

MIT License (TBD)

## Roadmap

- [ ] Chess.com API integration
- [ ] Stockfish analysis engine
- [ ] LLM integration for coaching
- [ ] CLI interface
- [ ] Game position visualization
- [ ] Pattern recognition system
- [ ] Progress tracking and statistics
- [ ] Export reports
