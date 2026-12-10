# E-learning platform · gamified and bilingual (ES↔EN)

**Live:** [elearning.betoluchenco.es](https://elearning.betoluchenco.es/) · **Portfolio:** [betoluchenco.es/home/en](https://betoluchenco.es/home/en/)

> 🔒 Source code is private. This repository is a case study: what the product does and how it was built.

My own online learning platform with cardiology course content. A Next.js 16 App Router application that combines interactive lessons, a gamified progression system, exams paid with tokens, a multi-role admin panel and automatic offline ES↔EN translation. Installable as a PWA.

| | | |
|---|---|---|
| ![Home page](img/01.webp) | ![Mobile](img/04.webp) | ![Lesson](img/08.webp) |
| Home page with a sample question marked instantly | Bottom navigation like a native app | Lessons in short slides |

## Highlights

- **Interactive lessons** — markdown blocks mixed with 5 question types: single choice, multiple choice, true/false, short answer and clinical case.
- **Gamification** — 6 ranks from Student to Head of Department, XP, daily streaks and a global ranking.
- **Exams with tokens** — spend 120 points per attempt, instant results, certification above the pass mark.
- **Automatic ES↔EN translation** — a self-hosted worker (LibreTranslate) translates new content in under 5 minutes, with no external API.
- **Full admin editor** — hierarchical CRUD (tracks → modules → lessons), markdown editor with preview, i18n editor, drag & drop and *view-as*.
- **Hardened auth** — custom JWT with a persistent blacklist, Cloudflare Turnstile, per-IP rate limiting and `httpOnly` + `SameSite=Strict` cookies.

## Stack

Next.js 16 · React 19 · TypeScript · MariaDB · Tailwind CSS v4 · Zustand · JWT · Cloudflare Turnstile · Brevo SMTP · PWA · Windows service (NSSM) behind Apache + Cloudflare

<details>
<summary><strong>🇪🇸 Español</strong></summary>

Plataforma de aprendizaje online propia y bilingüe ES↔EN, con temario de cardiología. Aplicación Next.js 16 con lecciones interactivas (5 tipos de pregunta), sistema gamificado de 6 niveles con XP, rachas y ranking, exámenes con tokens, panel de administración multirrol con *view-as* y traducción automática ES↔EN sin APIs externas. PWA instalable con autenticación reforzada (JWT propio, Turnstile y límites por IP).

El código es privado: este repositorio es la ficha del proyecto.
</details>

---
Built end to end by [Alberto](https://github.com/Betoluchenco) · [LinkedIn](https://www.linkedin.com/in/betoluchenco/)
