# Blazie Grade Report

An unofficial, student-made web app that turns Benilde course grades into a written academic report: standing, grade distribution, risk flags, scenarios, and honors projections.

It is not affiliated with or endorsed by De La Salle–College of Saint Benilde. Results are estimates only.

## Status

The public site is closed. `main` holds a coming-soon page and the full app is on the `app` branch. To reopen, copy `index.html` from `app` to `main`: `git checkout app -- index.html README.md`.

## Run it

On the `app` branch, open `index.html` in a browser. There is no build step and no dependency. GitHub Pages serves `index.html` from the root of `main`.

## Settings

The settings sit at the top of the script in `index.html`.

| Setting | Purpose |
| --- | --- |
| `FEEDBACK_ENDPOINT` | URL that accepts a JSON POST of the feedback fields. While empty, the feedback window says the form is under construction and shows the email address. |
| `FEEDBACK_EMAIL` | Public address for feedback by email. |
| `SCALE` | Grade scale. |
| `RULES` | Dean's Lister and Latin Honors cutoffs, and the assumed probation and dismissal cutoffs. |

## Rules that need checking

- The probation and dismissal cutoffs are assumptions. No published Benilde thresholds were found.
- The app uses "1st Honors" and "2nd Honors" for graduation honors. The 2019-2022 undergraduate handbook uses those names for Dean's List tiers (3.500 and 3.000).

## Credits

The Blazie figure is an original simplified drawing, not the college's official artwork. The embedded Inter font is licensed under the [SIL Open Font License 1.1](https://openfontlicense.org).
