# Can MegaLoc tell look-alike corridors apart?

We compare MegaLoc, CosPlace, DINOv2 and a simple hand-made baseline on 86 images of 14 places: 30 references and 56 queries.

## Files
- `index.html`: the page. Images, video and scores are embedded.
- `campus_vpr.ipynb`: computes the image descriptors and writes `scores.json`.
- `dataset.json`: place and role (reference or query) of each of the 86 images.
- `scores.json`: similarity scores. Computed on 87 images; the page ignores the removed frame `v3_05`.
- `img/`: the 86 images.

## Run it
1. Put `dataset.json` and `img/` at the top level of `campus_vpr.zip`.
2. Open `campus_vpr.ipynb` in Google Colab and select a T4 GPU.
3. Run all cells and upload the zip when asked. The last cell downloads `scores.json`.

The released models are used as they are; nothing is trained. The hand-made baseline is computed in the browser and can vary slightly between browsers.

## Photo credits
The photos in the Real world section are from Wikimedia Commons. Each caption on the page gives the photographer, licence and source.
