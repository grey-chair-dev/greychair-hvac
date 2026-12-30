# Grey Chair HVAC

Website for a Cincinnati heating, cooling, plumbing and electrical business, with a troubleshooting helper.

<p align="center"><img src="docs/screenshot.png" width="760" alt="Home page of Grey Chair HVAC"></p>

## Run it

You need Node.js 18 or newer.

```bash
git clone https://github.com/grey-chair-dev/greychair-hvac.git
cd greychair-hvac
npm install
npm run dev
```

Open <http://localhost:3000>.

Optional: to try the AI troubleshooter, create `.env.local` with:

```bash
VITE_GEMINI_API_KEY=your_key_here
```

`npm run build` writes the static site to `dist/`, and `npm run preview` serves that build.

## What is in it

Service pages for heating, cooling, plumbing, electrical and generators, plus about, contact, financing and a maintenance plan.

Built with React, TypeScript and Vite.

## Before you publish

- **Phone numbers are 555 placeholders.** Replace them.
- **Forms do not send anything.** Submitting only updates the page. Connect them to a form service or a server first.
- **The Gemini key ends up in the browser bundle.** Anyone can read it from the deployed site. Move the call behind a server, or restrict the key, before publishing.
