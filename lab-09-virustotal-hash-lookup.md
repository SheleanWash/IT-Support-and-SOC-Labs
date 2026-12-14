# Lab 09 – Investigating a File Hash with VirusTotal

## Question
Why did so many antivirus engines flag this file?

## Evidence
I searched VirusTotal using the file’s SHA-256 hash and compared the overall detection count with an individual vendor’s result.

| What I checked | What I found |
|---|---|
| SHA-256 | `275a021bbfb6489e54d471899f7db9d1663fc695ec2fe2a2c4538aabf651fd0f` |
| Detection count at the time of review | 65 of 67 engines |
| VirusTotal popular threat label | `virus.eicar/test` |
| AhnLab-V3 detection label | `Virus/EICAR_Test_File` |

## Finding
The hash and labels identified the EICAR antivirus test file. Its test string is designed to trigger antivirus detections, which explains the high count. The report describes how scanners classified this file. Determining whether anything ran on a particular computer would require evidence from that computer.
