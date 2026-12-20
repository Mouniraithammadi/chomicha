# Choumicha Recipes and PDF Text Extraction

This repository contains two independent experiments. The recipe notebook collects structured cooking information from web pages. The PDF script explores text extraction from scanned documents.

## Recipe collection

Open [chomicha.ipynb](chomicha.ipynb) to follow the process from category links to recipe records. [getUrls.py](getUrls.py) discovers listing pages, while [scrapy.py](scrapy.py) uses Requests and Beautiful Soup to parse recipe titles and ingredients.

The notebook saves intermediate links in `wajabatUrl.json` and recipe data in `choumichaWajabat.json`. Update the Colab paths before running locally. Test the parser on a saved recipe page before collecting more pages.

## PDF experiment

[main.py](main.py) uses PyPDF2, pdf2image, and Google Cloud Vision. Replace the sample PDF path and configure local authentication before testing. Use a non-sensitive sample because the OCR step sends image data to a cloud service.
