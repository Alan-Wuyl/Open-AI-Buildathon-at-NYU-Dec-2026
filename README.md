# OpenAI Buildathon at NYU

[Chinese edition](README%28CN%29.md)

December 5, 2026. This repository collects the prototypes and the final team application built around UN Sustainable Development Goal 12.3, reducing food waste.

| Project | What it does |
| --- | --- |
| [FridgeTwin](fridgetwin/) | Final team app. Scan a fridge photo, review the food and shelf locations, plan three dinners, and export a calendar or schedule phone reminders. Includes the 3D scan, runnable source, and demo fixtures. |
| [Fridge First / Alan Demo](alan-demo/) | Earlier standalone prototype for daily photo uploads and downloadable analysis reports. |
| [Event Surplus Pickup](index.html) | First prototype for listing, claiming, and handing off leftover event supplies. |
| [Fridge First concept](ideas/fridge-first.md) | Early product idea and demo scope. |
| [Buildathon notes](BUILDATHON-NOTES.md) | What we built, how we presented it, and what each prototype can verify. |

## Run FridgeTwin

With Node.js and npm installed, clone this repository and run:

```sh
cd fridgetwin/web
npm ci
npm run dev
```

Open [http://localhost:3000/?demo=1](http://localhost:3000/?demo=1) and select **Use demo photo**. The bundled photo, sample inventory, and sample dinner plan work without API credentials. Start a separate live session at [http://localhost:3000/?demo=0](http://localhost:3000/?demo=0) for uploaded photos.

For live recognition and meal planning, copy [`.env.example`](fridgetwin/web/.env.example) to `fridgetwin/web/.env.local` and set your own `OPENAI_API_KEY` there. Set `NTFY_TOPIC` only if you want phone notifications. The calendar download works without a notification account. The example contains blank credential fields, and the project's Git ignore rules exclude the filled local file.

From `fridgetwin/web`, run `npm run lint` and `npm run build` to check the app before deploying.

## Project source

The [FridgeTwin folder](fridgetwin/) is a working snapshot of the [original shared team repository](https://github.com/AlbertChenpd3/OpenAI-Buildathon-Project) at [commit `fbf08e3`](https://github.com/AlbertChenpd3/OpenAI-Buildathon-Project/commit/fbf08e3d5152e3e813c18f0e265dd58755e4c32a). The [team README](fridgetwin/README.md), [plan](fridgetwin/PLAN.md), [API contracts](fridgetwin/CONTRACTS.md), and [role prompts](fridgetwin/prompts/) are included.
