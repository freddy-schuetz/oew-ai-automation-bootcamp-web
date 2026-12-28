---
name: frontend-build
description: Standard-Stack, Backend-Anbindung (n8n-Webhook / FastAPI / AI-Streaming) und Veröffentlichen über buildbar für Next.js/React-Frontends. Verwenden beim Bauen oder Debuggen von UI, bei Tailwind, bei n8n-Webhook- oder FastAPI-Anbindung, beim KI-Chat-Streaming und beim Veröffentlichen einer App. Lauffähiges Beispiel: frontend-starter/.
---

# Frontend bauen und veröffentlichen

Verbindliche Konventionen für Web-Frontends. Ziel: keine Stack-Drift, keine bekannten Fehler wiederholen. Für **neue** Projekte siehe Skill `frontend-scaffold`. Lauffähiges Beispiel in diesem Repo: **`frontend-starter/`**.

## Standard-Stack (nicht abweichen ohne Grund)

| Bereich | Festlegung |
|---------|-----------|
| Framework | **Next.js 16** (App Router), `next@16.x` |
| UI | **React 19**, `react`/`react-dom@^19` |
| Sprache | **TypeScript 5.9** (neuestes 5.x, **kein** TS 6), `strict: true` |
| Styling | **Tailwind CSS 4** (CSS-first: `@import "tailwindcss"` in der globalen CSS, **kein** `tailwind.config.ts`; PostCSS-Plugin `@tailwindcss/postcss`) |
| Paketmanager | **npm** (kein pnpm/yarn/bun) |
| Pfad-Alias | `@/*` → `./*` |
| Karten-Apps | `maplibre-gl` 6, mindestens 6.4.1 (für 4.x gibt es keinen Fix der kritischen Lücke GHSA-jrc7-96c5-q579), **dynamisch** importiert (SSR-sicher), dazu der Worker-Schritt aus dem Skill `frontend-scaffold`, OSM-Raster ohne API-Key |

`tsconfig` Eckwerte: `noEmit`, `jsx: react-jsx` (setzt Next.js 16 selbst), `moduleResolution: bundler`, `module: esnext`, `skipLibCheck`, `paths: {"@/*": ["./*"]}`.

### Versions-Policy
Auf **current-stable** pinnen und bewusst nachziehen: nicht Bleeding-Edge jagen, aber auch nicht Majors zurückfallen lassen. Konkret: Framework, React und Tailwind auf dem aktuellen stabilen Major (Stand 2026-06: Next 16, React 19, Tailwind 4), **TypeScript** bewusst auf dem neuesten **5.x** halten, bis sich der jüngste TS-Major (6.x) gesetzt hat. Tailwind 3→4 ist Breaking (CSS-first, kein JS-Config).

Ordnerkonvention: `app/` (Routes) · `components/` (UI) · `lib/` (`n8n.ts` bzw. `api.ts`, `types.ts`).

## Backend-Anbindung: Eskalationsleiter

**n8n ist Backend Nummer 1.** Erst wenn n8n für den Fall nicht sinnvoll ist, eine Stufe weiter:

