# How an issue is made

Two issues a day, in the same repo.

| slot | what it is |
| --- | --- |
| **9 am** | a standalone story — any genre, complete in one sitting, no series, no continuation |
| **9 pm** | the next chapter of **Milo's Adventures** — the serial. Reads the chapter before it and `serial/bible.md`, continues the story, ends on a hook |

## The story

- **Length:** a short, comfortable read — about 1,200 to 1,800 words (6 to 10 minutes). Not longer.
- **Voice:** plain, natural, unhurried. Casual dialogue that sounds like people talking, punctuation
  used properly. No stacked similes, no repeated sentence shapes, no roundabout phrasing.
- **Plain words.** No jargon in the prose. Any word a reader might not know goes in a glossary at the
  bottom of the page, textbook style: the word, then one plain sentence.
- **9 pm serial only:** open with a one-line "last time" recap so a new reader can join; close with a
  hook that makes the next chapter obvious to write from this chapter alone; append new facts to
  `serial/bible.md`.
- **9 am standalone:** a beginning, a middle and an end. Anything goes — quiet, funny, strange, tech,
  a town, a machine, a person. Never a clone of a story already in `stories.json`.

## The page

- One file at `stories/<YYYY-MM-DD>-<morning|night>/index.html`.
- Its own look, in the magazine's hand: serif type from Google Fonts (Fraunces, Lora, or a family that
  fits), a masthead linking back to `../../`, a title, a byline with the date and reading time,
  the story, the glossary, a link back to the magazine.
- 9 am issues are light; 9 pm issues are dark. Both readable on a phone.
- No external requests except Google Fonts.

## The index

`index.html` reads `stories.json` — never edit the index by hand to add an issue. Append to
`stories.json` instead:

```json
{"title": "…", "slot": "morning|night", "kind": "standalone|serial", "chapter": 1,
 "blurb": "one sentence", "date": "YYYY-MM-DD", "minutes": 16, "file": "stories/…/index.html"}
```

## Verify, then ship

Headless Chromium at 1280 px and 390 px: zero console errors, the story text is there, the glossary
renders, the back link works, the index shows the new card.
Commit, push to `main`, wait for the Pages build, open both pages and confirm.
