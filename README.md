Tokyo Linux Users Group Website
===============================

This repository contains the source for [tlug.jp], a static site built with
[Hugo].

Development
-----------

Install [Hugo] (extended edition, see `HUGO_VERSION` in [`netlify.toml`] for
the version used in production), then:

    hugo server        # local preview at http://localhost:1313/
    hugo               # production build into public/

Layout:

- `content/en/`, `content/ja/`: page content (Markdown). The site is
  multilingual; add a file at the same path under `content/ja/` to translate
  a page.
- `data/locations.yaml`: the venue registry for meeting pages.
- `data/links.yaml`: community/social links (footer icons and homepage
  buttons; icons live in `assets/icons/`, from [Simple Icons]).
- `data/sponsors.yaml`: sponsors; those with `active: true` are shown on
  the homepage and `/sponsors/`. Logos live in `static/images/sponsors/`
  (see the notes in the file about dark-mode legibility).
- `layouts/`: hand-written templates, no theme.
- `assets/css/style.css`: the stylesheet.
- `i18n/`: translated UI strings.
- `static/`: files copied verbatim (images, etc.).

Meetings
--------

Meeting pages live in `content/en/meetings/`, one page bundle per meeting,
named `YYYY-MM-DD-slug/index.md` (e.g.
`2026-09-05-technical-meeting/index.md`). Images belonging to a meeting go
in the same directory. The `date` in the frontmatter is the **event**
date/time; meetings with a future date are automatically listed under
"Upcoming Events" on the homepage (this is why `buildFuture = true` is set
in `hugo.toml`).

Frontmatter parameters:

    ---
    title: Technical Meeting        # or Nomikai, Software Freedom Day, ...
    date: 2026-07-11T13:00:00+09:00 # event start
    params:
      endDate: 2026-07-11T16:00:00+09:00  # event end (optional); drives the
                                    # displayed time range and the calendar
                                    # feed. Omit for open-ended ("19:00–").
      time: "Doors 12:30"           # optional display override for odd cases
      location: axsh                # key into data/locations.yaml
      virtual: https://...          # optional video call link for remote attendees
      meetingType: technical        # or nomikai, booth; only `technical`
                                    # gets the CFP and auction sections
      registration: https://...    # connpass event (optional)
      registrationName: Connpass   # optional label override; auto-detected
                                   # from the URL otherwise
      cfp: false                    # optional; see below
      auction: false                # optional; see below
      canceled: true                # optional; see below
      sponsors:                     # optional; renders a Thanks section,
        - axsh                      # one line per key into data/sponsors.yaml
      image: konqi-30.png           # optional featured image: a file in the
                                    # bundle directory (falls back to the
                                    # bundle's first image). Shown as a
                                    # banner, homepage-card thumbnail, and
                                    # link preview (Open Graph).
      imageAlt: Konqi the dragon    # alt text for the featured image
      imageCredit: "[KDE](https://kde.org/), CC BY-SA 4.0"  # optional caption
      schedule:                     # optional; renders the schedule table
        - time: "13:00"             # optional (blank = continuation row)
          title: Opening
        - title: My Great Talk
          presenter: Jane Doe       # presence of a presenter = it's a talk
          canceled: true            # optional; strikes out this entry
          abstract: >-              # optional, collapsible
            One-paragraph description.
          slides: https://...       # optional, add after the meeting
          video: https://...        # optional, add after the meeting
        - time: "16:30"
          title: Afterparty
          note: Bar Name            # shown in the presenter column
    ---

Automatic behavior on meeting pages:

- **Schedule** renders from `schedule` above the body. To position it
  manually within prose, place the `{{< schedule >}}` shortcode in the
  body instead. While no entry has a `video`, a "recordings will be
  available" note is shown; adding video links removes it.
- **Call for Presenters** notice is shown on future technical meetings
  (never on past ones or nomikai). Set `cfp: false` to turn it off for a
  meeting whose program is already full.
- **Auction** section is shown on future technical meetings; disable with
  `auction: false` (e.g. joint events).
