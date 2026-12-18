# Unai Gómez-Hernández’s academic website

Personal academic website: https://unaigomezhernandez.github.io

Minimal Jekyll site, based on the Kiko theme and Titipat Achakulvisut’s personal website. Existing colours, fonts, page URLs, and contact details are retained.

## Local preview and validation

Use Ruby 3.1+ and Bundler:

```sh
bundle install
bundle exec jekyll build --strict_front_matter
python3 scripts/check_site.py
bundle exec jekyll serve
```

Open http://127.0.0.1:4000. Check navigation, keyboard focus, zoom, and layout at mobile and desktop widths. The dependency manifest targets the Jekyll 3.x build used by GitHub Pages; no additional Pages plugin is required. Do not deploy or merge a profile update until its owner approves it.

## Content maintenance

- Home contains the profile, research interests and methods, professional experience, education, and languages. Public navigation is limited to Home, Publications, and Contact.
- The December 2026 CV is available as `CV_December_2026.pdf`. Its justified introductory profile draws on the owner's roles, PhD, and methods; the copy uses Oxford commas. The owner requested removal of AI governance from the CV introduction and Commission role bullet, as well as removal of the defence, supervisors, methods, and scholarship bullets beneath the joint PhD. The Spanish Diplomatic Academy entry moved from Education to Selected Trainings and the conference list was set more compactly so the CV remains three pages. The homepage uses the current role title, Visiting Professor and Researcher at KU Leuven, and says explicitly that Unai works for the European Commission.
- Publications retain the owner’s two categories and now include 28 entries. The December 2026 ECPR and CEIAS articles were checked against their publisher pages. The Daktilo1984 page names Asuman Kübra Baş as coauthor. The Modern Tyrant review is recorded as published on 25 October 2026, as confirmed by the owner.
- The Global Policy title, volume, supplement, and page range follow the [publisher’s citation](https://onlinelibrary.wiley.com/doi/10.1111/1758-5899.13414). The SICSS blog entry’s publication year is 2025 (the event was in 2024), supported by the [University of Edinburgh’s notice](https://www.cdcs.ed.ac.uk/all/news/2025-03/trip-barcelona-summer-institute-computational-social-sciences).
- `_posts` contains inherited theme demonstration content about a different person. It is excluded from the site and feed, but retained in Git. Those old demo URLs will return the existing 404 page after an approved deployment.
- The footer disclaimer is maintained in the shared default layout.
