# Security Policy

## Supported Versions

Only the latest version published on `vts-tool.com` receives security updates. When a new version is online, the site shows a small bar that offers to reload (it never reloads by itself). An offline copy is not updated: download a new one from the menu (Offline copy).

| Version | Supported |
| ------- | --------- |
| Latest version on vts-tool.com | Yes |
| Older offline copies | No (download a new copy) |

## Architecture & Data Handling

VTS-Tool (Video Time Study) runs entirely in the browser. The full description for IT departments, with a one-page PDF sheet to attach to an approval request: https://vts-tool.com/security/

- **Local processing only:** Videos, time studies, floor plans (picture, PDF, DXF) and Excel templates are opened from the disk and processed in the browser. Nothing is uploaded: there is no backend server, no database and no API.
- **No accounts, no cookies:** The application has no user accounts and sets no cookie, advertising or other.
- **Self-hosted libraries:** The third-party libraries (`pdf.js` 6.2.108, `mp4box.js` 0.5.4, `hevc.js` 1.7.0) are hosted with the application in `vendor/`, at fixed versions, rather than loaded from a CDN.
- **Network requests:** The downloadable offline copy (one HTML file) makes no network request at all. The online version (`vts-tool.com`) loads the files of the tool and one visit counter, GoatCounter (`count.v5.js`, pinned with a `sha384` Subresource Integrity hash), which receives no study data. Now and then it also reads `vts-tool.com/version.txt` (a few bytes, nothing sent) to tell the user when a new version is online.
- **Local data purge:** On a shared computer, **Erase everything** in the menu deletes in one click all that the tool keeps in the browser: the `localStorage` keys `vts-*` and the `IndexedDB` databases `vts-video`, `vts-plans` and `vts-templates`.

## Reporting a Vulnerability

Please do not open a public GitHub issue for security vulnerabilities.

Instead, report it privately via:
- The **Security** tab of this repository (**Report a vulnerability**), or
- contact@vts-tool.com.

Please include a short description, steps to reproduce, and your browser version. Confirmed issues are acknowledged within 48 hours and patched as quickly as possible.
