# andrewthorp.com

My personal website.

## About

A simple one-page site: a short intro, side projects ([tryground.io](https://tryground.io),
[rarequest.io](https://rarequest.io)), work, interests, and links. Plain HTML and CSS, plus a few lines of JavaScript for the light/dark toggle.

## Local Development

```bash
npm install
npm start
```

Visit `http://localhost:3000` (or `PORT=8080 npm start` for a different port).

It's a static site — Express (`server.js`) just serves the `public/` folder. You can also
open `public/index.html` directly, or serve it with any static file server.

## Deployment

Deployed to fly.io. CI (`.github/workflows/fly-deploy.yml`) deploys on push to `master`.

```bash
# https://fly.io/docs/flyctl/install/
fly auth login
fly deploy        # first time: fly launch
```

## Tech Stack

- Plain HTML / CSS — no frameworks, no build step
- Node.js + Express (static file server only)
- Deployed on fly.io

## License

MIT License — Copyright (c) 2025 Andrew Thorp
