# Privacy Policy — Calendar Bulk Ops

**Last updated:** May 9, 2026

## Overview

Calendar Bulk Ops is a Chrome extension that enables bulk operations on Google Calendar events. This policy explains how we handle your data.

## Data Collection

**We do not collect, store, or transmit any of your personal data.**

Calendar Bulk Ops operates entirely within your browser. There are no external servers, analytics, or tracking mechanisms.

## Data Access

The extension accesses the following data solely to provide its functionality:

| Data | Purpose | Storage |
|------|---------|---------|
| Google Calendar events | Display, select, delete, copy, move events | Not stored; accessed in real-time via Google API |
| Google account identity | Authenticate API requests | Managed by Chrome's identity API; not stored by extension |
| User preferences | Remember selected calendars, UI state | Stored locally in your browser via Chrome storage API |
| Audit logs | Record of bulk operations performed | Stored locally; optionally exported to your Google Drive |

## Third-Party Services

Calendar Bulk Ops uses Google APIs to interact with your calendar:

- **Google Calendar API** — Read and modify calendar events
- **Google Sheets API** — Export audit logs (only when you request it)
- **Google Drive API** — Create audit log files in your Drive (only when you request it)

All API access uses OAuth2 authentication through your Google account. The extension only accesses data you explicitly authorize.

## Data Sharing

We do not share, sell, or transmit your data to any third parties. Your calendar data is accessed directly from Google's servers to your browser. We have no servers and no ability to see your data.

## Data Storage

All data stored by this extension remains on your local device:

- **Chrome Storage API** — User preferences and temporary worklist state
- **IndexedDB** — Audit log cache (cleared periodically)

You can clear all extension data by removing the extension from Chrome.

## Permissions Explained

| Permission | Why It's Needed |
|------------|-----------------|
| `identity` | Authenticate with your Google account |
| `sidePanel` | Display the extension's user interface |
| `storage` | Save your preferences locally |
| `scripting` | Enable event selection on Google Calendar pages |
| `calendar.google.com` | Interact with the Google Calendar webpage |
| `googleapis.com` | Make Google API calls for calendar operations |

## Children's Privacy

This extension is not directed at children under 13 and does not knowingly collect data from children.

## Changes to This Policy

If we update this privacy policy, we will revise the "Last updated" date above. Continued use of the extension after changes constitutes acceptance of the updated policy.

## Contact

For questions about this privacy policy or the extension, please open an issue at:

https://github.com/cnguan2/gcal_bulkchange/issues

---

*Calendar Bulk Ops is not affiliated with Google. Google Calendar is a trademark of Google LLC.*
