# app-support

Public support site, privacy policies and contact forms for a small set of iPhone apps.

- The site is built by GitHub Pages (Jekyll) from the root of the `main` branch and published at <https://soc221b.github.io/app-support/>.
- Each app has a support page and a privacy policy in its own folder (`taperdown/`, `hours/`).
- Users contact support by opening an issue with the app's issue form (`.github/ISSUE_TEMPLATE/`). Issues are public, so they must not contain personal information.
- `_layouts/default.html` is the Primer theme layout without its third-party script, so the pages load nothing from other sites.
