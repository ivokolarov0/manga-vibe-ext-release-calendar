# Release calendar for MangaVibe

A [MangaVibe](https://github.com/ivokolarov0/manga-vibe) plugin that shows the upcoming chapters of the series
you read, and the ones out lately that your library doesn't have yet.

![The Releases page](release_calendar/shots/releases.webp)

- **Coming up**, by day, as a list or a month, with a row on Home.
- **Out lately**, marked *not in your library* for what comes after the last chapter or volume you have.
- For the series you follow, your favorites, or all of them.

**The dates are estimates.** No site gives future dates for manga, so the next chapter is worked out from how
often they came out lately on MangaUpdates. Only series matched there, and not finished or cancelled, are
listed. MangaUpdates is asked in the background, about once a day for a series someone follows and once a week
for the others; **Check for releases now**, on its page in **Settings → Plugins**, asks sooner.

## Install

It was part of MangaVibe before. **If you had it on, MangaVibe installs it by itself when it updates**, with
your settings and data.

Otherwise, in MangaVibe: **Settings → Plugins → Get more → Release calendar → Install**. Or by hand: copy the
`release_calendar/` folder from the newest release's source zip into the `plugins` folder of your data folder, then
**Settings → Plugins → Reload plugins**.

A MangaVibe that still has it built in doesn't need this one.

**Updating:** MangaVibe offers a new version in **Settings → Plugins** when one is released.

**To publish a version:** raise `version` in `release_calendar/__init__.py`, push it, then create a release tagged
`v<version>` (e.g. `gh release create v1.1.0 --generate-notes`).

## Tests

With a MangaVibe checkout next to this repo (`../manga-vibe`, or set `MANGAVIBE_DIR`):

    ..\manga-vibe\.venv\Scripts\python -m pytest        (Windows)
    ../manga-vibe/.venv/bin/python -m pytest              (Linux/macOS)

## Licence

MIT.
