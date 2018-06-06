# OCRmyPDF Wiki

This wiki contains user-contributed content about using OCRmyPDF.

* [OCRmyPDF documentation](https://ocrmypdf.readthedocs.io/)

If you wish to encrypt a PDF for the maintainer of OCRmyPDF only, you may use.

```bash

gpg --recv-keys 4434eb74c4a35f7f --keyserver pgp.mit.edu
gpg --output test.pdf.gpg --encrypt --receipient 4434eb74c4a35f7f test.pdf

```
