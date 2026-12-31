# FactGuard: early website

A front-end prototype from 2025 for FactGuard, a project for checking news and claims.

**The current version is in [FactGuard-Multilingual-Fake-News-Detection-System](https://github.com/anwarshah16/FactGuard-Multilingual-Fake-News-Detection-System).** That one searches for evidence and shows its sources. The team behind the project is credited there.

[Open this prototype](https://fact-guard.vercel.app)

## What it is, and what it isn't

This repository holds the design and the screens: home, how it works, about, contact, sign-in and the analysis page.

- **There is no fact-checking behind it.** The analysis page shows the same sample result for any text.
- Sign-in uses one demo account, set in [`src/context/AuthContext.jsx`](src/context/AuthContext.jsx). Sign-up does not create accounts.
- Text files can be loaded into the analysis page. PDF files cannot be read yet.
- The contact form does not send messages.

## Built with

React 19, Vite, Tailwind CSS, React Router and Framer Motion.

## Run it

You need Node.js 20 or newer.

```bash
git clone https://github.com/anwarshah16/FactGuard.git
cd FactGuard
npm ci
npm run dev
```
