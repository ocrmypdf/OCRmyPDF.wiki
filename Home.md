# OCRmyPDF Wiki

This wiki contains user-contributed content about using OCRmyPDF.

* [OCRmyPDF documentation](https://ocrmypdf.readthedocs.io/)

If you wish to encrypt a PDF for the maintainer of OCRmyPDF only, you may use:

```bash

gpg --keyserver hkps://hkps.pool.sks-keyservers.net --recv-keys 8ea702b420664133
gpg --output test.pdf.gpg --encrypt --recipient 8ea702b420664133 c4a3 5f7f test.pdf

```

This is the same key as is used sign commits and tags. 
