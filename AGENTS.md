# La Musica

Local music generation. ACE-Step, FastAPI, React, Docker.

- Run: copy `.env.example` to `.env`, then `docker compose up --build`
- UI: http://localhost:3000
- API docs: http://localhost:8000/docs
- Check: frontend `npm run build` in `frontend/` when UI changed; do not start a full GPU generate unless the task needs it
- Do not commit `.env` or downloaded models
