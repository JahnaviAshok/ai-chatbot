# 💬 AI Chatbot

A simple AI chatbot built with **Python**, **Streamlit** and the **OpenAI API**.

This is **Project 1 of 7** in my AI engineering learning path, where I build up from a basic chatbot to a multi-agent research system.

## What it does

- Chat with an AI model in a web browser
- Remembers the conversation while the page is open (multi-turn chat)
- Uses a **system prompt** to give the assistant a personality: a friendly tutor who explains AI concepts simply
- Takes your OpenAI API key from the sidebar, so no key is stored in the code

## How it works

```
You type a message
      ↓
Message is added to the chat history (st.session_state)
      ↓
System prompt + FULL chat history is sent to the OpenAI API
      ↓
Model returns a reply
      ↓
Reply is added to the history and shown on screen
```

**Key idea:** the LLM is *stateless*, so it remembers nothing between calls. The chatbot only "remembers" because the app resends the whole conversation on every request. That's also why refreshing the page clears the chat, and why long chats use more tokens and cost more.

## Tech stack

| Tool | Purpose |
|---|---|
| Python | Programming language |
| Streamlit | Web UI (`st.chat_input`, `st.chat_message`, `st.session_state`) |
| OpenAI API | Language model (`gpt-6-luna`) via Chat Completions |

## Run it locally (Windows)

```cmd
git clone https://github.com/JahnaviAshok/ai-chatbot.git
cd ai-chatbot
python -m venv .venv
.venv\Scripts\activate
pip install streamlit openai
streamlit run Chatbot.py
```

On Mac/Linux, activate with `source .venv/bin/activate` instead.

Then paste your OpenAI API key into the sidebar. You can get one at https://platform.openai.com/account/api-keys

## What I changed from the original

- Replaced the shut-down `gpt-3.5-turbo` model with `gpt-6-luna`
- Added a system prompt that controls the assistant's behavior, sent only to the model and never shown in the chat

## What I learned

- **Messages and roles:** `system` (instructions), `user` (input), `assistant` (replies)
- **LLMs are stateless:** memory comes from resending the conversation history
- **Tokens:** every call is billed on input (the whole history) + output tokens
- **Parameters:** `model`, `temperature`, `max_tokens`
- **Streamlit reruns the whole script** on every interaction, so state must live in `st.session_state`
- **Reading API errors:**
  - `APIConnectionError`: the request never reached the server (network/firewall)
  - `404 NotFoundError`: the model doesn't exist (`gpt-3.5-turbo` was shut down)
  - `401 AuthenticationError`: invalid API key
- **Setup on Windows:** virtual environments, activating with `.venv\Scripts\activate`, and avoiding OneDrive folders for Git projects

## Next improvements

- [ ] Stream responses word by word
- [ ] Show token usage and cost per message
- [ ] Model selector dropdown
- [ ] Clear-chat button
- [ ] Version using the Anthropic (Claude) API

## Learning roadmap

1. **LLM APIs: basic chatbot** ← *this project*
2. Tool calling: assistant that searches the web
3. RAG: answer questions from PDFs
4. Memory: assistant that remembers across sessions
5. Agentic workflows: automated research assistant
6. Evaluations: measure agent reliability
7. Multi-agent systems: a team of research agents

## Credits

Based on [streamlit/llm-examples](https://github.com/streamlit/llm-examples) (Apache 2.0 license).
