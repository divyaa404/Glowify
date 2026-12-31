<<<<<<< Updated upstream

=======
# Glowify

### A more thoughtful way to care for your skin

Glowify is a skincare and wellness companion that brings skin-care learning, personal tracking, and tailored guidance together in one place. Explore your routine, learn about ingredients, and keep useful skin and wellness information close at hand.

> **A note on health:** Glowify is for educational and general wellness purposes only. Its suggestions and AI-generated content are not medical advice, diagnosis, or treatment. For medical concerns, consult a qualified healthcare professional.

---

## What you can do

- **Explore your dashboard** for skincare and wellness information.
- **Use the face scanner** to capture an image or upload one and view the app's skin-analysis experience.
- **Take a skin-health quiz** with questions tailored to a selected focus area and profile.
- **Learn about chemicals and vitamins** relevant to skincare.
- **Track health details**, including period-start dates and estimated cycle dates.
- **Manage your profile** and sign in with Supabase authentication.
- **Try GlowPlay** and the in-app skincare chatbot.

Some experiences depend on your Supabase project or AI configuration. Face scanning should not be treated as a clinically validated diagnostic tool.

## A look inside

```mermaid
flowchart LR
    U[You] --> W[Glowify web app]
    W --> D[Dashboard and skincare tools]
    W --> S[Supabase authentication and data]
    W --> B[Flask API]
    B --> G[Groq-powered quiz generation]
```

The web app is built with React, TypeScript, and Vite. Supabase provides authentication and data access; the optional Flask service powers the skin quiz API using Groq.

## Tech stack

| Area | Technologies |
| --- | --- |
| Web app | React 18, TypeScript, Vite |
| UI | Tailwind CSS, custom CSS, Lucide icons, Framer Motion |
| Charts and routing | Recharts, React Router |
| Authentication and data | Supabase |
| Quiz API | Python, Flask, Flask-CORS, Groq |

## Get started

### Prerequisites

- Node.js and npm
- Python 3 for the optional Flask API
- A Supabase project for sign-in and Supabase-backed features
- A Groq API key if you want to run AI quiz generation

### 1. Install web-app dependencies

From the project root:

```bash
npm install
```

### 2. Configure Supabase

Create a `.env.local` file in the project root:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Use the URL and **anon/public** key from your Supabase project settings. Configure the database tables and access policies expected by the app before using Supabase-backed profile and tracking features.

> Variables prefixed with `VITE_` are included in browser-facing app code. Never put a Supabase `service_role` key, Groq secret, or other private credential in a `VITE_` variable.

### 3. Start the web app

```bash
npm run dev
```

Open the local URL printed by Vite (usually `http://localhost:5173`).

### 4. Set up the optional quiz API

In a second terminal, move into `backend` and create a virtual environment:

```bash
cd backend
python -m venv .venv
```

Activate it, then install the Python dependencies:

**Windows PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

**macOS / Linux**

```bash
source .venv/bin/activate
pip install -r requirements.txt
```

Create `backend/.env` and add your server-side Groq key:

```env
GROQ_API_KEY=your-groq-api-key
```

Run the API from the `backend` directory:

```bash
python server.py
```

The API listens on `http://localhost:5000`. The quiz UI uses these endpoints:

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/quiz-focus-areas` | List quiz focus areas |
| `POST` | `/api/generate-skin-quiz` | Generate a quiz for the selected profile |
| `POST` | `/api/evaluate-skin-quiz` | Evaluate quiz answers |

The backend includes fallback quiz behavior if AI generation fails. Keep the Groq key in `backend/.env`; do not commit it.

## Available scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type-check and create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Project structure

```text
Glowify/
├── backend/
│   ├── requirements.txt
│   └── server.py
├── public/
├── src/
│   ├── components/
│   │   ├── Chatbot.tsx
│   │   ├── ChemicalDetails.tsx
│   │   ├── Dashboard.tsx
│   │   ├── FaceScanner.tsx
│   │   ├── GlowPlay.tsx
│   │   ├── HealthDetails.tsx
│   │   ├── Login.tsx
│   │   ├── Profile.tsx
│   │   └── Quiz.tsx
│   ├── lib/
│   │   └── supabaseClient.ts
│   ├── styles/
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── README.md
```

## Troubleshooting

- **Supabase sign-in or data isn't working:** Check the values in `.env.local`, restart Vite after changing environment variables, and verify your Supabase schema and access policies.
- **Quiz focus areas don't load:** Start the Flask API in a second terminal and confirm it is available at `http://localhost:5000`.
- **AI quiz generation isn't available:** Check that `GROQ_API_KEY` is set in `backend/.env`, then restart the Flask API. The quiz API can fall back to locally generated questions.
- **Camera access is blocked:** Allow camera access in your browser. Camera APIs generally require `localhost` or a secure HTTPS origin.

## Contributing

Contributions and suggestions are welcome. For a change:

1. Fork the repository and create a branch for your work.
2. Install dependencies and configure the services needed for the area you are changing.
3. Run `npm run lint` and `npm run build`.
4. Open a pull request with a concise description of the change and how you verified it.

## License

No license has been specified in this repository yet.
>>>>>>> Stashed changes
