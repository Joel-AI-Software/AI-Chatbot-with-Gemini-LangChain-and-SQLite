# 🤖 AI Chatbot with Gemini, LangChain & SQLite

**Build a chatbot that actually remembers you.**

Most AI demos forget everything the moment you close them. This project fixes that. It's a terminal chatbot powered by **Google Gemini** that stores every conversation in a local **SQLite** database, so picking up where you left off is just one command away.

If you've ever wondered how ChatGPT-style apps keep track of context, this repo shows you the core idea in a small, readable Python project.

---

## ✨ What You'll Build

- 💬 A chatbot that answers using Google Gemini
- 🎭 Custom **system prompts** to give your bot a personality and rules
- 🧠 **Conversation history** that is sent with every message, so replies stay in context
- 💾 **Persistent memory** saved locally in SQLite, surviving restarts

```text
You: My name is Joel and I'm learning Python.
Bot: Nice to meet you, Joel! Python is a great choice. What would you like to build?

  ... (close the app, come back tomorrow) ...

You: What's my name?
Bot: Your name is Joel.
```

---

## 🧰 Tech Stack

| Tool | Role |
|---|---|
| 🐍 **Python 3.12+** | Application logic and terminal interface |
| ✨ **Google Gemini** | Generates the AI responses |
| 🔗 **LangChain** | Connects the app to Gemini and manages messages |
| 🗄️ **SQLite** | Stores conversation history locally |

---

## 🔍 How It Works

```text
  You type a message
         │
         ▼
  Load past messages from SQLite
         │
         ▼
  Send system prompt + history to Gemini (via LangChain)
         │
         ▼
  Print the reply in your terminal
         │
         ▼
  Save your message and the reply to SQLite
```

> 💡 **Note:** This is *conversational memory*. The bot replays stored history to stay in context. It doesn't learn facts about you the way a long-term memory system would. Understanding that difference is part of the lesson!

---

## 🗂️ Project Structure

```text
AI-Chatbot-with-Gemini-LangChain-and-SQLite/
├── main.py            # Chat loop and Gemini integration
├── memory.py          # SQLite functions for saving and loading messages
├── requirements.txt   # Python dependencies
├── .env.example       # Template for your environment variables
├── .gitignore         # Files Git should ignore
└── chat_memory.db     # Created automatically on first run (not committed)
```

---

## 🚀 Quick Start

You'll be chatting with your own bot in about five minutes.

### ✅ Step 0: Requirements

- [ ] Python **3.12** or later
- [ ] Git
- [ ] A free Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### 📦 Step 1: Clone the project

```bash
git clone https://github.com/Joel-AI-Software/AI-Chatbot-with-Gemini-LangChain-and-SQLite.git
cd AI-Chatbot-with-Gemini-LangChain-and-SQLite
```

### 🧪 Step 2: Create a virtual environment

A virtual environment keeps this project's packages separate from everything else on your computer.

```bash
python -m venv venv
```

Activate it:

| Platform | Command |
|---|---|
| Windows (PowerShell) | `.\venv\Scripts\Activate.ps1` |
| Linux / macOS | `source venv/bin/activate` |

You'll see `(venv)` at the start of your terminal line when it's active.

### 📥 Step 3: Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 🔑 Step 4: Add your API key

Create a file named `.env` in the project root:

```env
GEMINI_API_KEY=your_api_key_here
```

> ⚠️ **Never share or commit your `.env` file.** It is listed in `.gitignore` to keep your key private.

### ▶️ Step 5: Run the chatbot

```bash
python main.py
```

Type a message and press **Enter**. Then close the app, run it again, and ask it something from before. That's the memory working! 🎉

---

## ⚙️ Configuration

| Setting | Where | What it does |
|---|---|---|
| `GEMINI_API_KEY` | `.env` | Authenticates your requests to Gemini |
| Model name | `main.py` | Chooses which Gemini model replies |
| System prompt | `main.py` | Sets how the bot behaves |

### 🧠 Model

This project uses Google's Gemini model:

```text
gemini-3.8-flash
```

The model name is set when the Gemini client is created in `main.py`. To see the available models and their details, check the [Google AI Studio model docs](https://ai.google.dev/gemini-api/docs/models).

📚 For model details and updates, see the [Gemini API documentation](https://ai.google.dev/gemini-api/docs).

---

## 🛠️ Troubleshooting

<details>
<summary><b>❌ <code>GEMINI_API_KEY</code> not found</b></summary>

- Make sure the `.env` file is in the **project root**, next to `main.py`.
- Check there are no spaces around the `=` sign.
- Restart the terminal after creating the file.

</details>

<details>
<summary><b>❌ <code>python</code> or <code>pip</code> is not recognized</b></summary>

- Install Python 3.12+ from [python.org](https://www.python.org/downloads/).
- On Windows, tick **"Add Python to PATH"** during installation.
- Try `python3` instead of `python` on Linux and macOS.

</details>

<details>
<summary><b>❌ Activation script blocked on Windows</b></summary>

Run this once in PowerShell, then activate the environment again:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

</details>

<details>
<summary><b>🔄 I want to reset the chatbot's memory</b></summary>

Delete `chat_memory.db`. A fresh database is created the next time you run the app.

</details>

---

## 🤝 Contributing

Contributions of all sizes are welcome: bug fixes, clearer docs, new features, or better examples.

1. **Fork** this repository.
2. **Clone your fork** and create a branch:
   ```bash
   git clone https://github.com/YOUR-USERNAME/AI-Chatbot-with-Gemini-LangChain-and-SQLite.git
   cd AI-Chatbot-with-Gemini-LangChain-and-SQLite
   git checkout -b your-feature-name
   ```
3. **Make your changes**, then commit and push:
   ```bash
   git add .
   git commit -m "Describe your change"
   git push -u origin your-feature-name
   ```
4. **Open a Pull Request** on GitHub, targeting the `main` branch.

> 🔒 Before every commit, run `git status` and confirm that `.env`, `venv/`, and `chat_memory.db` are **not** listed.

---

## 🎓 Learning Series

This project is built step by step in a **five-part YouTube series**. Follow along, or jump straight into the code.

| Part | Topic |
|---|---|
| 01 | Project Setup and Environment |
| 02 | Building the Initial AI Chatbot |
| 03 | Introducing System Prompts |
| 04 | Managing Conversation History |
| 05 | Implementing Persistent Memory with SQLite |

---

## 📄 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

<div align="center">

**If this project helped you, give it a ⭐ on GitHub!**

Built with 🐍 Python, ✨ Google Gemini, 🔗 LangChain, and 🗄️ SQLite

*Learn by building. Understand how it works.*

</div>