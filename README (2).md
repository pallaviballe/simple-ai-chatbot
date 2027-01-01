# Simple AI Chatbot

A beginner-friendly chatbot that runs in the terminal. You type a message, it sends it to an AI model through an API and prints the reply.

## Features

- Chat in natural language
- Remembers the conversation until you close it
- Type `exit` to quit

## Tech Stack

- Python 3.9+
- Anthropic API (you can swap in another AI provider)
- `python-dotenv` for keeping the API key out of the code

## Project Structure

```
simple-ai-chatbot/
├── chatbot.py         # Main program
├── requirements.txt   # Dependencies
├── .env               # Your API key (do not upload)
├── .gitignore         # Should include .env
└── README.md
```

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/simple-ai-chatbot.git
   cd simple-ai-chatbot
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate      # Windows: venv\Scripts\activate
   ```

3. Install dependencies (`requirements.txt` lists `anthropic` and `python-dotenv`):
   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file with your API key:
   ```
   ANTHROPIC_API_KEY=your_api_key_here
   ```

## Usage

```bash
python chatbot.py
```

Example:

```
You: Hi!
Bot: Hello! How can I help you today?
You: exit
Bot: Goodbye!
```

## How It Works

1. The program reads your message.
2. It adds the message to the conversation history.
3. It sends the history to the AI model.
4. It prints the reply and saves it to the history.

## Future Improvements

- Web interface using Flask or Streamlit
- Save chat history to a file
- Voice input and output

## License

MIT License