1. **Muster A: n8n-Webhook** (*immer zuerst*): Orchestrierung, Integrationen, zeitgesteuerte Abläufe, **auch nicht-streamende KI** (LangChain/AI-Agent-Nodes mit der Credential „Anthropic").
2. **Muster B: FastAPI**, wenn eigene Rechen-, Datenbank- oder Geo-Logik n8n sprengt. Service-Seite (Struktur, Docker, Betrieb) → Skill `backend-fastapi` (+ Beispiel `backend-example/`).
3. **Muster C: Next-natives KI-Streaming**, *nur* für **Token-Streaming** einer Chat-Oberfläche im eigenen Frontend (n8n-Webhooks geben *eine* fertige Antwort und streamen keine Tokens).

### Muster A: n8n-Webhook (Standard)
- Env: `NEXT_PUBLIC_N8N_BASE=https://…` (clientseitig, Adresse der n8n).
- URL-Builder gebündelt in `lib/n8n.ts`, z. B. `${NEXT_PUBLIC_N8N_BASE}/webhook/<pfad>`.
- ⚠️ **Webhook-Payload liegt n8n-seitig unter `.body`** (vgl. CLAUDE.md): Der n8n-Workflow muss das berücksichtigen, nicht das Frontend.
- ⚠️ Ein öffentlicher Webhook ist für alle erreichbar: im n8n-Workflow Eingaben prüfen und bei schreibenden Aktionen absichern (Skill `n8n-security-audit`).

### Muster B: FastAPI-Proxy / Monorepo
- Struktur: `frontend/` (Next.js) + `backend/` (FastAPI, Docker auf eigenem Server). Die **Service-Seite** steht im Skill `backend-fastapi`; hier nur die Frontend- und Proxy-Seite.
- `frontend/next.config.mjs` leitet `/api/*` an den Backend-Service weiter → **kein CORS**:

```js
// frontend/next.config.mjs
const backend = process.env.BACKEND_URL || "http://127.0.0.1:8080";
/** @type {import('next').NextConfig} */
export default {
  async rewrites() {
    return [{ source: "/api/:path*", destination: `${backend}/:path*` }];
  },
  // Kein Turbopack-Cache für `next build`, wie im frontend-starter (Grund im Skill frontend-scaffold)
  experimental: { turbopackFileSystemCacheForBuild: false },
  // Bildoptimierer aus wie im frontend-starter (Abschnitt „Bilder“ unten)
  images: { unoptimized: process.env.IMAGE_OPTIMIZER_ENABLED !== "true" },
};
```

- Frontend ruft immer **relativ** `/api/...` auf (nie die Backend-URL hart codieren).
- Veröffentlicht: `BACKEND_URL` beim Veröffentlichen als Env mitgeben (Adresse des Backend-Servers). Der buildbar-Deploy ist für die Next.js-App gedacht (`base_dir` = Ordner mit `package.json`); für das FastAPI-Backend einen eigenen Server einplanen.

### Muster C: Next-natives KI-Streaming (AI SDK)

**Nur** wenn eine Chat-Oberfläche **Token-Streaming** ins eigene Frontend braucht (sonst KI über n8n!). Dünner Route Handler, kein eigenes Backend. Provider: **Anthropic direkt** (Key als serverseitige Env).

Pakete: `ai@^6`, `@ai-sdk/anthropic@^3`, `@ai-sdk/react@^3`. Env: `ANTHROPIC_API_KEY` (nie als `NEXT_PUBLIC_*`).

⚠️ **Offener KI-Proxy:** Ein Route Handler wie unten hat **keinen Login**. Veröffentlicht mit echtem Key kann jede Person, die die Adresse kennt, auf Kosten des Keys chatten. Deshalb nur mit Schutz (Login, Zugangscode) öffentlich betreiben, einen Schalter wie `CHAT_ENABLED` vorsehen, Anfragegröße sowie `maxOutputTokens` begrenzen und nur Text-Teile von `user` und `assistant` ans Modell geben (siehe `frontend-starter/app/api/chat/route.ts`). Sonst kann der Browser Dateien von beliebigen Adressen (teils lädt sie der eigene Server) oder eigene `system`-Nachrichten unterschieben. Den gemeinsamen Bootcamp-Key nie ungeschützt veröffentlichen.

`lib/ai/model.ts`: eine Stelle für Provider und Modell:
```ts
import { anthropic } from "@ai-sdk/anthropic"; // liest ANTHROPIC_API_KEY aus der Env
// Günstig wegen gemeinsamem Bootcamp-Key (Claude Sonnet 5: 2 $ Input / 10 $ Output pro 1 Mio. Tokens).
export const getModel = () => anthropic("claude-sonnet-5");
```

`app/api/chat/route.ts`: Streaming-Endpoint (Kern, im Starter zusätzlich mit Schalter und Grenzen):
```ts
import { streamText, convertToModelMessages, type UIMessage } from "ai";
import { getModel } from "@/lib/ai/model";

export async function POST(req: Request) {
  if (process.env.CHAT_ENABLED !== "true") return new Response("aus", { status: 403 });
  const { messages }: { messages: UIMessage[] } = await req.json();
  // Nur Text von user und assistant ans Modell: keine Dateien, keine system-Nachrichten aus dem Browser
  const nurText = messages
    .filter((m) => m.role === "user" || m.role === "assistant")
    .map((m) => ({ ...m, parts: m.parts.filter((p) => p.type === "text") }))
    .filter((m) => m.parts.length > 0);
  const result = streamText({
    model: getModel(),
    messages: await convertToModelMessages(nurText),
    maxOutputTokens: 1024,
  });
  return result.toUIMessageStreamResponse();
}
```

Client (`"use client"`) mit `useChat` aus `@ai-sdk/react` (Standard-Endpoint `POST /api/chat`):
```tsx
const { messages, sendMessage, status, error } = useChat();
// senden:  sendMessage({ text: input })
// rendern: message.parts.filter(p => p.type === "text").map(p => p.text).join("")
```

- ⚠️ **Persistenz NICHT über SQLite:** Das Dateisystem einer veröffentlichten App ist flüchtig; eine lokale `.sqlite` ist nach dem nächsten Veröffentlichen weg. Chatverlauf und Daten → Supabase/Postgres oder n8n (Data Tables).

## Veröffentlichen über buildbar

Apps werden über **buildbar** veröffentlicht, nicht über einen anderen Hosting-Dienst. Ergebnis ist eine öffentliche Adresse wie `https://app-xxxx.buildbar.at`. Den genauen Ablauf mit allen Parametern beschreibt die **`CLAUDE.md` deines Repos**; in Kürze:

- **Web-Variante (claude.ai/code):** `npm run build` → committen und auf den Arbeits-Branch pushen → **Pull Request nach `main` mergen** (veröffentlicht wird aus `main`) → `POST https://hub-oew.buildbar.at/deploy` mit `token` (aus `.mcp.json`), `base_dir` (Standard `/frontend-starter`) und `env` (je Zeile `KEY=VALUE`). Antwortet `/deploy` mit `409` und einem `link`: dann fehlt der Deploy-Key — Link der Person geben, sie bestätigt bei GitHub einmal mit „Authorize", danach denselben `/deploy`-Aufruf wiederholen. Bleibt die Adresse stumm: `POST https://hub-oew.buildbar.at/status` mit `token` zeigt Ausgang und Fehlerzeilen des letzten Builds.
- **Desktop-Variante:** `POST https://deploy-oew.buildbar.at/prepare` (mit `repo` und `password`) liefert `deployId` und `public_key`; danach `POST https://deploy-oew.buildbar.at/publish` (mit `deployId`, `base_dir`, `env`, `password`) liefert die `url`. `password` ist das Bootcamp-Passwort aus dem Zugangsbereich. Was zwischen beiden Aufrufen zu tun ist (u. a. mit dem `public_key`), gehört zur Desktop-Variante und ist nicht Teil dieses Repos: siehe https://buildbar.at/oew/starten/desktop und die CLAUDE.md des Desktop-Repos https://github.com/freddy-schuetz/oew-ai-automation-bootcamp. **Spätere Änderungen:** `POST https://deploy-oew.buildbar.at/update` mit `repo` und `password` — dieselbe Adresse, kein zweites `/prepare` (das erzeugt eine zweite App unter neuer Adresse). Bleibt die Adresse bei 503: `POST .../status` mit `repo` und `password` nennt Ausgang und Fehlerzeilen des letzten Builds.
- `base_dir` ist der Ordner mit der `package.json` der App (Monorepo: z. B. `/frontend`). Beim Web-Deploy über den Hub immer einen Unterordner nutzen, der Repo-Root wird dort nicht unterstützt; beim Desktop-Deploy geht auch `/`.
- ⚠️ **`NEXT_PUBLIC_*` ist build-time:** Env **beim Veröffentlichen** mitgeben; nach einer Änderung **neu veröffentlichen**, sonst greift der alte Wert.
- Der **erste Build dauert einige Minuten**; eine Fehlermeldung wie „no available server" in dieser Zeit ist normal.
- Secrets nur über den `env`-Parameter bzw. `.env.local` (lokal, nicht committet), **nie** ins Repo. Der Supabase-`service_role`-Key gehört nie in ein Frontend.

## Drei Stolpersteine beim ersten Veröffentlichen

Alle am 19./20.09.2026 am echten Dienst gemessen.

**1. Veröffentlicht wird aus `main`.** Der Deploy-Dienst holt sich den Stand von `main`. Was nur
auf dem Arbeits-Branch der Sitzung liegt, ist nicht dabei; ein Repo, dessen Hauptzweig `master`
heisst, scheitert ganz (`fatal: Remote branch main not found in upstream origin`).

⚠️ **Der Dienst meldet trotzdem HTTP 200 und gibt eine URL zurück.** Man bekommt also eine
Adresse, hinter der nichts steht, und sucht den Fehler an der falschen Stelle. Deshalb vor jedem
Deploy: Pull Request nach `main` erstellen, mergen lassen, **dann** veröffentlichen.

**2. `NEXT_PUBLIC_*` wird zur BAUZEIT eingesetzt.** Die Werte müssen beim Deploy im
`env`-Parameter mitgegeben werden. Sie später nachzutragen wirkt nicht, es braucht einen neuen
Build. Symptom: Die Seite lädt, aber jeder Webhook-Aufruf scheitert, weil die Basis-URL leer ist.

**3. Der erste Build dauert rund drei Minuten** (gemessen: etwa 190 Sekunden). Vorher kommt kein
404, sondern gar keine Verbindung. Nicht zu früh aufgeben und neu deployen. Eine lokale Vorschau
gibt es im Web nicht: Die veröffentlichte Adresse ist die erste Stelle, an der du die App siehst.

## Vor dem Veröffentlichen verifizieren (Pflicht)

1. **`npm run build`**: Build muss grün sein (fängt SSR- und Type-Fehler vor dem Veröffentlichen ab).
2. Nur **Desktop:** `npm run dev` für eine lokale Vorschau. Im **Web** gibt es kein `localhost`; die Vorschau ist die veröffentlichte Adresse.
3. Erst dann committen, pushen (Web: Pull Request mergen) und veröffentlichen.

## Webhook-Aufruf aus dem Browser: geht, aber mit Nebenwirkung

n8n sendet bei Webhooks CORS-Header und **spiegelt den Origin** (gemessen:
`OPTIONS` gibt 204, `Access-Control-Allow-Origin` trägt den anfragenden Origin).
Der direkte `fetch` aus dem Frontend funktioniert also, ohne Proxy.

⚠️ **Es wird JEDER Origin gespiegelt.** Ein Webhook ohne Authentifizierung ist
damit von jeder beliebigen Website aufrufbar. Für Testdaten im Bootcamp
vertretbar. Sobald echte Daten daran hängen: Header-Auth am Webhook einschalten,
oder den Aufruf serverseitig in einen Route Handler legen, damit der Schlüssel
nicht im Browser steht.

## Bilder: Bildoptimierer standardmäßig aus

Der `frontend-starter` schaltet den Bildoptimierer von Next.js (`/_next/image`) in `next.config.mjs` ab, solange `IMAGE_OPTIMIZER_ENABLED` nicht `true` ist. Bilder über `next/image` erscheinen dann in Originalgröße und Originalformat.

Grund: Der Optimierer holt Bilder über den eigenen Server nach und folgt dabei auch Rewrites wie dem `/api`-Proxy aus Muster B. Eine Anfrage an `/_next/image?url=/api/...` erreicht so das Backend, an Regeln eines vorgeschalteten Webservers vorbei. Außerdem war der Optimierer in Next.js schon mehrfach Ort von Sicherheitslücken.

- Bilder gleich in passender Größe nach `public/` legen (WebP oder JPEG, selten breiter als 1600 px).
- Einschalten nur, wenn eine App viele große eigene Bilder zeigt und die Ladezeit wirklich zählt: `IMAGE_OPTIMIZER_ENABLED=true` beim Bauen **und** beim Start setzen (lokal in `.env.local`, dann neu bauen). Veröffentlicht gilt ein Wert aus `env` für Bauen und Start, übernommen wird `env` aber nur beim **ersten** Veröffentlichen. Ist die App schon veröffentlicht, trägt der Trainer den Wert nach, danach neu veröffentlichen. Fehlt der Wert beim Start, zeigen die Seiten kaputte Bilder; fehlt er nur beim Bauen, nutzen die Seiten den Optimierer nicht, erreichbar ist er trotzdem.
- Eingeschaltet: keine Rewrites auf `/api` (Muster B) in derselben App, Bilder fremder Server nur über eine enge `images.remotePatterns`-Liste.
- Die `images`-Zeile beim Umbau von `next.config.mjs` stehen lassen.

## Env-Var-Checkliste

- n8n-Webhook (Muster A): `NEXT_PUBLIC_N8N_BASE` (Frontend-Starter zusätzlich `NEXT_PUBLIC_HELLO_PATH`, auf der zentralen Bootcamp-n8n mit eigenem Kürzel, z. B. `mk-hello`)
- FastAPI-/Monorepo-App (Muster B): `BACKEND_URL`
- KI-Streaming (Muster C): `ANTHROPIC_API_KEY` + `CHAT_ENABLED` (nur mit Schutz)
- Supabase: `NEXT_PUBLIC_SUPABASE_URL` + `NEXT_PUBLIC_SUPABASE_ANON_KEY` (nur anon-Key, nur für Tabellen mit aktivierter Row Level Security und passenden Policies; sonst Daten über n8n)
- Bildoptimierer: `IMAGE_OPTIMIZER_ENABLED` (Standard aus; nur mit Grund und dann beim Bauen und beim Start, siehe „Bilder“)
- App-eigene Secrets: nur in `.env.local` bzw. im `env`-Parameter beim Veröffentlichen, nie im Repo.

## a11y-Mini-Checkliste (vor dem Veröffentlichen)

- Semantische Elemente (`<button>`, `<nav>`, `<main>`, `<label for>`) statt klickbarer `<div>`.
- Jedes Interaktionselement per Tastatur erreichbar; sichtbarer `:focus`-Zustand.
- Bilder mit `alt`; Buttons nur mit Icon bekommen `aria-label`.
- Farbkontrast ≥ 4.5:1 für Text; Status nie nur über Farbe kommunizieren.
- Formularfehler als Text + `aria-invalid`/`aria-describedby`.

## QA vor dem Veröffentlichen (manuell, leichtgewichtig)

- Normalfall und ein Fehlerfall je zentralem Ablauf im Browser durchklicken.
- Netzwerk-Tab: keine 4xx/5xx auf den `/api`- bzw. Webhook-Aufrufen.
- Mobile-Ansicht (375px) prüfen: Layout bricht nicht.
- Konsole frei von Errors und Warnings; **keine `console.log`-Reste** committen.