- **Thanks** section renders one "This meeting is supported by …" line per
  entry in `sponsors`. Hand-write the section in the body instead for
  one-off wording.
- **Canceled meetings**: set `canceled: true` at the top level of the
  meeting's params to strike out its title everywhere (homepage card,
  archive, the page itself), add a "Canceled" badge, suppress the CFP and
  auction sections, and mark the JSON-LD event as cancelled. A `canceled:
  true` on an individual schedule entry strikes out just that row.
- Each meeting page also emits schema.org Event JSON-LD for search engines.
- Meetings without a featured image fall back to a placeholder on the
  homepage cards, chosen by `meetingType`
  (`assets/images/placeholders/<type>.png`, drawn as SVG and rasterized;
  the sources are kept alongside the PNGs). Add a new type by dropping in a
  matching PNG.
- For link previews, meetings without a featured image get an Open Graph
  card generated at build time (`layouts/_partials/og-card.html`): the
  logo, event title, date, and venue drawn onto
  `assets/images/og/base.png`. The bundled font is subset to Latin, so
  titles with non-Latin characters fall back to the static
  `static/images/og-default.png`.
- `/talks/` is generated from the same `schedule` data: every non-canceled
  entry with a `presenter` is listed automatically, with its slides/video
  links. Adding a talk to a meeting page is all it takes.
- An iCalendar feed of all future meetings plus the past 12 months is
  generated at `/calendar.ics` (subscribe via
  `webcal://tlug.jp/calendar.ics`), and each meeting page gets its own
  single-event `calendar.ics` linked from its meta block. Canceled meetings
  are marked `STATUS:CANCELLED`; `endDate` sets the event end (default:
  start + 3 hours).

### Mailing list drafts

Announcement and Call for Presenters emails are generated from a meeting's
frontmatter as plain text. A meeting opts in by restating its `outputs`
(the section cascade sets `html` and `calendar`, so list those too):

    outputs:
      - html
      - calendar
      - announcement
      - cfp

That publishes `/meetings/<slug>/announcement.txt` and `cfp.txt`. Line one
is the `Subject:`, then a blank line, then the body wrapped to 72 columns.
URLs sit on their own lines.

The CFP lists talks already on the schedule, so re-sending it after a talk
is accepted needs no editing. Templates are in `layouts/meetings/`.

Venues are defined once in [`data/locations.yaml`] (name, address, map
links, website) and referenced by key. For a one-off venue, skip the
registry and inline the details instead:

      location: |-                  # first line = venue name
        Some Event Space
        1-2-3 Somewhere
        Chiyoda-ku, Tokyo
      locationApple: https://...    # optional map/venue links
      locationGoogle: https://...
      venue: https://...

To announce a new meeting, copy the most recent similar meeting page, update
the frontmatter and body, and push. No other changes are needed.

### The historical archive

Meetings from 1994 to 2026 were migrated from the old MediaWiki site on the
`master` branch, and later enriched from the public mailing list archives.
That was a one-off migration run with local tooling that is deliberately not
kept in this repository; day-to-day editing is done directly on the Markdown
files.

Notes on the imported pages:

- `dateApprox: true` marks meetings where only the month is recorded, so
  they render as "September 1994" rather than inventing a day. Those pages
  do not emit Event JSON-LD.
- `meetingType: meeting` is used for pre-2000 meetings, which predate the
  technical/nomikai split.
- Personal phone numbers, email addresses and "Contact Info" sections were
  deliberately dropped during the import; venue landlines were kept.
- Pages that contained nothing but a category tag were not imported.

Deployment
----------

The site is deployed by [Netlify] from the `main` branch: every push to
`main` triggers `hugo --gc --minify` (see [`netlify.toml`]). Redirects from
old `/wiki/*` URLs are also configured there.


[Hugo]: https://gohugo.io/
[Netlify]: https://www.netlify.com/
[Simple Icons]: https://simpleicons.org/
[tlug.jp]: https://tlug.jp/
[`data/locations.yaml`]: ./data/locations.yaml
[`netlify.toml`]: ./netlify.toml
