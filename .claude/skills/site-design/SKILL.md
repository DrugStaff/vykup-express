---
name: site-design
description: "Design workflow for any website: pick 5 references, take them apart instead of copying, turn them into a design system (DESIGN.md), build, then run a critic. Use for новий сайт, редизайн, референси, «зроби красиво», «розбери, а не копіюй», критик, автопілот."
---

# Site design

One route from "make it beautiful" to a finished pull request. The owner is not technical: talk to them in simple Ukrainian, show pictures or previews, and keep code terms out of the chat.

## Which tool does what

- **This skill** runs the order of work: references, system, build, critic.
- **taste-skill** (if installed in the project) gives direction while building a page: its dials, layout variety and banned clichés.
- **impeccable** (if installed) is the critic and the finisher: `critique`, `audit`, `polish`, and narrow moves such as `typeset`, `layout`, `animate`, `bolder`, `quieter`.

Don't run the full build flows of both on one page. Where they disagree, the order is: the owner's words, the client's existing brand, DESIGN.md, then taste-skill, then impeccable. A violet brand stays violet even though both skills warn about purple.

If neither is installed in this project, do every step below yourself, and offer once to add them by copying `.claude/skills`, `.claude/agents` and `.impeccable/config.json` from another of the owner's site repositories.

## 1. Read the site first

Look at the real pages at phone and desktop width, the logo, colours, fonts and texts. Write down in three lines: who comes here, what one thing they should do, what must not change. Read `DESIGN.md` and `PRODUCT.md` if they exist.

For a small fix, skip to step 5. References are for a new page, a new site or a redesign.

## 2. Five references

Use the owner's links or screenshots. If there are fewer than five, find the rest and say which ones you added. If a site can't be opened from here, ask for a screenshot; never describe a site you haven't seen.

Make the five do different jobs, and take at least two from outside the client's industry:

1. composition and first screen
2. typography
3. colour, light and photo treatment
4. motion and interaction
5. how it sells: order of sections, proof, call to action

**The mistake to avoid:** taking one site you like and repeating how it looks. The result is a weaker copy that doesn't fit the client's content. Take the reason something works, not the picture of it.

## 3. Take apart, don't copy

Run this on each reference:

> Розбери цей сайт, а не копіюй його. Що саме тут працює і чому? Опиши правилами, а не враженнями: сітка й відступи, розміри та пари шрифтів, ролі кольорів, світло й фото, ритм секцій, рух, як веде до дії. Для кожного правила: який ефект воно дає людині, і чи підходить воно нашому клієнту. Окремо назви, що брати НЕ можна: логотип, тексти, фото, ілюстрації, впізнаваний фірмовий прийом.

Give measured values where you can read them (sizes, ratios, spacing, durations). Mark a value you estimated from a screenshot as an estimate.

Then combine:

| Layer | From which reference | The rule we take | How it changes for this client |
|---|---|---|---|

One donor per layer, no more than two layers from the same reference. Drop anything that fights the rest. Finish with one sentence that names the idea of the site; if it would suit any competitor, redo the table.

## 4. Design system

Write the result to `DESIGN.md` in the project root: Overview, Colors (with roles), Typography, Layout, Elevation & Depth, Shapes, Components, Do's and Don'ts. Put exact values in the YAML frontmatter and move them into the site's CSS as variables, so every page uses the same ones. If `DESIGN.md` exists, show what would change before replacing it.

Check text contrast (4.5:1 for normal text) and that the fonts have Czech, German and Ukrainian letters before settling on them.

## 5. Build

Build the first screen first, look at it at 390 px and 1440 px, fix it, then continue with the rest. Keep the site's stack, texts, prices, contacts, forms, languages and analytics. Never invent reviews, numbers, awards or client logos.

## 6. Critic

Judge the result as someone who did not make it. With impeccable installed, run its `critique` on the page and `audit` before handing over. Without it, score 0 to 10 with a reason and the exact place for each:

- clear in three seconds what this is and what to do
- hierarchy and spacing
- typography and readability on a phone
- looks made for this client, not for anyone
- the main action works, including keyboard and slow phone
- matches DESIGN.md

Fix the worst problems first and score again, at most three rounds. Do not raise a score without a visible change. Tell the owner what is still weak.

## Autopilot

When the owner says «автопілот» or asks to do it all without questions, run steps 1 to 6 in a row. Decide yourself, note each choice in one line, and finish with a pull request, before and after screenshots, the critic's scores and what you were unsure about.

Autopilot still stops for: publishing or merging, deleting content, changing prices, contacts or legal text, paid services, and anything sent to clients.
