# Suhas Bhairav OpenRouter Free Chat

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=nextdotjs)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white)](https://react.dev/)
[![OpenRouter](https://img.shields.io/badge/OpenRouter-Free%20Models-111111)](https://openrouter.ai/openrouter/free)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-4-38bdf8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A beautiful, fully streaming ChatGPT-style chatbot built with Next.js and the OpenRouter SDK. Suhas Bhairav OpenRouter Free Chat uses the `openrouter/free` router, which selects from free OpenRouter models while preserving a clean streaming chat experience.

Created by [Suhas Bhairav](https://suhasbhairav.com).

## Features

- Token-by-token streaming responses from `app/api/chat/route.js`
- Mobile responsive ChatGPT-like interface
- Auto-scrolling message transcript
- Multiline composer with Enter-to-send and Shift+Enter for new lines
- Stop-generation control using `AbortController`
- Empty-state prompt suggestions
- OpenRouter SDK integration with `openrouter/free`
- Tailwind CSS 4 styling

## Tech Stack

- [Next.js 16](https://nextjs.org/)
- [React 19](https://react.dev/)
- [OpenRouter SDK](https://openrouter.ai/docs/sdks/typescript)
- [Tailwind CSS 4](https://tailwindcss.com/)

## Getting Started

Install dependencies:

```bash
npm install
```

Create a local environment file:

```bash
cp .env.example .env.local
```

Add your OpenRouter API key:

```bash
OPENROUTER_API_KEY=sk-or-v1-your-key
NEXT_PUBLIC_SITE_URL=http://localhost:3000
```

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## API Route

The chatbot streams from:

```text
app/api/chat/route.js
```

The route accepts:

```json
{
  "messages": [
    { "role": "user", "content": "Hello!" }
  ]
}
```

It returns a `text/plain` streaming response that the UI reads with `response.body.getReader()`.

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `OPENROUTER_API_KEY` | Yes | Your OpenRouter API key. |
| `NEXT_PUBLIC_SITE_URL` | No | Used as the OpenRouter HTTP referer. Defaults to `http://localhost:3000`. |

## Scripts

```bash
npm run dev
npm run build
npm run start
npm run lint
```

## Deployment

Deploy to Vercel, Netlify, or any platform that supports Next.js App Router. Add `OPENROUTER_API_KEY` to your production environment variables before deploying.

## License

This project is licensed under the [MIT License](LICENSE).
