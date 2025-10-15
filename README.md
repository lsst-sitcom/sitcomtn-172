[![Website](https://img.shields.io/badge/sitcomtn--172-lsst.io-brightgreen.svg)](https://sitcomtn-172.lsst.io)
[![CI](https://github.com/lsst-sitcom/sitcomtn-172/actions/workflows/ci.yaml/badge.svg)](https://github.com/lsst-sitcom/sitcomtn-172/actions/workflows/ci.yaml)

# Mask Generation for Abell 360 in LSSTComCam Data Preview 1

## SITCOMTN-172

This technote presents masks for the Abell 360 galaxy cluster using LSSTComCam DP1 data. We design four types of masks: a bright object mask, a galactic extinction mask, an exposure mask, and a “hand mask” created through visual inspection of the field. These masks are designed to be used in weak lensing analyses of the A360 cluster, but the methods presented here are broadly applicable to any field observed by LSST.

**Links:**

- Publication URL: https://sitcomtn-172.lsst.io
- Alternative editions: https://sitcomtn-172.lsst.io/v
- GitHub repository: https://github.com/lsst-sitcom/sitcomtn-172
- Build system: https://github.com/lsst-sitcom/sitcomtn-172/actions/


## Build this technical note

You can clone this repository and build the technote locally if your system has Python 3.11 or later:

```sh
git clone https://github.com/lsst-sitcom/sitcomtn-172
cd sitcomtn-172
make init
make html
```

Repeat the `make html` command to rebuild the technote after making changes.
If you need to delete any intermediate files for a clean build, run `make clean`.

The built technote is located at `_build/html/index.html`.

## Publishing changes to the web

This technote is published to https://sitcomtn-172.lsst.io whenever you push changes to the `main` branch on GitHub.
When you push changes to a another branch, a preview of the technote is published to https://sitcomtn-172.lsst.io/v.

## Editing this technical note

The main content of this technote is in `index.md` (a Markdown file parsed as [CommonMark/MyST](https://myst-parser.readthedocs.io/en/latest/index.html)).
Metadata and configuration is in the `technote.toml` file.
For guidance on creating content and information about specifying metadata and configuration, see the Documenteer documentation: https://documenteer.lsst.io/technotes.
