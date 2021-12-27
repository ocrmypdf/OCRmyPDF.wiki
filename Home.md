# OCRmyPDF Wiki

This wiki contains user-contributed content about using OCRmyPDF.

* [OCRmyPDF documentation](https://ocrmypdf.readthedocs.io/)

If you wish to encrypt a PDF for the maintainer of OCRmyPDF only you may use:

```bash

gpg --keyserver hkps://keys.openpgp.org/ --recv-keys 8ea702b420664133
gpg --output test.pdf.gpg --encrypt --recipient 8ea702b420664133 test.pdf

```

Then, create a .zip of the test.pdf.gpg file, since GitHub does not allow uploading .gpg files.

This is the same key as is used sign commits and tags. 
