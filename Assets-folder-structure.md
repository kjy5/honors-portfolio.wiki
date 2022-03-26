# Assets Folder Structure
## What it holds
* 3D models as GLB files
* Fonts (including as JSON files)
* Artifact text and info (`content.tsv`)
* Website Favicon (`favicon.svg`)
* Artifact images

## Artifact images structure (`content/`)
**General URI:** `{year}/{quarter}/{Artifact Title}/{file}.{ext}`

| Variable           | Values                            | Meaning                                                            |
| ------------------ | --------------------------------- | ------------------------------------------------------------------ |
| `{year}`           | `0`, `1`, `2`, `3`                | Freshman (2021 - 2022) through Senior (2024 - 2025) year           |
| `{quarter}`        | `0`, `1`, `2`, `3`                | Fall (`0`) through Summer (`3`)                                    |
| `{Artifact Title}` | Some string                       | Title defined in `content.tsv`                                     |
| `{file}`           | Some positive integer or "`meta`" | Zero-indexed number for image, or the metadata file for them       |
| `{ext}`            | `webp`, `pdf`, `tsv`              | `webp` for images, `pdf` for documents, and `tsv` for `meta` files |

## `meta.tsv` files
Holds image dimensions, name, and description. PhotoSwipe (image gallery extension used) requires image dimensions. The file and web optimized images are generated using a macOS Shortcut. 