# Jasmine Wilson portfolio

Static site for [jasminewilson.com](https://jasminewilson.com). Visual design is the Framer export. Do not restyle it.

Repo: https://github.com/HeyJasmineJ/UX-Portfolio  
Live: https://jasminewilson.com  
Host: Vercel project `jasmine-wilson-portfolio`. Push to `main` deploys.

This is the portfolio only. Moody Studios is a different repo.

## Run

```bash
npm start
```

http://localhost:3000/ — hard-refresh after CSS/JS changes.

Pages: `/`, `/about`, `/project`, and case studies under `/project/{claritea,nevro,arrive-logistics,qualtrics,punchh,vodii-flueid,tripping}`.

## Copy and layout

- Do not invent metrics, quotes, or case-study outcomes.
- Do not change layout, type, color, or component structure.
- Copy lives in the exported HTML. Framer splits headlines into letter spans, so plain find-and-replace often misses them. Use `scripts/rewrite_copy.py`, then run `python3 scripts/rewrite_copy.py`.
- `overrides.css` and `overrides.js` only fix behavior (menu, contact mailto, lightbox, stuck animations). They are not a restyle.
- Keep the current year count until Jasmine says otherwise. About says **9 Years in UX** (since 2017); the home intro and Projects bio say nine years to match.
- Title on the site: **Senior UX Engineer**.
- Contact on the site: `jasminejwilson1@gmail.com`. Résumé is the Google Drive link already in the header. LinkedIn is `https://www.linkedin.com/in/jasminejwilson/`.
- Claritea is hidden for now: one rule at the end of `overrides.css` hides its card on Home and Projects. Delete that rule to bring it back. The page itself is still at `/project/claritea`.
- Verify UI at desktop, tablet (~1024), and phone (~390). Check the Menu on tablet and phone: it stays closed until Menu is tapped.

## Recruiter copy already on the pages

- Hero: “UX engineer in Austin. I design the interface, and I can write the code.”
- Vodii role: Design, front-end and PM
- Claritea and Nevro roles: Design and front-end
- Skills: production front-end, not “prototyping in React”
- Accessibility is named on Nevro’s patient app and in Skills. No WCAG scores.

## Cursor Cloud specific instructions

- The site is static. `npm start` serves it on port 3000.
- Verify UI changes in the browser at desktop, tablet (~1024), and phone (~390).
- Push to `main` deploys on Vercel (`jasmine-wilson-portfolio`).
