# box-scripts-site

Static site for **Daniel box scripts**, a private, single-user Google OAuth app that Daniel Clark's own automation scripts use to read his Gmail and add events to his Google Calendar. The site provides the homepage, privacy policy, and terms pages for that app.

The site is published with GitHub Pages at <https://frdminc.github.io/box-scripts-site/>.

## Contents

| File | Contents |
| --- | --- |
| `index.html` | Homepage: what the app is and who uses it, with links to the other pages |
| `privacy.html` | Privacy policy: read-only Gmail access and Calendar events for the owner's own account only; tokens stay on the owner's private machine; no sharing or sale of data; contact address |
| `terms.html` | Terms: a personal tool for its owner only, with no service offered to others |
| `.github/workflows/gitleaks.yml` | Secret scanning with Gitleaks |

The pages are plain HTML with no build step. Open `index.html` in a browser to view them locally.

## License

No license file is included in this repository.
