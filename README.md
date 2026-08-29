# Salah Rings — muṣḥaf page images

Page images for the Qurʾan reader in [Salah Rings](https://play.google.com/store/apps/details?id=com.salahrings.app),
served to the app over jsDelivr.

## `indopak/`

610 pages of the **15-line IndoPak muṣḥaf (Qudratullah, Lahore)**, from the
[Quranic Universal Library](https://qul.tarteel.ai/) (resource 12, "Indopak 15
lines layout"). QUL publishes these as an open resource for Qurʾan
applications.

Each page is black script and blue āyah markers on a **transparent**
background, so the app can place them on any theme and tint the ink where the
page would otherwise be unreadable. They have been quantised to a 32-colour
palette — the pages are line art, so this is visually identical and takes the
set from 55 MB to 21 MB.

Pages are numbered `1.png` … `610.png`, matching the edition's own pagination.
This is **not** the same as Madani pagination, which runs to 604 pages: the two
are different books and their sūrah and juzʾ boundaries fall on different
pages.

## `indopak13/`

848 pages of the **13-line IndoPak muṣḥaf**, scanned from print — the ruled
frame, the ornamented sūrah headings and the manzil marks are part of the page,
as they are in the book.

Extracted from a PDF of the printed edition, auto-oriented, trimmed to the
printed border, and encoded the same way: black ink on transparent ground so
the app supplies the paper colour and can tint the ink for a dark theme.

Pages are numbered `1.png` … `848.png`, matching the scan's own printed page
numbers.

## Usage

```
https://cdn.jsdelivr.net/gh/<owner>/salah-rings-mushaf@main/indopak/50.png
```

## Attribution

The text of the Qurʾan is not owned by anyone. This typesetting originates with
Qudratullah Company, Lahore, and reached this repository via QUL. If you are a
rights holder and would like it removed, please open an issue.
