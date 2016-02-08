### How can I convert images (rather than a PDF) to OCR PDFs?

OCRmyPDF excels at taking an existing PDF and adding OCR information to it, something that is cumbersome to do with many other tools, because rasterizing a PDF in a way that preserves its content is not easy to do.

You can use [Tesseract](https://github.com/tesseract-ocr/tesseract) itself to [convert single images or multi-page TIFFs to ](https://github.com/tesseract-ocr/tesseract/wiki#running-tesseract) to OCR PDFs (without PDF/A), or use [img2pdf](https://gitlab.mister-muffin.de/josch/img2pdf) to convert images to PDF without performing OCR. 

### What are PDF/A files?

A PDF/A is a subset of the PDF specification designed for archiving. All features in PDF not suitable for archiving, such as external fonts or color profiles, are eliminated. If a future civilization found a PDF/A 100,000 years from now, they would have everything they need to reproduce it. A PDF could refer to resources that might not be present on all computers.

Adobe Acrobat and Reader display a message when a PDF/A and disable editing until the user clicks "Enable Editing". Otherwise, there is no impact on most users.