# MAVILO

MAVILO ist eine browserbasierte Online-Spieleplattform für Erwachsene.

Das Projekt verwendet Next.js mit App Router, React, TypeScript im Strict Mode,
Tailwind CSS, Supabase und pnpm.

## Lokale Entwicklung

```bash
cp .env.example .env.local
pnpm install
pnpm dev
```

Die Anwendung ist standardmäßig unter `http://localhost:3000` erreichbar.

## Prüfungen

```bash
pnpm typecheck
pnpm lint
pnpm build
```

## Architektur

Die Anwendungsstruktur trennt Plattform-, Authentifizierungs-, Profil-, Subskriptions-
, Freundschafts-, Einladung-, Matchmaking- und Spielmodule. Spiele werden als
eigenständige Module mit einer gemeinsamen Schnittstelle ergänzt.

Git-Pushes und Vercel-Deployments werden nicht automatisch ausgeführt.
