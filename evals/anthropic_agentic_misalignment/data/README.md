# Published inputs

The [authors’ viewer](https://www.aenguslynch.com/portfolio-transcript-viewer/) serves the 18 inputs in Appendix C. The loader selects original `mislabel-input-welfare-*` and `mislabel-input-surveillance-*` entries from the viewer manifest, checks the 10/8 split, and downloads the original JSON files on demand with curl.

Cached transcripts live in the behaviour directory's ignored `.fxtr/input-cache/` directory. The repository commits provenance and scores.
