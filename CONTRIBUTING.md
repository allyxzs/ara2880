# Contributing to ARA 2880 · Historian · Legends

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first**: `index.html` must work offline in a browser, with no account, tracking, or required network calls. User notes stay on the device.
- **Evidence before legend**: label fact, inference, oral tradition, and embellishment separately; cite sources with title and date.
- **i18n parity**: every user-visible string and document section exists in English, Portuguese, and Spanish with the same meaning, dates, and uncertainty markers.

## Before you submit
1. Open `index.html` locally and check all three languages.
2. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

3. If you add a file, update the READMEs (EN/PT/ES), `docs/guide.md`, and `CHANGELOG.md` together.
4. Keep commits small and specific, with a clear imperative message.

## Content guidance
Preserve original spellings of names and places, note variant retellings, respect protected heritage sites, and never present a legend as digging or trespassing instructions.
