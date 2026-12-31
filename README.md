<p align="center">
  <img src="public/favicon.svg" alt="Glowify logo" width="72" height="72">
</p>

<h1 align="center">Glowify</h1>

<p align="center">
  <strong>Your skin. Your rhythm. A little more glow.</strong><br>
  A skincare and wellness companion for learning about your skin and building thoughtful routines.
</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-auth%20%26%20data-3FCF8E?style=flat-square&logo=supabase&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-API-3776AB?style=flat-square&logo=python&logoColor=white">
</p>

<p align="center">
  <a href="#-what-you-can-do">Explore features</a> ·
  <a href="#-get-started">Get started</a> ·
  <a href="#-project-layout">Project layout</a>
</p>

---

> **A note on health**  
> Glowify is for educational and general wellness purposes. Its content is not medical advice and does not diagnose, treat, or prevent any condition. Please consult a qualified healthcare professional about health concerns.

## ✨ What you can do

|  |  |
|:---|:---|
| 📸 **Face scanner** | Capture or upload an image and explore the app's skin-analysis experience. |
| 🧠 **Skin-health quiz** | Explore questions tailored to a selected focus area and profile. |
| 🧴 **Ingredient guide** | Learn about skincare chemicals and vitamins. |
| 💚 **Wellness tracking** | Keep health details and period-start dates together. |
| 📊 **Personal dashboard** | Find your skincare tools and information in one place. |
| 🎮 **GlowPlay & chatbot** | Discover the app's playful and conversational experiences. |

*Some features rely on your Supabase project or optional AI configuration. Face-scanner results are for exploration only, not a clinically validated assessment.*

## 🌿 The experience

```mermaid
flowchart LR
    You --> Glowify[Glowify web app]
    Glowify --> Tools[Dashboard · quiz · scanner · wellness]
    Glowify --> Supabase[Supabase authentication and data]
    Glowify -. optional .-> API[Flask quiz API]
    API -. AI quiz generation .-> Groq[Groq]
```

### Built with

**React · TypeScript · Vite** for the web app, with **Tailwind CSS**, **Framer Motion**, **Lucide**, **React Router**, and **Recharts**. **Supabase** provides authentication and data access. An optional **Python / Flask** service provides quiz endpoints and can use **Groq** for AI-generated questions.

## 🚀 Get started

### Before you begin

- [Node.js](https://nodejs.org/) and npm
- A [Supabase](https://supabase.com/) project for authentication and data-backed features
- Python 3 and a [Groq API key](https://console.groq.com/keys) only if you want the optional AI quiz API

### 1. Install and configure the web app

From the project root:

```bash
npm install
```

Create `.env.local` in the project root and add your Supabase project details:

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-supabase-anon-key
```

Use the Supabase **anon/public** key, and configure the database tables and access policies the app expects.

> Anything prefixed with `VITE_` is exposed to the browser. Never put a Supabase `service_role` key, Groq secret, or other private credential in a `VITE_` variable.

Start the web app:

```bash
npm run dev
```

Open the local address printed by Vite (typically `http://localhost:5173`).

### 2. (Optional) Start the quiz API

In another terminal:

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment and install dependencies:

| Windows PowerShell | macOS / Linux |
|:---|:---|
| `.\.venv\Scripts\Activate.ps1` | `source .venv/bin/activate` |

```bash
pip install -r requirements.txt
```

Create `backend/.env` for the server-side Groq key:

```env
GROQ_API_KEY=your-groq-api-key
```

Run the API from the `backend` directory:

```bash
python server.py
```

It listens on `http://localhost:5000`. The quiz interface uses:

| Method | Route | What it does |
|:---:|:---|:---|
| `GET` | `/api/quiz-focus-areas` | Returns available quiz topics |
| `POST` | `/api/generate-skin-quiz` | Generates questions for a profile |
| `POST` | `/api/evaluate-skin-quiz` | Evaluates submitted answers |

The API has fallback quiz behavior if AI generation is unavailable. Keep `backend/.env` private and out of version control.

## 🧰 Handy commands

| Command | Result |
|:---|:---|
| `npm run dev` | Start the local development server |
| `npm run build` | Type-check and create a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## 🗂️ Project layout

```text
Glowify/
├── backend/
│   ├── requirements.txt
│   └── server.py
├── public/                 # Static assets and app icons
└── src/
    ├── components/         # Dashboard, scanner, quiz, profile, and more
    ├── lib/                 # Supabase client
    ├── styles/
    ├── App.tsx
    └── main.tsx
```

## 🪄 A few helpful notes

- **Supabase won't connect?** Check `.env.local`, restart Vite after editing it, and verify your Supabase tables and access policies.
- **Quiz topics won't load?** Start the optional Flask API in a second terminal and check `http://localhost:5000`.
- **Camera access is blocked?** Allow camera access in your browser. Camera APIs generally need `localhost` or a secure HTTPS origin.
- **AI questions aren't generating?** Confirm `GROQ_API_KEY` is in `backend/.env`, then restart the API. Fallback questions are available when AI generation fails.

## 🤝 Contributing

Ideas and improvements are welcome. For a change, create a branch, make your update, and run:

```bash
npm run lint
npm run build
```

Then open a pull request with a short summary and how you tested it.

## 📄 License

No license has been specified for this repository yet.

<p align="center">
  <sub>Made with care for more thoughtful skincare routines ✨</sub>
</p>
