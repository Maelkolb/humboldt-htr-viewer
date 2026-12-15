# humboldt-htr-viewer

Machine readings of pages of the [edition humboldt digital](https://edition-humboldt.de) (BBAW), made by the HTR
pipeline `ehd-htr` 2.0.0 and shown in its viewer, on GitHub Pages:

| page | what it shows |
|---|---|
| [`/`](https://maelkolb.github.io/humboldt-htr-viewer/) | 89 edition pages read from the scan with the `text` workflow: the held-out test pages of the pipeline's final evaluation, from five collections (America III 1799/1800, Austria 1797/98, England 1790, France 1798, letters). Against the edition their line CER is 5.74 %, their page CER 12.12 % |
| [`/H0001182/`](https://maelkolb.github.io/humboldt-htr-viewer/H0001182/) | the letter H0001182, four pages |
| [`/tables/`](https://maelkolb.github.io/humboldt-htr-viewer/tables/) | 19 edition pages with tables, read with the `auto` workflow, so that SepiaTable-R v1 reads each table whole: 50 tables, 1,077 cells. On the 15 pages where the edition has tables (346 rows), the row CER is 39.7 % (61.8 % with the missing rows), 59.2 % of the rows are found and the cell F1 is 16.6 %. These are development pages of the pipeline, not a held-out test |
| [`/notizen/`](https://maelkolb.github.io/humboldt-htr-viewer/notizen/) | 19 pages from Humboldt's *Notizen sehr mannigfachen Inhalts* (Staatsbibliothek zu Berlin, `PPN818706023`), read with the `auto` workflow on the latest `ehd-htr` 2.0.0 stack (Sepia-D3-H for tables): 162 regions, 793 lines, 8 tables (165 cells) across 5 pages |

The text is the machine's reading, unchecked; it is not the edition's text. The viewer shows the scan beside the
reading, the regions, lines and tables and the doubtful words, and exports TEI, PAGE XML, Markdown and plain text.
Corrections stay in the browser and can be saved to a file.

The scans are not in this repository: the BBAW edition pages load from the BBAW's IIIF server (`digilib.bbaw.de`),
and `/notizen/` loads from the Staatsbibliothek zu Berlin's DMS image server (`content.staatsbibliothek-berlin.de/dms/PPN818706023/full/`).
To keep navigation smooth without bursting the image servers, the viewer prefetches the next three pages' scans while one is open.

Each page is one HTML file written by `ehd-htr viewer --image-urls`.
