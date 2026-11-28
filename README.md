# NeuralNotes

An exploratory note-taking workspace that combines organized personal notes with a separate AI chat interface.

**Status:** Prototype · **Stack:** React · TypeScript · Vite · FastAPI · SQLAlchemy · PostgreSQL

![NeuralNotes dashboard prototype](https://github.com/user-attachments/assets/eae8c893-72b9-4066-b60d-87308891421c)

## What it does

- Organizes notes with folders, labels, search and grid or list views.
- Provides API routes for notes, folders, labels and authentication, plus a Gemini-backed chat route.

## Getting started

Start the frontend from the repository root:

```sh
cd NeuralNotes/Frontend
npm ci
npm run dev
```

The API requires Python and a local PostgreSQL database. Set the development database connection in [`database.py`](./NeuralNotes/Backend/database.py) locally and configure `VITE_API_URL` for the frontend. The chat route reads `GOOGLE_API_KEY` from the server environment.

From the repository root, in a separate terminal:

```sh
cd NeuralNotes/Backend
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

## Project structure

- [`NeuralNotes/Frontend/`](./NeuralNotes/Frontend/) contains the note-taking interface and frontend tests.
- [`NeuralNotes/Backend/`](./NeuralNotes/Backend/) contains API routes, models and database access.

## Validation

From `NeuralNotes/Frontend`, run `npm test` and `npm run build`.

## Scope and limitations

The requirements analysis includes planned features such as personalized quizzes and knowledge-gap analysis. The current AI route provides a separate chat experience.

## Documentation

- [Requirements analysis PDF](https://github.com/user-attachments/files/20109807/NeuralNotes.Requirements.Analysis.pdf)
