# Lexa — Indian language learning, the way people actually talk

Adaptive, AI-powered learning for Telugu & Kannada (and more): colloquial
speech, slang, code-mixing, honorifics, and role-play conversation — not just
textbook phrases.
Live Demo: https://lexa-the-indian-languages-learning.vercel.app/

### Screenshot:
<img width="1872" height="1044" alt="image" src="https://github.com/user-attachments/assets/4daeb70a-37e4-4475-9fc1-49bdfd46e5a1" />

<img width="1872" height="1044" alt="image" src="https://github.com/user-attachments/assets/39915765-f6fa-4eb5-9a09-746c060d1abb" />

<img width="1871" height="904" alt="image" src="https://github.com/user-attachments/assets/f436b280-1926-42a2-8aa0-8d3ad254d133" />

<img width="1871" height="904" alt="image" src="https://github.com/user-attachments/assets/48242d58-3e9d-42c5-84c3-c96857012487" />

## Quick start

```bash
npm install
cp .env.example .env.local        # then edit — see keys below
npm run dev                       # http://localhost:3000
```

Zero-config local dev uses an embedded Postgres (`DATABASE_URL="pglite://.local/lexa.db"`)
plus `npm run db:seed` for a demo learner profile.

## Keys

- **AI chat/challenges** — the fastest free fix is Groq (console.groq.com, no
  card): set `LLM_PROVIDER="groq"` and `GROQ_API_KEY` in `.env.local`.
  Gemini (`GEMINI_API_KEY`) is the default provider; OpenAI-compatible
  endpoints also work. **Without a working key the app still runs** — lessons
  and chat fall back to curated offline content (marked "Scripted mode" in
  the chat UI).
- **Speech** — Gnani/Vachana Indic STT+TTS via `GNANI_API_KEY` +
  `SPEECH_STT_PROVIDER=gnani` / `SPEECH_TTS_PROVIDER=gnani` (server-side
  only). Falls back to the browser's Web Speech API when unset.
- **Auth** — Clerk keys; the app runs as `guest_demo_user` without them.

## Learn more

- `docs/AUDIT.md` — codebase audit · `docs/ROADMAP.md` — adaptive roadmap
- `docs/adr/` — architecture decisions · `docs/evals/` — simulator reports
