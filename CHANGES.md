# Changes

## 2026-12-19: "Merry Christmas" on the Phrases page (Joel)

- "Merry Christmas" is now one of the phrases to try under the Phrases search box. It finds the lexicon's own entry haawyaan, "Merry Christmas" (Sw67-av103), shown as a Dictionary word card.

## 2026-12-19: Cards | Stats switch on Flash cards

- A two-part switch at the top of Flash cards moves between your cards and your stats in one tap.
- The stats screen's Back button now shows only after a study session; the switch covers the rest.
- The "See all stats" link under Start is gone (the switch replaces it); the Done for today card keeps its button.

## 2026-12-19: Flash cards as setup, study and stats screens (Joel: "Build both")

- **Setup** (`#practice`): intro and FSRS line, deck, direction, Filter, new words a day, and one big **Start** button that says what is waiting ("Start: 4 due, 2 new"). Under it, "8 words learned · 3-day streak · See all stats". Choices are remembered, so a returning learner only taps Start.
- **Study** (`#practice-study`): a small line with the deck and direction and a **Change** link back to setup, then the card alone. Keys 1 to 4 and Space work only here.
- **Done for today**: when the cards run out, the card says how many were answered today and how many right, with Learn 5 more (or Go through the deck again), See all stats and Back to decks.
- **Stats** (`#practice-stats`): the full stats on their own screen with a Back button.
- Browser Back moves between the screens. "Practice as flash cards" on Saved words, First words, Conversations and the Mind map go straight to the study screen, since the deck is already chosen.

Script: `explore-mohican/flashcard-fixes/patch_screens.py` in the project files.

## 2026-12-19: 30-day strip removed; top of Flash cards tidied for iPhone (Joel's screenshot)

- The 30-day strip under Your study days is gone (Joel: "The visual isn't even that great"). The study-day boxes stay. Stat boxes no longer break long words anywhere.
- On a phone: the Flash cards icon sits beside the heading, so the intro text uses the full width; the five deck choices are pills that wrap onto two rows, so Mind map is always visible; the direction button stays on one line and Filter takes only the room it needs.

Script: `explore-mohican/flashcard-fixes/patch_remove_strip_tidy.py` in the project files.

## 2026-12-19: telling learners about FSRS (Joel: "we should tell users")

- Under the Flash cards intro: "Scheduled with FSRS, the open memory algorithm Anki uses, so each word comes back around when you are about to forget it", linking to About.
- About has a new section, **How flash cards are scheduled** (`#guide-flashcards`), in both About menus: what FSRS is, what the four answers do, and that it runs with FSRS-5's standard settings on the device.

Script: `explore-mohican/flashcard-fixes/patch_fsrs_notice.py` in the project files.

## 2026-12-19: flash cards use FSRS (Joel: "Switch to FSRS")

- The fixed 1, 3, 7, 16, 35, 75-day ladder is replaced by **FSRS-5** (Free Spaced Repetition Scheduler, the method Anki uses by default), with its standard default parameters. It is written into the page from the published algorithm (open-spaced-repetition, MIT licence): no outside library or CDN.
- **Four answers**: Again, Hard, Good, Easy, each showing when the word comes back (a new word: Hard tomorrow, Good in 3 days, Easy in 16 days). Two by two on a phone. Keys 1 to 4 on a computer.
- **Old progress carries over**: a card saved before this change (box and due day) is read as stability = its old gap, with middling difficulty (a little higher for each past miss), and keeps its due day. Old progress files load the same way.
- **Stats**: "learned" is still a next review a week or more away. Again counts as missed; Hard, Good and Easy count as right.
- "How this works" now describes FSRS.

Script: `explore-mohican/flashcard-fixes/patch_fsrs.py` in the project files.

## 2026-12-19: Your stats fits an iPhone screen (Joel's screenshots)

On iPhone Safari the 30-day strip (30 boxes in a grid) came out wider than the screen, which made the whole Your stats panel scroll sideways and cut off its right column. The strip is now one SVG that scales to the width it is given, and the stats boxes may shrink and wrap long words. Script: `explore-mohican/flashcard-fixes/patch_strip_fit.py` in the project files.

## 2026-12-19: a tidier top on Flash cards (Joel: "Tidy it")

- **Decks in one row**: on a phone the five deck choices sit in one row you can swipe sideways (they were two rows, with Mind map alone).
- **Direction as one switch**: one button shows the direction (Mohican → English ⇄) and flips it. The old two-button group is still in the page, hidden, so nothing else changed.
- **Filter button**: topic and part of speech open from a Filter button, shown only on All words. It reads "Filter (1 on)" when a filter is set.
- **New words a day** moved up beside the counts above the card (out of "How this works"), shown only on All words, where it applies.

Script: `explore-mohican/flashcard-fixes/patch_tidy_top.py` in the project files.

