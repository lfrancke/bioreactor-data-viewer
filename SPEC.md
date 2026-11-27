# Specification: independent viewer for two public bioreactor datasets on Zenodo

A static website that lets scientists explore two datasets published on Zenodo under CC BY 4.0.
It is built only from public sources (see "Sources"), by someone who has not seen any unpublished material about these datasets.

## Sources

These are the only sources the site, its build and its texts may draw on:

| Source | What it is |
| --- | --- |
| Zenodo record [20829178](https://zenodo.org/records/20829178), file `Dataset.zip`, MD5 `71b2a35b7df2ed11644ec9f177453772` | CHO cultivations dataset, CC BY 4.0 |
| Zenodo record [19690248](https://zenodo.org/records/19690248), file `Dataset.zip`, MD5 `4d67afd3b8af4cb71d250622dc776098` | Yeast cultivations dataset, CC BY 4.0 |
| Zenodo API metadata of both records (`https://zenodo.org/api/records/<id>`) | Titles, authors, descriptions, licence, DOIs |
| Preprint [doi:10.20944/preprints202611.0377.v1](https://doi.org/10.20944/preprints202611.0377.v1) | Referenced by the CHO record for details of the dataset and the experimental conditions |
| Preprint [doi:10.20944/preprints202611.0120.v1](https://doi.org/10.20944/preprints202611.0120.v1) | Referenced by the yeast record for the same purpose |
| Public documentation of the tools and libraries used | Plotly, Python, GitHub Actions and so on |

Nothing else: no other repositories, websites, archives, versions or personal communication about these datasets or the project behind them.
Preprints.org may refuse automated downloads; then the owner downloads the PDFs by hand into `sources/`, which is not committed.
Check the preprints' licence before quoting from them or reusing a figure; without an open licence, link to them instead.

## Data

- The build downloads both archives by record ID, verifies the MD5 checksums above, and fails if they differ. No dataset file is committed.
- Use the "time-axis aligned raw data tables" the Zenodo descriptions name as the main source. Use the individual raw tables only where the aligned tables lack something, and say so on the site.
- Transformations are limited to what the site needs, and each one is stated on the site:
  - format conversion, for example to JSON;
  - rounding to keep the site small, to no fewer than 5 significant figures and never beyond the precision of the source;
  - downsampling only if the site would otherwise exceed GitHub Pages' 1 GB limit; then it must be visually lossless, explained, and the full-resolution values must stay available in the CSV export or through a link to Zenodo.
- No cleaning, outlier removal, gap filling or interpolation, unless the preprints describe the method. Then cite the section, make it switchable, and label it on every chart where it applies.
- Experimental conditions, units and notes on individual cultivations come only from file names, the data files, the Zenodo descriptions and the preprints. Record the source of each in `PROVENANCE.md`; where the sources leave a question open, leave it open on the site.

## Features

Both datasets on one site, switchable.

1. **Cultivation list**, grouped by experiment, showing each experiment's conditions as far as the sources give them. Filter by condition; select or deselect single reactors.
2. **Time course.** Any number of measurements as stacked charts on a shared time axis; zooming one zooms all. Inline signals as lines, offline samples as markers. Colour by an experimental condition, at most 8 colour-blind-safe colours, with a legend. Pointing at a curve shows the cultivation, its conditions and the value, and highlights that cultivation in every chart.
3. **Summary per group:** median and interquartile range per colour group instead of single curves, shown only where at least half of a group's cultivations have data.
4. **Sensor against sample:** a scatter plot of an offline measurement against the inline value recorded closest in time, within a stated window, with a least-squares line per group and a table of samples, slope, intercept and R².
5. **Derived quantities** (for example a specific growth rate from a cell density), each labelled as computed by the site and not part of the dataset, with its formula shown.
6. **Display options:** values as measured or as a percentage of each cultivation's maximum; time since inoculation or since the maximum of the first chart.
7. **Reuse:** CSV export per chart; the whole view state in the URL; a "Share & cite" dialog with the link, the dataset citation and BibTeX built from the Zenodo metadata, and a Python snippet that loads the shown series from the site's JSON files.
8. **Dataset pages** that summarise each dataset from its Zenodo description and, within their licence, the preprints, with a link to both.

## Quality

- Static site on GitHub Pages: a Python build script writes `site/`, a GitHub Actions workflow builds, checks and deploys it from `main`, and runs the same checks on pull requests without deploying. Actions pinned by commit SHA.
- No requests to third parties at runtime: libraries and fonts are served from the repository.
- WCAG 2.2 level AA, light and dark mode following the system setting, usable at 320 px width and with the keyboard alone. Charts fall back to SVG where WebGL is unavailable.
- Automated tests for the data pipeline, and a check that every series the pages reference exists in the build.

## Attribution and legal

- Every page names both datasets with title, authors, DOI and a link to CC BY 4.0, and states the changes made to the data (conversion, rounding, any downsampling or processing).
- Every page states: "This is an independent viewer for public datasets on Zenodo. It is not operated by, endorsed by or affiliated with the dataset authors or their institution." No logos, photos or institutional branding.
- Name the site after what it shows, not after the research project behind the datasets. Use a project name only if the preprints use it, and then only to refer to the datasets.
- Imprint and privacy notice name the operator of this site. The owner supplies the details; until then they are placeholders, and both texts are marked as drafts for legal review.
- Code under the Apache License 2.0 (`LICENSE`).

## Provenance

`PROVENANCE.md` lists every external source used, with URL or DOI, retrieval date and checksum, and for every fact on the site that is not read directly from the data files, where it comes from.
