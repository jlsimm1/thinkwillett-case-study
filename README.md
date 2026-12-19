# ThinkWillett

**Case study.** Book reviews organized by profession: open any book and see how engineers, teachers, nurses and others rated, reviewed and summarized it. Live at [thinkwillett.com](https://thinkwillett.com), with members who signed up themselves. The code is private.

## What is built

- Book data from the Open Library API, with covers served from the site's own copy.
- One entry per member per book (a rating, a review, a summary, or any of them), tagged with the member's profession.
- Ratings by profession, profession pages, comments, reports and moderation.
- Clearly labelled example accounts that are never counted in ratings.
- Articles with an RSS feed, and editor's notes.
- A Goodreads import.
- An installable app (PWA) with an offline page.
- Search-engine work: structured data, a sitemap, and IndexNow.

## How it is run

- Every deploy first runs an end-to-end test of member accounts against a real database.
- Nightly encrypted off-site backups, with a written restore procedure.

## Built with

PHP, MySQL, GitHub Actions. Built with Claude Code.

---

More of my work: [github.com/jlsimm1](https://github.com/jlsimm1)
