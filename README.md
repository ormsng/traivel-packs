# TrAIvel offline packs

Public download location for the offline data used by the TrAIvel app (an offline-first travel companion).
The app downloads a pack from a release of this repository: first `paris-pack-index.json` (file list, sizes, MD5),
then each file. The on-device AI model is downloaded separately from Hugging Face
(`unsloth/gemma-4-E2B-it-GGUF`, Apache-2.0).

## Releases

- `paris-2026-12-04` — Paris: places, offline guide, walking and driving routing graphs, neighbourhoods,
  emergency numbers (about 172 MB).

## Licences and attribution

See [ATTRIBUTION.md](ATTRIBUTION.md). In short: data derived from OpenStreetMap is © OpenStreetMap contributors and
available under the Open Database License (ODbL 1.0); guide text derived from Wikipedia and Wikivoyage is available
under CC BY-SA 4.0.
