# Milo's Magazine

A story at nine in the morning, an adventure at nine at night.

**Read it:** https://obsidianepoxy.github.io/milos-magazine/

- **9 am — the morning banger.** One standalone story, complete in a sitting.
- **9 pm — Milo's Adventures.** The serial. Milo, a small black cat in a yellow tie, runs a newsstand
  at the top of Marrow Hill. Every evening a parcel arrives with no stamps on it.

Every page ends with a glossary — the words a reader might not know, defined in one plain line, like
a textbook at the back of a chapter.

## The files

```
index.html            the magazine front page — Milo, the sky, the search, the two shelves
stories.json          every issue, newest last
stories/<date>-<slot>/index.html    one issue: masthead, story, glossary, back link
serial/bible.md       the story bible — who is who, what happened, the rules of the world
SPEC.md               how an issue is written and shipped
```

## Adding an issue

Write the page, append to `stories.json`, push. The index reads the JSON, so the card appears on its own.

MIT.
