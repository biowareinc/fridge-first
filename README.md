# Fridge First

What can I cook tonight with what's already in my fridge?

- Quick ingredient entry (plain words: "2 lbs ground beef, half an onion")
- Top 3 dinner picks, ranked so the oldest food gets used first
- **Use This Up**: pick one ingredient and see what uses it, filtered by time
- **Week**: a 7-day family meal plan (dinner, plus optional breakfast and lunch) built around what's in the fridge, with swap, cooked, one-tap shopping list and share
- **Family**: optional Google sign-in (Neon Auth) so the whole family shares one fridge, shopping list and week; join with a 6-character code. Works without signing in, and data already on a phone is kept
- **Three layouts** (Classic Red, Garden Fresh, Night Kitchen) with a picker under “Change the look”; bottom tab bar; recipe pages
- Food pictures are illustrated plates for now. To use real photos, add files under `img/` and map them in `PHOTO` in `index.html` (`PHOTO[recipe id]='img/name.jpg'`)
- 86 easy recipes, 77 for the air fryer
- Shopping list for missing ingredients, with "move checked to fridge"

Static site: `index.html`, plus `vendor/neon.js` (the bundled `@neon/neon-js` 0.10.4 SDK, Apache-2.0, loaded only when Family is used). Deployed on Vercel at https://fridge-first-one.vercel.app.

Family data lives in the Neon project `fridge-first` (tables `households`, `members`, `household_state`; row-level security plus `create_household`, `join_household`, `save_state`, `leave_household`). No keys are needed in Vercel: the browser talks to Neon Auth and the Neon Data API directly.

© BIOWARE INC. All Rights Reserved.
