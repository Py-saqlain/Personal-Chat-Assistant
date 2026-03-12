# Personal Chat Assistant (Llama 3.3 + LangGraph)

A lightweight, high-speed chatbot built using the **Groq API**, **LangGraph** for state management, and **Gradio** for the web interface.

## Features
* **Model:** Llama-3.3-70b-versatile via Groq.
* **State Management:** Uses LangGraph to track conversation history.
* **UI:** Simple, interactive web interface using Gradio.

## Setup Instructions
1. Clone this repository.
2. Create a virtual environment: `python -m venv venv`.
3. Activate it: `.\venv\Scripts\activate` (Windows).
4. Install dependencies: `pip install -r requirements.txt`.
5. Create a `.env` file and add your key: `GROQ_API_KEY=your_key_here`.
6. Run the app: `python app.py`.