## 2026-12-19: 30-day activity strip in Your stats (Joel: "Queue the strip")

Under "Your study days": one dot per day for the last 30 days, filled on days studied, today ringed, with "N of 30 days" under it. Worked out from the progress already kept. Script: `explore-mohican/flashcard-fixes/patch_activity_strip.py` in the project files.

## 2026-12-19: three more stats in Your stats (Joel: "Add all three")

- **Due tomorrow** is its own box in "This deck": reviews due tomorrow if you stop now (cards left today count too), plus the new words.
- **Progress in your decks**: All words, plus every deck with at least one card started (Saved words, each First words topic, each conversation, and saved Mind map decks), as "First words: Greetings, 3 of 12 learned" with a bar. Counts the current direction. All words here ignores the topic filters.
- **Right answers by direction**: Mohican → English and English → Mohican side by side, all time.

Nothing new is stored: all of it is worked out from the progress already kept. Script: `explore-mohican/flashcard-fixes/patch_stats_additions.py` in the project files.

## 2026-12-19: new flash card words in a different order for each person (Joel: "Shuffle per person")

New words used to come in one fixed order for everyone. Now each browser gets its own random seed (`mh-order-seed`, kept in browser storage), so each person gets their own order, and it stays the same for them from day to day. Words with example sentences still come first, and conversation decks keep their own order. Saved progress is not affected. Script: `explore-mohican/flashcard-fixes/patch_shuffle_per_person.py` in the project files.

## 2026-12-19: flash card fixes (Joel: "Fix all four")

- **One card per dictionary entry.** Progress used to be kept by spelling, so entries that share a spelling (102 spellings, such as anohkwaaw "look so; see" and anohkwaaw "look at") shared one card: you learned one meaning and reviewed the other, and 105 entries never came up. Now each entry is its own card. The first entry of a spelling keeps the old key, so progress saved before this change (in the browser or in a progress file) stays with it; the others are keyed `spelling@N`, N being the entry number in its `#w-N` link. The all-words deck is now 2,534 cards (was 2,429). This also fixes the top "due for review" count, which counted both entries.
- **A missed word starts over**, as the help text says: a miss now puts the card back to the start, so Knew it brings it back tomorrow (it was 3 days, and Easy right after a miss counted the word as learned at once). The stats note now says "Missing it starts it over."
- **Wording for 1**: "1 word started", "1 card due today", "1 day studied" and so on.
- **Stat boxes on phones**: two across, with "words learned" full width in the first group, so no box sits alone on a row. On wider screens each group is one row.

Script: `explore-mohican/flashcard-fixes/patch_flashcard_fixes.py` in the project files. The Explore Mahican artifact copy was not changed.

## 2026-12-19: flash card stats, and whole-phrase dictionary words in Phrases

Joel asked for learner stats on the Flash cards page and for this site to be updated.

- **Your stats** (Flash cards, below the card): words learned out of the deck, cards due today and tomorrow, words studied, answers right vs missed (counts and percent), current and longest streak, days studied, cards today, and the 10 most-missed cards. "Learned" means the next review is a week or more away. A "N days in a row" counter shows in the top row from 2 days on. All kept in the browser. The progress file now holds a day-by-day log (`srs.days`) and a readable `stats` summary; older progress files still load.
- **Phrases**: when a dictionary entry's own meaning is the whole phrase (haawyaan = "Merry Christmas"), it shows first as a "Dictionary word" card, and "No exact match" is not shown.

Later the same day (Joel asked why "cards due tomorrow" said 0 after missing every card): cards not finished today now count for tomorrow too, plus tomorrow's new words. The tile reads "cards for tomorrow if you stop now: N to review + M new". "Cards due today" counts each card once.

Both were applied to this site's own `index.html` (keeping its Mohican wording, search setup and imprint), the same changes as Explore Mahican artifact version 1797669392-ded7. Scripts: `build/patches/flashcard_stats.py` in effrtlss/explore-mahican (direction labels then changed to "Mohican"), and the Phrases change is commit d6a8e09 there.

## 2026-12-16: ready for search engines

- Added llms.txt: a plain summary of the site for AI tools, in the same factual wording as About.

Joel asked for both sites to be set up so search engines can find them. Added:

