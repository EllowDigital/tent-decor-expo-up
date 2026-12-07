<div align="center">

# Tent Decor Expo UP

**Event information & visitor experience**

The web experience for Tent Decor Expo UP and the 4th Mahadhiveshan, associated with the 2026 Kanpur edition.

![React](https://img.shields.io/badge/React-2563EB?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square)
![TanStack Start](https://img.shields.io/badge/TanStack%20Start-475569?style=flat-square)
![Vite](https://img.shields.io/badge/Vite-0D9488?style=flat-square)
![Netlify](https://img.shields.io/badge/Netlify-64748B?style=flat-square)

[Overview](#overview) · [Quick start](#quick-start) · [Configuration](#configuration) · [Deployment](#deployment)

</div>

---

## Overview

- Event information, promotional pages and approved event media
- Responsive visitor experience and calls to action
- SEO, social-sharing metadata and asset generation/verification

This is the event website, not the event registration database or portable EventHub application.

## Quick start

**Requirements:** Node.js · npm compatible with the lockfile.

```bash
git clone https://github.com/EllowDigital/tent-decor-expo-up.git
cd tent-decor-expo-up
git switch dev
npm ci
npm run dev
```

Open the local development URL printed in the terminal.

## Developer commands

| Command | Purpose |
| :--- | :--- |
| `npm run build` | Build for production |
| `npm run verify:assets` | Verify assets |
| `npm run lint` | Lint source |

See [package.json](package.json) for all scripts and dependencies. Work on `dev` and open a pull request into `main`.

## Configuration

Do not commit attendee lists, registration exports, private contacts or service credentials. Publish only approved sponsor, exhibitor, attendee and partner content; review analytics and forms when changing data collection.

## Deployment

Verify Netlify integration, build/output, domain, redirects and environment settings. Prebuild/postbuild hooks generate or verify assets; review `scripts/` before changing them. The advertised 2026 dates have passed; do not describe the event as upcoming without a confirmed new edition.

## Contributing & license

Keep changes focused and include validation results. Follow [Contributing](CONTRIBUTING.md) and [Security](SECURITY.md); report vulnerabilities privately rather than exposing credentials or personal data.

See [LICENSE](LICENSE). Project-specific code, branding, copy and assets are not granted for open-source reuse unless expressly authorized by the rights holder. Third-party dependencies retain their own licenses.

---

<div align="center">
<sub>Developed by <a href="https://github.com/EllowDigital">EllowDigital</a> · <a href="https://github.com/EllowDigital/tent-decor-expo-up/issues">Project issues</a></sub>
</div>
