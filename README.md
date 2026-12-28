# Fish recognition models for Trofish

The Trofish app downloads these files from [Releases](../../releases). They run on the phone and tell 26 freshwater species apart.

| File | Base network | Size |
| --- | --- | --- |
| `species-fast.onnx` | Fishial `classification_rectangle_v7-1` (ConvNeXt Tiny) | 34 MB |
| `species-precise.onnx` | Fishial `classification_model_v0.10.2` (DINOv2 ViT-B) | 91 MB |

Changes to the original networks: weights reduced to INT8, the original output removed, and a new output layer added for the 26 species.

- Base networks: [Fishial.AI](https://github.com/fishial/fish-identification), MIT, see `LICENSE-Fishial.txt`.
- The precise model is built on [DINOv2](https://github.com/facebookresearch/dinov2), Apache 2.0, see `LICENSE-DINOv2.txt`.
- The new layer was trained on CC0 and CC BY photos from [iNaturalist Open Data](https://github.com/inaturalist/inaturalist-open-data). `training-photos.csv` links to each photo, where its author is named.
