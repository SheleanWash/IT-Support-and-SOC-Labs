# Lab 1 — Investigating a Windows Secure Boot Update Error

I used Windows Event Viewer to investigate a Secure Boot update error and check whether it had happened before.

## What I did
1. Opened Event Viewer and selected Windows Logs → System.
2. Found a TPM-WMI error logged on December 12, 2026, at 10:45:07 PM. The message said Windows failed to update SBAT and reported error code `0x800700c1`.
3. Filtered the System log by Event ID `1796`. The filter returned 398 entries.
4. Opened the March 2 entry and compared its details with the December 12 entry.

## What I found

| Date and time (local) | Source | Event ID | Update type | HResult |
|---|---|---|---|---|
| March 2, 2026, 4:23:05 PM | TPM-WMI | 1796 | SBAT | -1878589247 |
| December 12, 2026, 10:45:07 PM | TPM-WMI | 1796 | SBAT | -1878589247 |

The two entries I inspected showed the same update type and error code more than nine months apart. The count of 398 applies to the event ID. I verified the detailed error in two entries. The root cause remains unknown.
