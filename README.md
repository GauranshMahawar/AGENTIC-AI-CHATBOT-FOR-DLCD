# ElectroMentor

ElectroMentor is a study assistant for digital logic and electronics. Ask a question across course PDFs, focus on one document, or generate a practice quiz. For a first question, try “How does a flip-flop differ from a logic gate?” [Open ElectroMentor](https://agentic-ai-chatbot-for-dlcd.vercel.app)

## How it works

The backend splits course PDFs into chunks and stores their document titles, categories, and page numbers. FastEmbed produces local embeddings and Chroma indexes them for similarity search. The FastAPI service uses Groq for text generation. A Next.js interface provides chat, document study, and quizzes.

[Course materials](apps/backend/kb/) · [Retrieval and generation code](apps/backend/src/ai/) · [Frontend](apps/frontend/)

## Run locally

You need Python with a virtual environment, Node.js with npm, and a Groq API key with access to a chat model. The embedding model may be downloaded on the first run.

1. Create `apps/backend/.env` with the two names below. Replace both example values with your own settings. The current backend reads the Groq settings even though the example file in the repository lists Gemini settings.

   ```dotenv
   GROQ_API_KEY=your_groq_api_key
   GROQ_MODEL_NAME=your_enabled_groq_chat_model_id
   ```

2. With your Python virtual environment active, start the API from the repository root.

   ```sh
   cd apps/backend
   python -m pip install -r requirements.txt
   python -m uvicorn src.main:app --port 8000
   ```

3. Create `apps/frontend/.env.local` with the API origin.

   ```dotenv
   NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
   ```

4. In a second terminal, starting from the repository root, start the web app.

   ```sh
   cd apps/frontend
   npm ci
   npm run dev
   ```

Open http://localhost:3000/ for the app or http://localhost:8000/docs for the interactive API. `GET /health` checks the service, and `GET /pdfs` lists course documents.
