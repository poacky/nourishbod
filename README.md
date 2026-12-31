# NourishBod local website

Open http://localhost:4173 while the server is running. To restart, open this folder in a terminal and run `node server.cjs` (or `npm start`). No build step or package installation is needed. Requires Node.js 18 or newer. The server binds to this computer only.

## Included

- Custom responsive website, original forest-green and ivory design, local food images.
- All six blueprint categories, with one sample recipe in each.
- Daily editorial calendar: six daily slots, one post in each category.
- Recipe search, category filters, saved recipes, serving adjustment.
- Seven-day meal planner, combined grocery quantities, text-file grocery download.
- Browser-local newsletter preview and clear-data control.

## Demo scope

This is a frontend prototype with a local static server, not a launched production service. Recipe drafts have not been kitchen-tested. Nutrition values and times are illustrative, not verified. Images are AI-generated illustrations. The smoothie and snack cards reuse the bowl illustration. The daily slots show the requested publishing cadence; no background AI generation or automatic publication is connected. Newsletter data, meal plans and bookmarks stay in browser local storage. No emails are sent, accounts created or payments accepted.

The six daily content pillars are High-protein breakfast, Protein desserts, Lunch and dinner, Vegetarian protein, Protein snacks, and Smoothies and drinks. The category and recipe structures are in `app.js`. The daily preview uses this device’s current date and shows local clock slots from 07:00 to 17:00 at two-hour intervals. It is not a scheduler.

Before a public launch, connect the content database and editorial approval workflow, AI generation service with usage controls, real email delivery and consent, tested recipes and verified ingredient-level nutrition. Configure public hosting, monitoring, backups, security review and relevant policies.

## Image provenance

Generated with the built-in image-generation tool. Delivered assets: `assets/hero.webp`, `assets/pancakes.webp`, `assets/bowl.webp`, `assets/brownie.webp`, `assets/tofu.webp`. Source PNGs were converted to optimized WebP, with no new image generation after the user requested proceeding with the available images.

Prompt set: premium natural food photography; warm ivory stone and linen; natural side daylight; realistic texture; no text, logos or watermarks. Subjects: (1) Greek yogurt bowl with oats, berries, almond butter and pistachios; (2) golden oat pancakes with yogurt and berries; (3) lemon herb chicken, quinoa, avocado and vegetables; (4) fudgy chocolate brownies on parchment; (5) crispy sesame tofu, broccoli, rice and edamame. Imagery is illustrative, not evidence of recipe testing.

## Validation

Browser checks cover the six categories, recipe opening and serving controls, bookmark persistence, meal planning, grocery download, search, local newsletter behavior, image loading and viewport overflow. Desktop and mobile screenshots are included in this folder.

## Visual refresh

The updated design adds oversized typography, lime accents, a floating glass navigation bar, layered food photography, rounded recipe cards, image-based daily editions and mobile bottom navigation. The mood shortcuts filter for recipes under 20 minutes, vegetarian meals and desserts; Surprise me opens a random recipe. These use the local recipe collection and do not claim connected AI personalization. All original recipe, saved-item and planning controls remain available. Desktop and 390px mobile interaction and overflow checks passed.
