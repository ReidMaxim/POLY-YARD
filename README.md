# POLY//YARD

From pixels to polygons. An independent 3D asset gallery by Reid Maxim.

## Launch

In Settings → Pages, choose Deploy from a branch, `main`, `/ (root)`, and Save. The site is intended for https://reidmaxim.github.io/POLY-YARD/.

Upload `Sakura_V06_Clean_Blossoms.glb` into `models/` to activate the first asset. The site checks file availability and shows a pending state until then.

## Add assets

Upload a GLB into `models/`, then add an entry to `assets.json` with unique `id`, `name`, `category`, `version`, `description`, `file`, and optionally `triangles`, `materials`, `poster`, and `license`. Asset links use `#asset=ID`. Optional posters can be stored alongside models. The browser viewer uses model-viewer from jsDelivr.

## Licensing

Asset reuse terms are pending creator approval. No blanket reuse license is granted by this repository.
