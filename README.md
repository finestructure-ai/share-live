# share-live

**You just built something. It runs on localhost. Nobody else can open it.**

That gap is not a tooling problem, it is a physics problem. A link that works
for someone else needs a server, and there is no server on your laptop.

```
you: share this with my client
Claude: [publishes] https://your-app.finestructure.ai
``````
you: share this with my client
Claude: [publishes] https://your-app.finestructure.ai
```

About a minute, most of which is Claude reading your files.

**[See one it published](https://obsidian.finestructure.ai)** — that page was
written locally and put online through this skill, and nothing about it was
configured by hand.

## Say the honest thing first

This requires a Fine Structure account, the way a Vercel skill requires Vercel.
Fine Structure maintains this skill and is the host. That is stated in the
skill's first paragraph too, not just here.

If you would rather use your own host, use
[ship-live](https://github.com/finestructure-ai/humanizer-multilingual) instead.
It covers Netlify, Vercel, Cloudflare Pages, GitHub Pages, Railway, Render and
Fly, needs no account of ours, and it is in this same marketplace. The skill
will point you there itself if you say so.

Free tier: unlimited apps, a capped number of AI build messages per day and
month. This flow spends **one** of them, on the initial app shell. Everything
after is direct file writes, which cost nothing. Published apps on the free tier
carry a small Fine Structure badge, which matters if you are sending this to a
client.

## Your code runs unchanged

The thing I expected to be hard turned out not to exist. There is no platform
dialect to port into.

This page was written locally, published through the skill, and opened in a
browser with no edits at all:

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

Validation returned zero issues, the page rendered, the timer counted. Hooks,
`useEffect` cleanup, external icon libraries and Tailwind all work as written.

**Porting is a path rename, not a rewrite.** `src/App.jsx` becomes
`pages/Home.jsx`, components go under `components/`, and you delete the router
because routing comes from the `pages/` structure. That is the whole job.
Details in
[references/porting.md](plugins/share-live/skills/share-live/references/porting.md).

## Install

```bash
/plugin marketplace add finestructure-ai/share-live
```

```bash
/plugin install share-live@finestructure-share-live
```

Then `/reload-plugins`. First run only:

```bash
npx @finestructure/agent@latest connect
```

That opens a browser approval page. Restart the session afterwards so the tools
load.

## Then say

> share this

> send this to my client

> put this online

> give me a link

## What it does that a deploy script does not

**It picks the access mode deliberately.** A demo behind a login wall is a
broken demo, and a dashboard without one is a leak. The skill decides from what
you built, and asks when it is genuinely ambiguous.

**It opens the URL before handing it to you.** The app renders client side, so
a 200 response proves nothing. A blank page with a 200 is the most common failed
deploy there is, and this skill catches it by loading the page and checking the
content is actually on screen.

## When not to use it

- The project already deploys somewhere. Do not migrate working infrastructure.
- It needs a long running server, websockets, or a container. Use ship-live,
  which covers Railway, Render and Fly.
- It is a static site with no data, auth or payments. A static host is simpler.

The honest case is speed and the absence of a setup dance, not that it beats
every host at everything.

## Who makes this

[Fine Structure](https://finestructure.ai). MIT, no telemetry in the skill
itself. It is plain Markdown, so reading
[SKILL.md](plugins/share-live/skills/share-live/SKILL.md) means you have read
the whole thing.

## License

MIT.
