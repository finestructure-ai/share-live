# Porting a local prototype

Verified by publishing a real prototype through this exact flow and loading the
result in a browser.

## What works unchanged

A page written locally with hooks, an external icon library, a timer and
Tailwind classes published and ran with no edits at all:

```jsx
import React, { useState, useEffect, useCallback } from "react";
import { Play, Pause, RotateCcw } from "lucide-react";

export default function Home() {
  const [seconds, setSeconds] = useState(0);
  const [running, setRunning] = useState(false);
  useEffect(() => {
    if (!running) return;
    const id = setInterval(() => setSeconds((s) => s + 1), 1000);
    return () => clearInterval(id);
  }, [running]);
  ...
}
```

Validation returned zero issues, the page rendered, and the timer counted. So:

- React hooks, including `useEffect` cleanup and intervals
- `lucide-react` icons
- Tailwind utility classes
- Default exports from `pages/*.jsx`
- Plain ES module imports

Do not rewrite working code into a platform dialect. There is no dialect.

## What to change

**File paths.** This is usually the whole job.

| Local | Platform |
| --- | --- |
| `src/App.jsx` | `pages/Home.jsx` |
| `src/pages/Settings.jsx` | `pages/Settings.jsx` |
| `src/components/Card.jsx` | `components/Card.jsx` |
| `src/layouts/Root.jsx` | `Layout.jsx` |

Page file names map to routes, so `pages/Settings.jsx` is `/Settings`.

**Router code.** Delete it. Routing comes from the `pages/` structure, so
`BrowserRouter`, `Routes` and `Route` are unnecessary. Keep `Link` style
navigation but point it at the page names.

**Build config.** `vite.config.js`, `index.html`, `package.json`, `postcss` and
`tailwind.config` do not travel. The platform builds in the browser.

**Anything reading the local filesystem.** There is no filesystem. Data belongs
in entities.

**Secrets.** Never write an API key into a file. Client code is public. Use the
platform secrets tools and call from a server function.

## Data that has to persist

Local prototypes usually hold state in `useState` or `localStorage`. That is
fine for a demo and disappears per visitor.

If the recipient is meant to enter something that survives a reload, or two
people are meant to see the same data, it needs an entity:

1. `create_entity_schema` with the fields
2. Replace the local state with entity reads and writes
3. `seed_entity` with a few rows so the demo is not an empty table

Do not do this by default. Most things being shared are demos, and a demo with
sample data in memory is exactly right. Ask before adding a database.

## Imports that are not available

The platform mocks common npm packages so a missing dependency does not crash
the app, but not everything resolves. If `validate_app` reports an import
problem, either inline the small helper or drop the dependency. Do not guess at
a substitute library and hope.

## Checklist before publishing

1. Entry page is at `pages/` and exports a default component
2. Router scaffolding removed
3. No secrets in any file
4. `validate_app` returns zero errors
5. Access mode chosen deliberately, `public_open` for a demo
6. The published URL opened in a browser and the content confirmed on screen

Step 6 is not optional. The app renders client side, so a 200 response tells you
nothing about whether the page works.
