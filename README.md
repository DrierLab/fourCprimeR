# fourCprimeR

> This is the `web-app` branch: the R package plus the web app
> (`web_app/`) and the workflow that builds its Docker image. Package
> development happens on the default branch,
> [`devel`](https://github.com/DrierLab/fourCprimeR/tree/devel), which
> holds only the package, as Bioconductor requires.

Design reading and non-reading inverse-PCR primers for 4C-seq, and choose a
pair of restriction enzymes that works for several viewpoints at once, so they
can all be profiled from a single 4C template.

## Installation

The development version from GitHub:

```r
BiocManager::install("drierlab/fourCprimeR")
```

Primer3 (>= 2.5.0) must be installed so that `primer3_core` is on the `PATH`
(e.g. `apt install primer3`, `brew install primer3`, or the Windows binaries
from the [Primer3 releases](https://github.com/primer3-org/primer3/releases)).
See [`INSTALL`](INSTALL) for step-by-step instructions for Linux, macOS and
Windows.

## Usage

```r
library(fourCprimeR)
res <- design4CPrimers("rois.txt", "hg38")
writeResults(res, "my4C")   # RDS, BED files and primer ordering files
```

`my4C_primers_to_order.txt` explains exactly which oligos to order;
`my4C_primers_to_order.tsv` is an order sheet. See
`vignette("fourCprimeR")` for details.

A command-line script, `inst/scripts/run_fourCprimeR.R`, takes the same
settings as options (`Rscript run_fourCprimeR.R --help`).

## Web app

[`web_app/`](web_app) is a Shiny front end that runs the same design in a
browser, without installing R. It runs in Docker on Windows, macOS and
Linux (Intel/AMD and ARM):

1. Install and start [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. Download this repository (**Code** → **Download ZIP**) and unzip it.
3. In the `web_app` folder, double-click `run_fourcprimer.cmd` (Windows)
   or `run_fourcprimer.command` (macOS), or run `./run_fourcprimer.sh`
   (Linux). The app opens in your browser at <http://localhost:7860>.
4. Choose a genome build and click its **Download** button the first
   time; genomes are kept between runs.

If the app image cannot be downloaded, build it yourself with
`web_app/build_image.cmd` (Windows) or `bash web_app/build_image.sh`.
Step-by-step instructions, stopping and updating the app, and server
deployment (Hugging Face, ShinyProxy) are in
[`web_app/README.md`](web_app/README.md#quick-start-run-the-app-on-your-computer).

## Repository layout

The `devel` branch (the default) holds only the R package, as Bioconductor
requires. This `web-app` branch holds the package plus the web app
(`web_app/`) and the workflow that builds and tests its Docker image
(`.github/workflows/`); `devel` is merged into it to update the app.

## Citation

If you use fourCprimeR, please cite:

Haj-Yahia A, Abu Goush T, Hecht M, Drier Y (2026). fourCprimeR automates
4C-seq primer and restriction enzyme pair design for efficient
multi-viewpoint experiments. *bioRxiv*.
<https://doi.org/10.64898/2026.12.11.773467>

`citation("fourCprimeR")` gives the reference in BibTeX as well.

fourCprimeR designs primers with Primer3, so please cite Primer3 too:

- Untergasser A, Cutcutache I, Koressaar T, Ye J, Faircloth BC, Remm M,
  Rozen SG (2012). Primer3 - new capabilities and interfaces. *Nucleic Acids
  Research* 40(15):e115. <https://doi.org/10.1093/nar/gks596>
- Koressaar T, Remm M (2007). Enhancements and modifications of primer design
  program Primer3. *Bioinformatics* 23(10):1289-1291.
  <https://doi.org/10.1093/bioinformatics/btm091>

The default Primer3 settings (`inst/extdata/primer3_settings.txt`) are
derived from `settings_files/p3_th_settings.txt` in the
[Primer3 source](https://github.com/primer3-org/primer3), which is
distributed under the GPL-2.0 license.

## Authors

- Ameen Haj-Yahia ([GitHub](https://github.com/ameenhy),
  [ORCID 0009-0008-6715-6997](https://orcid.org/0009-0008-6715-6997))
- Yotam Drier, maintainer
  ([ORCID 0000-0003-1725-2995](https://orcid.org/0000-0003-1725-2995))
