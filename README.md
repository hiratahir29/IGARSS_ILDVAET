# IGARSS 2027 Paper Skeleton

A minimal IGARSS-style paper skeleton (IEEEtran conference template) with
Lorem Ipsum placeholder text, a simulated full-width diagram on the second
page, and two small tables in the Experiments and Results section.

## Building

This project uses [Tectonic](https://tectonic-typesetting.github.io/), a
self-contained LaTeX engine that downloads the packages it needs automatically
(no local TeX installation required).

### macOS

Install Tectonic via Homebrew:

    brew install tectonic

### Windows

The quickest way is the official copy-paste installer in a PowerShell window:

    [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
    iex ((New-Object System.Net.WebClient).DownloadString('https://drop-ps1.fullyjustified.net'))

This downloads and unpacks `tectonic.exe` in the current directory. Move it to
a directory on your PATH (e.g. `C:\Windows\System32` or a folder you added to
the PATH environment variable) so it is available from any working directory.

Alternative: download the latest release from
https://github.com/tectonic-typesetting/tectonic/releases and unpack the
Windows archive (a single `tectonic.exe`) yourself, then add it to your PATH.

Or, if you use Conda/Miniconda, install it from conda-forge (works on Windows,
macOS and Linux):

    conda install -c conda-forge tectonic

### Build

From the repository root:

    tectonic --pass bibtex_first main.tex

The `--pass bibtex_first` flag enables the BibTeX pass, so the bibliography in
`refs.bib` is processed (the document uses natbib and `IEEEtranN`). This
produces `main.pdf` in the current directory. Tectonic downloads the required
packages (IEEEtran, booktabs, siunitx, natbib, IEEEtranN.bst, ...) on first
use and caches them, so later builds are fast. To keep the intermediate files
for debugging, use:

    tectonic --pass bibtex_first --keep-intermediates main.tex

## Contents

- `main.tex` — the paper skeleton (IEEEtran conference template).
- `figs/pipeline.png` — simulated full-width diagram (10:3 aspect ratio,
  spanning the two columns), used on the second page.
- `refs.bib` — BibTeX entries; the document cites a few of them via natbib
  (`IEEEtranN` style).

## Notes

- Placeholder text is Lorem Ipsum; replace it with your own content.
- The diagram on page 2 (`figs/pipeline.png`) is a simulated placeholder —
  replace it with your own figure (e.g. a PDF/PNG via `\includegraphics`).
- The two tables in the Experiments and Results section are simulated;
  replace them with real results.
- References are real entries from `refs.bib`, cited with natbib and rendered
  with the `IEEEtranN` style. Add/edit entries in `refs.bib` — do not inline
  new bibliography items in the source.
