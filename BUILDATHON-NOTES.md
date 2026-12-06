# Buildathon notes

## December 5, 2026

The team chose household food waste, part of UN SDG 12.3. The final product, **FridgeTwin**, helps people find food they already have and turn it into a practical dinner plan.

## What we built

- **Event Surplus Pickup** was our first concept. A host lists surplus supplies, someone claims them, and the host records the actual pickup quantity. The existing prototype is available at [index.html](index.html).
- **Fridge First** explored one photo per day, image recognition, Codex analysis, dated inventory history, and downloadable Markdown reports. The [concept](ideas/fridge-first.md) and [standalone Alan Demo](alan-demo/) are preserved.
- **FridgeTwin** is the final shared app. The frontend has Fridge, 3D, Plan, and Impact views. The backend uses OpenAI for image recognition and dinner planning. The supplied Gaussian-splat scan is stored at [`fridge.spz`](fridgetwin/web/public/fridge.spz). Users can confirm a food's shelf from the 3D view, and the location is reflected in the fridge and plan views.
- The final app lists unclear packages for review and supports manual entry by name, quantity, and shelf. A use-first estimate is optional. The dinner plan can be downloaded as an iCalendar file or used to schedule phone reminders through ntfy.

## How we presented it

Open the saved sample in one window and a fresh live-upload page in another. Start with the nine-item sample and its three dinner cards. Then upload a fridge photo live. The first window is an explicitly labeled example. The second shows what the model can identify in the uploaded photo and gives the user a way to enter missing information.

The camera can identify some readable labels and visible items. It cannot see through an opaque box. Shelf edits improve the location record. Quantity and freshness estimates remain uncertain when the image lacks supporting information.

## Team workflow

The [shared contracts](fridgetwin/CONTRACTS.md) defined how the frontend, backend, and 3D work fit together. The [role prompts](fridgetwin/prompts/) gave each contributor an independent part to build. The collaboration history is available from the original team's pull requests for the [frontend](https://github.com/AlbertChenpd3/OpenAI-Buildathon-Project/pull/1), [live upload](https://github.com/AlbertChenpd3/OpenAI-Buildathon-Project/pull/2), [calendar export](https://github.com/AlbertChenpd3/OpenAI-Buildathon-Project/pull/3), and [3D shelf reporting](https://github.com/AlbertChenpd3/OpenAI-Buildathon-Project/pull/4).

## Verification during rehearsal

- A live test of one fridge photo returned orange juice and Japanese barbecue sauce. The plan endpoint returned three dinners in that run. In a subsequent test, the recognition request timed out, so we kept the sample available as a stage fallback.
- The browser rehearsal exercised the inventory and meal views, corrected a 3D shelf location, switched between 3D and the photo, exported three calendar events, and saved a manually entered item with an unknown date.
- The sample and live pages are independent when opened in separate browser profiles or windows with separate storage. See the [run instructions](README.md) for the two URLs.

The repository includes the public project assets and placeholder configuration. Runtime keys, notification topics, local configuration, and private rehearsal files are kept outside the archive.
