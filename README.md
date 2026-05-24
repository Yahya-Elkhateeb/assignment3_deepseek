# 🇵🇸 Palestine Multi‑Agent AI System

A multi‑agent AI system that writes an informative essay about Palestine, suggests relevant images using the Unsplash API, and presents everything in a clean, structured format.  
Built with **Ollama** (Llama 3) and **Jupyter Notebook** – all running locally.

## 🧠 Agents

1. **Essay Agent** – Uses Llama 3 to generate a balanced, fact‑based essay (history, culture, current situation).
2. **Image Agent** – Extracts keywords from the essay and fetches real images from the Unsplash API.
3. **Organizer Agent** – Displays the essay and image URLs in a well‑formatted output.

## 🛠️ Tech Stack

- [Ollama](https://ollama.com/) with `llama3` model
- [Unsplash API](https://unsplash.com/developers) (free tier)
- Python (requests, json)
- Jupyter Notebook
- Environment management with `uv`

## 📦 Setup

### 1. Clone the repository
```bash
git clone https://github.com/yourusername/palestine-ai-agent.git
cd palestine-ai-agent