# cognition-faa

A single-page Next.js site showcasing Devin for FAA application and database modernization, plus the DevinClaw FAA overlay in [`devinclaw/`](devinclaw/README.md) (Markdown and JSON only; the site does not use it).

## Run it locally

Needs Node.js 18.18+, 19.8+ or 20+ (what the locked Next.js 15 requires) and npm. There are no environment variables, API keys, backend or database.

```bash
git clone https://github.com/COG-GTM/cognition-faa.git
cd cognition-faa
npm ci
npm run dev        # http://localhost:3000
```

## Build

Stop `npm run dev` first: the build rewrites the `.next/` folder the dev server serves from.

```bash
npm run build          # type-checks, then writes the static site to out/
npx serve@latest out   # serves out/ on http://localhost:3000; any static file server works
```

`next.config.ts` sets `output: "export"`, so `npm start` (`next start`) does not work; serve `out/` instead.

## Checks

- There is no test suite.
- `npm run build` runs the TypeScript check.
- `npm run lint` is not configured (no ESLint config or dependency) and stops at an interactive "How would you like to configure ESLint?" prompt.
