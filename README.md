# 🤖 Gemini Chatbot

A simple command-line chatbot built with **Python** and **Google Gemini API**. The chatbot allows users to have a continuous conversation with Gemini directly from the terminal.

## 🚀 Features

* Interactive command-line chatbot
* Powered by Gemini 2.5 Flash
* Maintains conversation history during the session
* Simple `exit` command to end the chatbot
* Error handling for API or runtime errors

## 🛠️ Technologies Used

* Python
* Google Gemini API
* `google-generativeai` library

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/gemini-chatbot.git
cd gemini-chatbot
```

Install the required library:

```bash
pip install google-generativeai
```

## 🔑 API Key Setup

For security, **do not put your Gemini API key directly in the Python code**.

Create a `.env` file:

```text
GEMINI_API_KEY=your_api_key_here
```

Also add `.env` to `.gitignore` so your API key is not uploaded to GitHub.

## ▶️ Run the Chatbot

Run:

```bash
python chatbot.py
```

Example:

```text
Welcome to the Gemini chatbot! Type 'exit' to end the conversation.

You: What is Python?
Gemini: Python is a high-level programming language...

You: exit

Chatbot session ended.
```

## 📁 Project Structure

```text
gemini-chatbot/
│
├── chatbot.py
├── .env
├── .gitignore
└── README.md
```

## 🔒 Security Note

Never upload your API key to GitHub. Keep API keys in environment variables or other secure secret-management systems.

## 👩‍💻 Author

**Mehakpreet Kaur Sidhu**

B.Tech CSE (AI & Data Science)
