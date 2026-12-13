# Lab 04 – Checking File Integrity with PowerShell

I tested whether changing one word in a file would change its SHA-256 fingerprint.

I created a temporary file with `New-TemporaryFile` and used `Set-Content` to write “The ticket is open.” I ran this command, changed “open” to “closed” in the same file, and ran the command again.

`(Get-FileHash -LiteralPath $labFile.FullName -Algorithm SHA256).Hash`

| File contents | First 8 characters of SHA-256 |
|---|---|
| The ticket is open. | B63B032F |
| The ticket is closed. | DEFFE910 |

The fingerprints differed after the one-word edit. This shows how comparing a file’s hash with an earlier value can reveal a change.
