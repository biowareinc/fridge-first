# Fridge First

What can I cook tonight with what's already in my fridge?

- Quick ingredient entry (plain words: "2 lbs ground beef, half an onion")
- Top 3 dinner picks, ranked so the oldest food gets used first
- **Use This Up**: pick one ingredient and see what uses it, filtered by time
- **Week**: a 7-day family meal plan (dinner, plus optional breakfast and lunch) built around what's in the fridge, with swap, cooked, one-tap shopping list and share
- **Family**: optional Google sign-in (Neon Auth) so the whole family shares one fridge, shopping list and week; join with a 6-character code. Works without signing in, and data already on a phone is kept
- **Three layouts** (Classic Red, Garden Fresh, Night Kitchen) with a picker under “Change the look”; bottom tab bar; recipe pages
- Every recipe has a photo in `img/`, mapped in `PHOTO` in `index.html` (`PHOTO[recipe id]='img/name.jpg'`). A recipe without one falls back to an illustrated plate
- 116 easy recipes, 107 for the air fryer
- **Sides**: a dinner with no vegetable or starch among its needed ingredients gets a side suggested on its recipe page and in the week plan (`p.s` on the plan entry), with “Another side” to shuffle. See `STARCH`, `VEG`, `pickSide`.
- **Nutrition**: every recipe page has a “Nutrition per serving” button (serving size, calories, protein, carbs, fat). Values are estimates kept in `NUT`, one line per recipe in recipe order, so add a line whenever a recipe is added.
- **Eating preferences** (footer link): High protein, Lower fat, Lower sodium, Low carb, Lighter, Vegetarian. They filter `RA()` using the `NUT` estimates (`DIETS`), are kept per phone in `S.diet`, and never hide planned meals.
- **Cooked & rated** (footer link): ticking “Cooked” in the week or tapping “I cooked this” logs the meal in `S.log` (times cooked, last date); each recipe page has a 1 to 5 star rating. The week planner prefers 4 and 5 star meals and skips 1 and 2 star ones. Synced with the family.
- **Spices**: spices and seasonings are ingredients of type `x` (`SPRX`). Each recipe's spice list is read from its own steps, shown apart from the food on the recipe page, and kept in a separate Fridge section. They are not used up by cooking and do not count toward “Need”.
- **Dishes by culture**: one-tap packs of family basics (footer link). Packs so far: Puerto Rican (21 dishes, all with photos) and Cuban (26 dishes, all with photos, plus tostones and maduros, which both packs share). A recipe can belong to more than one pack (`pr,cu`). (arroz con gandules, mofongo, habichuelas guisadas…). Pack recipes carry a pack key as their last field; `PACKS` in `index.html` defines each pack and its ingredients
- Shopping list for missing ingredients, with "move checked to fridge"

Static site: `index.html`, plus `vendor/neon.js` (the bundled `@neon/neon-js` 0.10.4 SDK, Apache-2.0, loaded only when Family is used). Deployed on Vercel at https://fridge-first-one.vercel.app.

Family data lives in the Neon project `fridge-first` (tables `households`, `members`, `household_state`; row-level security plus `create_household`, `join_household`, `save_state`, `leave_household`). No keys are needed in Vercel: the browser talks to Neon Auth and the Neon Data API directly.

© BIOWARE INC. All Rights Reserved.
