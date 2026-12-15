# humboldt-htr-viewer

Machine readings of pages of the [edition humboldt digital](https://edition-humboldt.de) (BBAW), made by the HTR
pipeline `ehd-htr` 2.0.0 and shown in its viewer, on GitHub Pages:

| page | what it shows |
|---|---|
| [`/`](https://maelkolb.github.io/humboldt-htr-viewer/) | 89 edition pages read from the scan with the `text` workflow: the held-out test pages of the pipeline's final evaluation, from five collections (America III 1799/1800, Austria 1797/98, England 1790, France 1798, letters). Against the edition their line CER is 5.74 %, their page CER 12.12 % |
| [`/H0001182/`](https://maelkolb.github.io/humboldt-htr-viewer/H0001182/) | the letter H0001182, four pages |
| [`/tables/`](https://maelkolb.github.io/humboldt-htr-viewer/tables/) | 19 edition pages with tables, read with the `auto` workflow, so that SepiaTable-R v1 reads each table whole: 50 tables, 1,077 cells. On the 15 pages where the edition has tables (346 rows), the row CER is 39.7 % (61.8 % with the missing rows), 59.2 % of the rows are found and the cell F1 is 16.6 %. These are development pages of the pipeline, not a held-out test |

The text is the machine's reading, unchecked; it is not the edition's text. The viewer shows the scan beside the
reading, the regions, lines and tables and the doubtful words, and exports TEI, PAGE XML, Markdown and plain text.
Corrections stay in the browser and can be saved to a file.

The scans are not in this repository: the viewer loads them from the BBAW's IIIF server (`digilib.bbaw.de`), the
images the edition shows, and turns them where the pipeline turned a page level before reading it. The server takes a
few seconds for a large image, so the viewer fetches the next three pages' scans while one is open.

Each page is one HTML file written by `ehd-htr viewer --image-urls`.
