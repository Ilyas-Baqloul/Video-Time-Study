# Security Policy

## Supported Versions

Only the latest release published on `vts-tool.com` (currently `3.9`) receives security updates.

| Version | Supported |
| ------- | --------- |
| 3.9 (latest) | Yes |
| < 3.9 | No |

## Architecture & Data Handling

VTS-Tool is designed as a client-side browser application:

- **Local processing only:** Videos, time-study data, floor plans, and spreadsheet templates stay strictly on the user's device. No files or study data are uploaded to any server.
- **No accounts or tracking cookies:** The application has no backend database, user accounts, or advertising trackers.
- **Self-hosted libraries:** All third-party libraries (`pdf.js` 6.2.108, `mp4box.js`, HEVC decoder) are hosted directly with the application rather than loaded from external CDNs.
- **Network requests:** The downloadable offline copy makes zero external network requests. The online version (`vts-tool.com`) loads only a version-pinned, SRI-verified (`sha384`) anonymous visit counter (GoatCounter) that receives no study data.
- **Local data purge:** Users on shared workstations can erase all locally stored data (`localStorage` keys `vts-*` and `IndexedDB` databases `vts-video`, `vts-plans`, `vts-templates`) in one click via the **Clear all** button in the menu.

## Reporting a Vulnerability

Please do not open a public GitHub issue for security vulnerabilities.

Instead, report it privately via:
- The **Security** tab of this repository (**Report a vulnerability**), or
- The contact address listed on `vts-tool.com`.

Please include a short description, steps to reproduce, and your browser version. Confirmed issues are acknowledged within 48 hours and patched as quickly as possible.
