# Highlevels App – Next.js

Team-Performance-App für TauRes / Team Highlevel.

## Projekt-Struktur

```
highlevels-app/
├── public/
│   └── app.html          # Die komplette Frontend-App (Vanilla JS)
├── src/app/
│   ├── layout.tsx         # Minimal Next.js Layout
│   ├── page.tsx           # Redirect → /app.html
│   └── api/data/
│       └── route.ts       # Vercel KV Cloud Sync API
├── next.config.js         # Rewrite / → /app.html
├── package.json
├── tsconfig.json
└── vercel.json
```

## Deploy auf Vercel

### Option 1: Vercel CLI
```bash
npm install
npx vercel
```

### Option 2: Git Push
1. Repository auf GitHub erstellen
2. `git init && git add . && git commit -m "init"`
3. `git remote add origin <repo-url> && git push -u origin main`
4. In Vercel Dashboard: "Import Project" → GitHub Repo wählen
5. Deploy klicken

### Vercel KV einrichten (optional – für Cloud Sync)
1. Im Vercel Dashboard → Storage → KV → Create
2. KV Store mit dem Projekt verbinden
3. Environment Variables werden automatisch gesetzt (`KV_REST_API_URL`, `KV_REST_API_TOKEN`)
4. Redeploy

**Ohne KV** funktioniert die App trotzdem komplett — alle Daten werden lokal im Browser (localStorage) gespeichert. KV aktiviert zusätzlich den Cloud Sync.

## Lokal starten
```bash
npm install
npm run dev
```

Dann: http://localhost:3000
