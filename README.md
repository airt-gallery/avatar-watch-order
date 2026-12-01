# Avatar watch-order tracker

A simple on-device watch tracker for families watching the two animated Avatar series in order: Avatar: The Last Airbender, then The Legend of Korra. Seven books and 113 episodes, in the order they aired, with a numbered tick box for every episode, your progress and the next episode to watch.

Built by MSTR BLDR on **AiRT Official**. An unofficial fan reference, made for fun and written in our own words. Book names, episode counts and years are listed as facts; episode titles are not included. Avatar: The Last Airbender, The Legend of Korra and all related names are trade marks of Nickelodeon, part of Paramount. Not affiliated with, sponsored by or endorsed by Nickelodeon or Paramount.

## What it does

- **Book by book:** Water, Earth and Fire (61 episodes), then Air, Spirits, Change and Balance (52 episodes). Each book shows its name, the years it aired, its episode count and a short, spoiler-free note in our own words. No stills, logos, official art or trademarked fonts.
- **Tick off an episode:** tap its number to mark it watched; tap again to untick.
- **Tick off a whole book** in one tap (tap again to untick that book).
- **Progress:** watched out of 113, a percentage, a progress bar, each series counted separately, a count for each book, and the next episode to watch.
- **Filters:** Both, Airbender, Korra and To watch (hides finished books and ticked episodes).
- **Start again:** tap once, then tap again to clear every tick.
- **A note for parents:** both series were made for kids and families, but they have fantasy fighting and some scary or sad moments, and The Legend of Korra gets darker as it goes.
- Saved in this browser only (key `avatar-watch-order-tracker-data`). Works offline. One file, plain HTML, CSS and JavaScript. No libraries, web fonts, images, trackers or Ai features.
- Animated series only: the live-action film and series are not included.

## The list

**Avatar: The Last Airbender (2005–2008)**

- Book One: Water · 20 episodes · 2005 · A cheerful boy wakes up after a hundred years frozen in ice, and two new friends help him head north to learn his first new element.
- Book Two: Earth · 20 episodes · 2006 · The friends cross a huge, busy kingdom looking for a teacher, and a tough new friend joins the team.
- Book Three: Fire · 21 episodes · 2007–2008 · The team travel in secret, train hard and get ready for one big showdown before time runs out.

**The Legend of Korra (2012–2014)**

- Book One: Air · 12 episodes · 2012 · Seventy years on, a bold new Avatar moves to a bustling city to learn the one element she can't do yet.
- Book Two: Spirits · 14 episodes · 2013 · Restless spirits cause trouble, and the Avatar heads back home to the poles to put things right.
- Book Three: Change · 13 episodes · 2014 · New people discover powers of their own, and the Avatar sets out to help them while a dangerous group closes in.
- Book Four: Balance · 13 episodes · 2014 · A few years later, the Avatar has to find her feet again as a new leader tries to take charge of a whole nation.

## How it was tested

Checked in headless Chrome with the internet switched off (46 automated checks, all pass). All seven book names, episode counts and air years match Wikipedia's episode-list articles (see [SOURCES.md](SOURCES.md)), and the books are in air order. Progress worked out by hand: 3 of 113 = 3%, 24 of 113 = 21%, 25 of 113 = 22%, 113 of 113 = 100%. Also checked: each series counted separately, counts for each book, up next moves on, tick off and untick a whole book, Airbender and Korra filters (up next follows the filter), To watch hides finished books and ticked episodes, ticks and the filter are kept after a reload, reset needs two taps and clears everything, keyboard ticking keeps focus, screen-reader labels, bad saved data falls back safely, tap targets at least 44 px, no sideways scroll on a phone (320 and 390 px wide), works at desktop width (1280 px), no network requests and no console errors.

## How to run

**Use it free:** https://airt-gallery.github.io/avatar-watch-order/

Or run it locally:

1. Download `index.html`.
2. Open it in any modern browser, on your phone or computer.
3. On a phone, use the browser's "Add to Home Screen" so it opens like an app.

## The ASTARR prompt used

PROBLEM: My family is watching Avatar: The Last Airbender and then The Legend of Korra, but there are over a hundred episodes across seven books, and we keep losing track of which episode we're up to.

ASTARR PROMPT

ACT AS: A long-time Avatar fan and family TV guide who builds simple phone apps.

SPECIFIC TOPIC: A family-friendly watch order for the two animated series, Avatar: The Last Airbender and then The Legend of Korra, book by book. For each book, show its name, the years it aired and how many episodes it has, checked against a trusted list, with a short, spoiler-free note in your own words. Show episodes as numbered tick boxes only, with no episode titles or story text copied from anywhere. No stills, logos, official art or official fonts.

ACTIONS: List the books in order, grouped by series, with a big numbered tick box for each episode, a count for each book and a button to tick off a whole book. Show how many episodes we've watched, a progress bar and the next episode to watch. Add a filter for each series, a Still to watch filter, a reset that asks before it clears and a short note for parents. Test the counts and years against the list, and check the progress by hand.

RESULT&RULES: I want a mobile app with big buttons and a clean look, saved on this phone only. No connections to the internet or Ai tools. Family-friendly, and marked as an unofficial fan reference that isn't affiliated with Nickelodeon or Paramount.

ASTARR = Act As, Specific Topic, Actions, Result, Rules.

## Licence

Code: MIT. See [LICENSE](LICENSE). Avatar: The Last Airbender, The Legend of Korra and everything from the series belong to Nickelodeon and Paramount; the licence covers only our code and wording.

---
Sponsored by BizWithAi.ai, your Ai solutions partner.
