# dr-sk-issar.github.io

Website of Dr. Sanjeev Kumar Issar, consultant gastroenterologist, Durg. Built with [Hugo](https://gohugo.io) and published by GitHub Actions on every push to `main`.

**This repository is public.** Anyone can read every file in it, including drafts, original photos and older versions. Never upload anything that could identify a patient, even in a draft.

## Add a case

1. On GitHub, open `archetypes/cases/index.md` and copy its contents.
2. Choose **Add file → Create new file** and name it `content/cases/short-case-name/index.md`.
3. Paste, then replace the line `date: {{ ... }}` with a real date such as `date: 2027-01-15`. Fill in the rest.
4. Photos go in the same folder (**Add file → Upload files**). Crop out names, hospital numbers and dates first.
5. Set `consent_obtained: true` and `identity_removed: true` once both are done, and `draft: false`. Commit.

The site stops publishing, and the live site stays as it was, if either of those two lines is `false`, a photo is missing, or a photo in the text has no description. The **Actions** tab shows the reason.

## Add a conference

Create `content/conferences/2027-01-meeting-name/index.md` from `archetypes/conferences/index.md`. A photo in the same folder is optional.

## Add an award

Create `content/awards/2027-award-name.md` from `archetypes/awards.md`.

## Change phone numbers, OPD hours or career details

Edit `data/practice.yaml` or `data/career.yaml`. If the Durg hours or address change, also update `layouts/_partials/schema.html`, which search engines read.

## Work on it locally

```sh
hugo new cases/short-case-name   # or conferences/..., or awards/name.md
hugo server -D                   # preview with drafts at http://localhost:1313
```

Headings use [Anek](https://github.com/EkType/Anek) under the SIL Open Font License (`static/fonts/OFL.txt`).
