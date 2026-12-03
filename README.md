# National Shark Conservation Forum website

A simple static website for the National Shark Conservation Forum (NSCF), built with
[Jekyll](https://jekyllrb.com/) and hosted on GitHub Pages.

Every push to `main` is built and deployed automatically by
`.github/workflows/deploy.yml`. The site is also rebuilt daily so that past events drop
off the "Upcoming meetings & events" list on the home page.

## Site structure

| File | Page |
| --- | --- |
| `index.html` | Home: upcoming events, latest announcements |
| `about.md` | About the Forum (background, objectives, Terms of Reference summary) |
| `announcements.html` | List of all announcements |
| `meetings.md` | History of Forum meetings |
| `resources.md` | Policy documents and links |
| `_posts/` | Announcements (one Markdown file each) |
| `assets/docs/` | PDFs or other documents to share |
| `_config.yml` | Site title, description and contact email |

## Adding an announcement

Create a new file in `_posts/` named `YYYY-MM-DD-short-title.md` (the date is the posting
date). You can do this directly on GitHub: open the `_posts` folder, click
**Add file → Create new file**, then commit to `main`. The site updates within a few minutes.

### A general news item

```markdown
---
title: Call for comment on the draft Shark Biodiversity Management Plan
category_label: Consultation
summary: One-sentence summary shown in the announcement list.
---
Body text in Markdown. Links look like [this](https://example.org).
```

### A meeting or event

Add `event_date` (and optionally `event_time` and `location`). Events dated today or later
appear in "Upcoming meetings & events" on the home page, with the details shown on the post.

```markdown
---
title: Core working group quarterly check-in
category_label: Meeting
event_date: 2027-03-12
event_time: 10h00 – 11h30 (SAST)
location: Online (link sent to members by email)
summary: Quarterly online meeting to review progress on NPOA mapping.
---
Agenda and details here.
```

## Sharing documents

Put the file in `assets/docs/` (e.g. `assets/docs/2025-agenda.pdf`) and link to it from a
page or post:

```markdown
[2025 agenda (PDF)]({{ '/assets/docs/2025-agenda.pdf' | relative_url }})
```

Anything in this repository is public. Do not add contact lists, attendance registers or
other personal information.

## Previewing locally (optional)

Requires Ruby. From this folder:

```bash
gem install bundler github-pages && jekyll serve
```

Then open http://localhost:4000.
