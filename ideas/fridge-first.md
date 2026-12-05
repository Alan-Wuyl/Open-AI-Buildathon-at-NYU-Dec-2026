# Fridge First

Fridge First helps households decide what to use and what to buy by comparing daily fridge photos. It supports UN Sustainable Development Goal 12.3 by helping people use food they already have before it goes to waste.

## Daily workflow

1. Take one photo from the same angle each day. A future version can pair a fridge camera with a scheduled capture. Start with manual photo uploads.
2. Send the photo to an image analysis service. Return structured observations with the item name, visible count, package level when visible, and any readable date label. Use unknown for details the image cannot establish.
3. Compare today's observations with the previous confirmed inventory. Ask the user to review additions, possible changes, and items no longer visible. Keep prior items marked unverified until the user confirms they are gone.
4. Generate a short Use First list, a Buy Soon list, and meal suggestions from confirmed ingredients. Base a restock estimate on confirmed quantities and usage history, or on a user-defined low-stock threshold. If neither is available, request a quick stock check instead of giving a date.
5. Optionally run a daily scheduled job to send reminders based on user-confirmed dates and preferences.

## What the daily summary looks like

- **Use first** — Spinach, because you marked it for use tomorrow.
- **Buy soon** — Milk, because you confirmed it is almost empty. There is not enough usage history to estimate a purchase date.
- **Meal idea** — A spinach omelet using the spinach and eggs you confirmed are on hand.
- **Check** — The yogurt was not visible today. Confirm whether it moved or was used.

Date labels and user-entered reminder dates should stay distinct. Photo observations do not establish spoilage. Where the package contents are hidden, ask for a quick quantity estimate such as Full, Half, or Almost empty.

## Two-hour demo

Use two sample fridge photos from consecutive days. Show the inventory change, ask the user to confirm one ambiguous item, and generate one restock suggestion and one meal idea. If the vision service is unavailable, label the sample detections as demo data. Add the camera and scheduler after the photo-to-summary flow works.

Use Codex to build and test the integration. In the running app, send images to a vision-capable model and use the confirmed inventory to generate the daily summary.

## Demo pitch

Take one fridge photo a day. Fridge First shows what may have changed, asks you to confirm what it cannot see, and helps you decide what to eat first and what to buy next.
