# Maps as Countertexts and Texts as Countermaps

A lightweight GitHub Pages homepage for the DH 2027 interactive map of early modern place names in the pre-Roman British Isles.

## Site structure

- `index.html` is the project landing page and embeds the interactive map.
- `map/` contains the static OpenLayers build, its scan, and project data files.
- `.github/workflows/pages.yml` publishes the repository to GitHub Pages whenever changes are pushed to `main`.

The original notebook and source files remain in the DH 2027 project folder in the working workspace. Regenerate the map build there, then replace `map/` with the new build output before committing updates.
