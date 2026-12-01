# Britannia Romana Interactive Map

This repository contains the static OpenLayers build generated from the DH 2027 Jupyter notebook.

GitHub Pages publishes the contents of `map/` at the site root. The map’s `index.html`, compiled JavaScript and CSS assets, historical scan, and CSV data stay together so the published site matches the notebook’s built map. The CSS file in `map/assets/` is part of the Vite build; no separate stylesheet has been added.

To update the published map, replace the contents of `map/` with the contents of the notebook project’s `britannia-map/dist/` folder, preserving the `assets/` subfolder, then commit the changes to `main`.
