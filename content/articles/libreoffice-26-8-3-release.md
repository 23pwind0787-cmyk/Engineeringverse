---
title: "LibreOffice 26.8.3 Is Out — 45 Fixes, Better Office Compatibility, and a Deadline for 26.2 Users"
summary: "The Document Foundation has released LibreOffice 26.8.3, a bug-fix update with around 45 fixes covering crashes, macOS integration, digital signatures and Microsoft Office compatibility — and it is the version 26.2 users should move to before that branch reaches end of life on 30 November 2026."
date: "2026-11-13"
category: "software-news"
tags:
  - "LibreOffice"
  - "Open Source"
  - "Productivity"
  - "Software"
sourceName: "The Document Foundation"
sourceUrl: "https://blog.documentfoundation.org/blog/2026/11/12/announcement-of-libreoffice-26-8-3/"
---

The Document Foundation has announced LibreOffice 26.8.3, the third minor release in the LibreOffice 26.8 family, for Windows, macOS and Linux. It is a bug-fix release containing around 45 fixes, focused on stability, macOS integration, digital signatures and compatibility with Microsoft Office file formats. The Foundation says all users should upgrade to it, and calls it the most up-to-date and most stable version of the 26.8 family.

The release matters most for anyone still running LibreOffice 26.2. That branch reaches end of life on 30 November 2026, after which it will no longer receive bug fixes or security updates. Users on 26.2.x should complete their move to the 26.8 family before that date.

## Crashes and hangs fixed

The update fixes several crashes and hangs across the suite, including crashes in Draw and Impress when copying, pasting and clicking on comments, a crash in Impress when pasting plain text into the notes, a crash in Writer when inserting a section around a nested section, a crash in Calc when rearranging the column fields of a pivot table, and a hang when editing the default table style. A Navigator loop caused by a group shape in a footer, which had consumed CPU continuously since LibreOffice 26.8.0, has also been resolved.

## macOS, Calc and Office compatibility

On macOS, LibreOffice now uses the system UI font, signing a document with an X.509 certificate works again, and sending attachments to Thunderbird has been fixed.

In Calc, the TEXTBEFORE and TEXTAFTER functions now behave like their Excel counterparts, and the input line no longer shows empty content in some cases. Compatibility with Microsoft Office files has also improved: numbered lists imported from PPTX files now show the correct sequence instead of repeating the same number, and valid non-Zip64 packages larger than 2 GiB are no longer reported as corrupt. Language support has been refined too, with correct alphabetical sorting for Kurdish (Latin/Hawar) and working collators for Japanese.

## Why this matters for engineering students

LibreOffice is an office suite many students rely on for reports, lab write-ups and presentations — including files that have to open cleanly in Microsoft Office formats when submitted to a teacher. A release that fixes crashes in Writer, Calc and Impress and improves Microsoft Office file compatibility is directly useful for that everyday work, and the 30 November deadline gives 26.2 users a clear reason to update now rather than later.

LibreOffice 26.8.3 is available for Windows, macOS and Linux from the LibreOffice download page. Note that LibreOffice 26.8 requires Windows 10 or newer. The announcement states no price or paid edition for this release.

## Sources

- [Announcement of LibreOffice 26.8.3 — The Document Foundation](https://blog.documentfoundation.org/blog/2026/11/12/announcement-of-libreoffice-26-8-3/)
- [Full list of fixes — LibreOffice 26.8.3 RC1](https://wiki.documentfoundation.org/Releases/26.8.3/RC1)
- [Download LibreOffice](https://www.libreoffice.org/download/)
