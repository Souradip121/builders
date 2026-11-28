---
title: "My ₹0 stack for a 24-hour hackathon"
---

# My ₹0 stack for a 24-hour hackathon

Every tool here has a free plan that's enough to go from idea to a deployed demo in 24 hours. Limits checked on the official pages on 28 Nov 2026.

## The stack
| Layer | Tool | Free tier (key limits) |
|---|---|---|
| Sketch | [Excalidraw](https://excalidraw.com) | Free, open source whiteboard in the browser |
| Design (optional) | [Figma Starter](https://www.figma.com/pricing/) | Free, unlimited drafts |
| Frontend | [Next.js](https://nextjs.org) + [Tailwind CSS](https://tailwindcss.com) | Free, open source |
| UI kit | [shadcn/ui](https://ui.shadcn.com) | Free, open source components |
| DB + auth | [Supabase](https://supabase.com/pricing) | 500 MB database, 50,000 MAU, 1 GB file storage, 5 GB egress, 2 active projects; projects pause after 7 days of inactivity |
| Alt backend | [Firebase Spark](https://firebase.google.com/pricing) | Firestore 1 GiB stored, 50K reads / 20K writes a day; Auth 50K MAU; Cloud Storage needs the Blaze plan |
| AI | [Gemini API via Google AI Studio](https://aistudio.google.com) | Free tier on Flash models (e.g. Gemini 3.8 Flash, 3.5 Flash-Lite). Rate limits are per project and shown in AI Studio. Free-tier content may be used to improve Google's products, so don't send private data |
| Deploy | [Vercel Hobby](https://vercel.com/docs/plans/hobby) | 100 GB transfer, 1M function invocations a month; personal or non-commercial use only |
| Backup host | [Netlify Free](https://www.netlify.com/pricing/) | $0, 300-credit limit, custom domains with SSL |
| Demo video | [OBS Studio](https://obsproject.com) | Free, open source (Windows, macOS, Linux) |
| Repo | [GitHub Free](https://github.com/pricing) | Unlimited public/private repos, 2,000 Actions minutes a month |

## Setup (about 15 minutes)
```bash
npx create-next-app@latest my-hack   # defaults include Tailwind + App Router
cd my-hack
npx shadcn@latest init               # then: npx shadcn@latest add button card
npm i @supabase/supabase-js @google/genai
npx supabase init                    # optional: local Supabase config
npx vercel                           # first deploy
```
Get a Gemini API key in Google AI Studio and put it in `.env.local`; add the same variables in Vercel's project settings.

## 24-hour timeline
- **Hour 0-1:** pick one problem and one user; sketch 3 screens in Excalidraw.
- **Hour 1-2:** scaffold the app, push to GitHub, deploy once (so deploys never surprise you).
- **Hour 2-12:** build only the path you'll show in the demo. Hardcode or fake the rest.
- **Hour 12-18:** add Supabase auth + tables, wire in the Gemini call, redeploy.
- **Hour 18-22:** polish the UI, write the README (problem, demo link, tech, how to run).
- **Hour 22-24:** record a 2-minute demo in OBS, submit at least an hour early.

## Sources (checked 28 Nov 2026)
- https://supabase.com/pricing
- https://firebase.google.com/pricing
- https://aistudio.google.com/docs/pricing
- https://vercel.com/docs/plans/hobby
- https://vercel.com/legal/terms
- https://www.netlify.com/pricing/
- https://github.com/pricing
- https://obsproject.com
- https://ui.shadcn.com/docs/installation/next
- https://www.figma.com/pricing/

---

Found this useful? Follow [@souradip.sh](https://www.instagram.com/souradip.sh/) for one builder tool a day.