- **Page info in `<head>`** (block marked `search-setup`): title "Explore Mohican · Mohican–English dictionary", a description, the canonical address `https://mohican.effrtlss.one/`, share-preview tags (Open Graph and X/Twitter) with `og-image.jpg`, and schema.org data (WebSite, the effrtlss organization, and the dictionary as a DefinedTermSet based on Shubinski's lexicon and Miles's dictionary). `<html lang="en">` added. The old `<title>` line at the top of `<body>` moved into `<head>`.
- **A `<noscript>` summary** right after `<body>`: what the site is, for search engines and browsers without JavaScript. People with JavaScript never see it.
- **Joel's purpose statement** as the first thing on the About page (`#guide-purpose`), "as written" (Joel, Dec 16): "Explore Mohican is a language preservation and presentation site. …"
- **Tab icon (favicon) set**: the effrtlss barcode mark in this site's teal (#0B6870; lighter #5DC0C3 in dark browser tabs), at Joel's request (Dec 16, "different color versions of the logos for each"; effrtlss classics uses red). Files: `favicon.ico` (16, 32, 48), `favicon.svg`, `favicon-32.png`, `favicon-48.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `site.webmanifest`.
- **`robots.txt`**, **`sitemap.xml`**, **`og-image.jpg`** (1200×630 share preview) and an IndexNow key file (`0bea…af6.txt`) for Bing and other engines.

Script: `patch_mohican.py` in the Mohican project folder (`explore-mohican/search-setup/`). It is safe to run again and re-applies all of the above after any re-sync from the artifact.

## 2026-12-16: Phrases page added

Joel said "Add it" to putting the Phrases page on this site. Added to `index.html`, from the Explore Mahican artifact (version 1797388446-42b8):

- **Phrases tab and view** ("How do I say…?"): finds the lexicon's own example sentences for an English or Mohican phrase, with related sentences under their own heading. No AI, nothing sent anywhere, nothing made up.
- **Related-words list** (5,508 English words, 325 irregular word forms, 45 sayings), built offline from WordNet, wordfreq and spaCy word vectors, stored in the page.
- **About section** "How the Phrases page was made" (`#guide-phrases`), linked from the Phrases page and back.

The site's own changes were kept (Mohican wording, effrtlss imprint and links); the new text uses "Mohican" too, and the lexicon's title keeps "Mahican". Build scripts and the build log are in the Mohican project folder (`explore-mohican/phrases-search/`) and in Joel's Drive (Mohican language project › Explore Mohican › Phrases search). To redo this after a re-sync: `build/merge_site.py`, then `build/patch_page.py`, `build/patch_about.py` and `build/site_wording.py`.

Same day, at Joel's request ("This section was not differentiated enough"): each kind of Phrases result now has its own card, with a colored edge, a label (Every word, Some of your words, Related words), a count and a title, and a key at the top that jumps to each card (`build/patch_groups.py`, run after `patch_about.py`).

Same day, Joel: Phrases should be "the first/home/default page", with the Dictionary second. Phrases is now the first tab and what the site opens on (an empty address or `#phrases`); the Dictionary moved to `#dictionary` (entries stay at `#w-N`). Every link and button that went back to the dictionary list now goes to `#dictionary`, and Back from an entry opened directly goes up to the dictionary list (`build/patch_home.py`, run after `patch_groups.py`).

Same day, Joel picked a bottom bar for phones. On screens up to 700px wide the top row of tabs is hidden and a bar fixed to the bottom shows Phrases, Dictionary, Learn, Flash cards and More, each with an icon and label, the current page highlighted. More opens a list: Talk, Mind Map, Voice Lab, About and effrtlss classics. Wider screens keep one row of every page under the title. "Practice" is now labelled "Flash cards", and its page opens with a big "Flash cards" heading and a one-line how-to. The text-size buttons sit beside the title whenever the top row is hidden (`build/patch_nav.py`, run after `patch_home.py`).

## 2026-12-15: name changed to Explore Mohican

Joel asked for the site's name to be "Explore Mohican". Three places in `index.html` changed from "Explore Mahican" to "Explore Mohican": the browser tab title (`<title>`), the main heading (`<h1>`), and the text of the "Explore Mohican ↗" link in the map. Nothing else changed: the word Mahican in the dictionary, the tagline ("Mahican–English") and the lexicon's own title were left as they are.

The Explore Mahican artifact on claude.ai was not renamed. When this copy is next updated from the artifact, make these three changes again (or rename the artifact first).

## 2026-12-15: brought up to date with the live Explore Mahican artifact

`index.html` and the new `ha/` folder (22 files: page scans of the 1795 Stockbridge Mahican catechism and their word boxes) were copied unchanged from the live Explore Mahican artifact. The audio files were already the same.

The new `index.html` now carries its own charset and viewport lines at the very top, so the separate phone-fix lines below are no longer needed and were not added again. Phones still get their own screen width.

## 2026-12-14: phone fix (viewport line)

**What was added:** four lines at the very top of `index.html`, before `<title>`:

```html
<!-- phone-fix (2026-12-14): makes phones use their own screen width. See CHANGES.md. To undo, delete from this line through "end phone-fix". -->
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<!-- end phone-fix -->
```

