# Production notes

## Source

- Primary scan: [Internet Archive `american-black-chamber-ii-watermark`](https://archive.org/details/american-black-chamber-ii-watermark), publicly accessible without borrowing.
- The IA PDF is byte-for-byte identical to the Marshall Foundation PDF (MD5 `6c54721be118a86aea7a06b2ce214149`).
- Edition: 1931 Bobbs-Merrill first edition, 375 printed pages.
- The scan contains Rufus A. Long Digital Archive watermarks, library stamps, and handwritten William F. Friedman annotations. These are not part of Yardley’s original text and must be excluded.
- Public IA derivatives include DjVu OCR/XML, page-number data, EPUB, and page images. OCR confidence and coordinates are available for separating printed paragraphs from annotations.

## Current milestone

- Repository bootstrapped on `main`; production is on `vibe/american-black-chamber-61bdc2`.
- OCR and scan metadata acquired. Printed-text paragraphs are being separated from watermarks and annotations before EPUB generation.
- No source-text corrections have been made yet; producer confirmation is required before changing wording.

## Rights

- First published in 1931. Yardley died in 1958, so the text is believed to be public domain in Australia.
- It remains US-copyrighted until January 1, 2027. The repository is public; final publication and licensing need producer confirmation.
