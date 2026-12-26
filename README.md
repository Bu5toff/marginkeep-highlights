# MarginKeep

Import and sync highlights from Kindle, Kobo, Apple Books, PDF, Readwise, Pocket, and Instapaper into clean, local Markdown notes — with zero cloud subscriptions, zero telemetry, and zero external network calls.

Works on both **Desktop and Mobile**.

## Free vs. Pro (Optional payment disclosure)

MarginKeep is a **Free + Optional payment** plugin:

- **Free (forever, no license key required):**
  - Local Kindle `My Clippings.txt` importer supporting 10+ languages (English, Spanish, German, French, Portuguese, Italian, Dutch, Japanese, Korean, Polish)
  - Non-destructive Markdown sync with YAML frontmatter and stable per-highlight IDs (never duplicates highlights and never overwrites your personal notes)
  - Customizable Markdown highlight template
  - Full-text highlight search modal across all imported books
- **MarginKeep Pro ($14 one-time license key via Payhip — optional):**
  - Get a Pro key (optional): [MarginKeep Pro on Payhip](https://payhip.com/b/7TPwC)
  - Local **Kobo** `KoboReader.sqlite` database importer
  - Local **Apple Books** `AEAnnotation` SQLite, Markdown, CSV, and plain-text importer
  - Local **PDF** highlight and annotation extractor
  - One-click **Readwise CSV & JSON exit migrator** (bring your entire Readwise library into your vault locally)
  - **Pocket** HTML & **Instapaper** CSV/HTML importer + generic CSV importer
  - **Daily Highlight Spaced-Review** engine (SM-2-inspired local resurfacing with Keep, Favorite, Snooze 7d/30d, Discard, Tag, and Daily Note callout insertion)
  - One-click **Thematic Digest** Markdown note export

Your Pro license key (`MK27-XXXX-XXXX-XXXX-XXXX`) is verified **100% offline** inside the plugin. MarginKeep never phones home, never requires an account, and sends zero telemetry.

## Privacy and network disclosure

- **Zero network requests:** MarginKeep makes no background or runtime network calls. The only external link is an optional Payhip link in settings if you choose to purchase a Pro key.
- **Zero telemetry:** No analytics, crash reporting, or usage tracking of any kind.
- **Local files only:** Export files you choose in the Import hub are parsed locally in memory and written as standard Markdown notes in your vault.

## How to use

1. Click the **MarginKeep** book icon in the left ribbon, or run **MarginKeep: Import highlights** from the command palette.
2. Select your source (Kindle is free out of the box; Pro unlocks Kobo, Apple Books, PDF, Readwise, Pocket, Instapaper, and CSV).
3. Drag and drop your export file into the import window.
4. MarginKeep writes one Markdown note per book into your configured highlights folder (default: `MarginKeep Highlights`).
5. Re-import updated files anytime — existing highlights are skipped automatically, and your own notes above or below the sync markers stay untouched.

## Commands

- **Import highlights** — Open the local import hub.
- **Search highlights** — Search across all synced highlights and jump straight to the book note.
- **Open daily review** (Pro) — Review due highlights with spaced resurfacing.
- **Insert daily review into active note** (Pro) — Insert today's review callout block into your current note or Daily Note.
- **Export thematic digest** (Pro) — Generate a curated Markdown digest note from any search query or tag.

## License

MIT License. See [LICENSE](./LICENSE).

## Disclaimer

MarginKeep is provided for informational and personal productivity purposes only. It does not provide financial, legal, or tax advice; consult a qualified professional for such matters. No guarantees of specific outcomes are made. MarginKeep is an independent tool and is not affiliated with, endorsed by, or sponsored by Amazon Kindle, Rakuten Kobo, Apple Books, Readwise, Pocket, Instapaper, or Obsidian.