**Why:** inside claude.ai the artifact viewer supplies these lines itself, so the page never had them. On its own web address (GitHub Pages or effrtlss.one), a phone without the viewport line shows the desktop layout shrunk down instead of the page's own phone layout. The charset line makes sure Mahican letters always display correctly.

Nothing else in the page changed. `<!DOCTYPE html>` was left out on purpose, because it changes how browsers lay out the page and could alter the look.

**How to undo (either one):**
- Delete the four lines above from the top of `index.html`, or
- Revert the commit titled "Phone fix: add viewport and charset lines".

## Dec 15: Mohican wording in the interface
At Joel's request, interface text and prose now say "Mohican" (search boxes, buttons, the
"New to Mohican?" link, tagline, Learn headings and notes, mind map title and labels).
"Mahican" is kept only in dictionary data, Shubinski's own notes, his lexicon's title
("Mahican-English Lexicon") and cited source titles, plus code comments. Re-apply this
after any re-sync from the artifact.

## Dec 15: effrtlss mark
Added effrtlss-logo.png (Joel's red logo from Drive), a "from effrtlss" block at the end of
About this data, and a small footer ("A free project from effrtlss"), both linking to
effrtlss.one. CSS is the block marked "effrtlss imprint". Links use https://effrtlss.one/ (since Dec 16, when its certificate arrived)
until its HTTPS certificate is ready; switch them to https then. Re-apply after any re-sync.

## Dec 15: links to effrtlss classics
Added an "effrtlss classics ↗" item at the end of the main tabs and a second line under
"New to Mohican?" on the Dictionary home that opens the Native Voices page
(effrtlss.one/#mohican-history). Styled in ochre (CSS block "links to effrtlss classics").
http links for now; switch to https with the others once the certificate is ready.

## 16 Dec 2026: plain page names
- Learn is now "First words" and Talk is now "Conversations", in the top row, the phone bar and the More list, each with a big heading on its page like Flash cards.

## 16 Dec 2026: Saved words and Place names
- Saved words: "☆ Save word" on every entry (the old "Add to my flashcard deck" button, same storage key mh-mydeck, so earlier deck words carry over). New page #saved (top row "Saved", phone More list "Saved words"): list with Newest / A to Z, remove with Undo, "Practice as flash cards". Flash cards' "My words" deck is now "Saved words". Kept in the browser only; no accounts.
- Place names: new page #places (top row after Mind Map, phone More list). A Leaflet 1.9.4 map (cdnjs) with no tiles: outlines are Natural Earth (public domain) embedded in the page. Homeland pins and journey-west stops, each place card listing names only as the lexicon or a writer in Miles's Mohican Dictionary spells them, with the source; meanings only where the source gives one. Journey dates from the Stockbridge-Munsee Community "Brief History". Deep links: #place-<id>.
- Built with patch_saved_places.py (build log: Explore Mohican › Saved words and place names).

## 17 Dec 2026: About sections easier to find
- About page: the contents list at the top is now a card headed "On this page", numbered, two columns on wide screens and one on phones. Same eight sections and links.
- Phone More menu: About's eight sections are listed under About, each one tap away. The menu scrolls if it is taller than the screen. Tapping the section you are already on scrolls back to it; the open section is highlighted.
- Built with patch_about_nav.py (build log: /mnt/project-files/explore-mohican/about-nav/).

- 2027-01-01 · effrtlss ONE top bar (Joel): the page now opens with the same top bar as effrtlss ONE (barcode mark and "effrtlss ONE" linking home, and the Menu with Learn, Read, Listen, Goods, About), loaded from `https://effrtlss.one/topbar.css` and `topbar.js` so it stays in step with the rest of effrtlss ONE. It scrolls away; the sticky Explore Mohican header, the phone bottom bar and every feature below it are unchanged.
## 1 Jan 2027: spelling-tolerant search; Miles beside Shubinski
- Search forgives community spellings: oo, o and u count as one sound, and a final h (Koonamanθih ~ koonamanthe) is left out of the sound-alike key (`skel`). Nobody's spelling is changed.
- A phrase of several words that matches nothing as a whole (e.g. "tee koonamamthe") now looks up each word of 4+ letters and labels each result "for the word …".
- Result rows show the historical writers' spellings from Lion G. Miles's dictionary beside Shubinski's headword ("Miles: BEEY (Aupaumut), M'BY (Heckewelder) and 2 more"), confident links only.
- Same patch as the Explore Mahican artifact (version 1798769499-5e93); script kept in the explore-mahican repo at build/patch_community_spelling.py.
- Phrases tab (same day): a one-word Mahican search also finds sentences holding the word in another spelling (Koonamanthe → Koonamanθih? "How are you?"), shown as "the closest sentences", never "every word"; "The words one at a time" offers close spellings instead of "no entry in the lexicon". Script: explore-mahican build/patch_phrases_spelling.py.
