# lyrikoz-models

Model file downloaded by the [Lyrikoz](https://creativenetworkai.github.io/lyrikoz-site/) browser
extension for its chord display. The extension downloads it once, on request, checks it against
its SHA-256, and runs it on the user's device: no audio leaves the computer.

| File | Size | SHA-256 |
|---|---|---|
| `v1/chordnet.onnx` | 17,080,550 bytes | `1faee8e1cf168300afe0f47517e76836ac200c3841b0fb430fad7dfea5ad6394` |

Served by GitHub Pages at
`https://creativenetworkai.github.io/lyrikoz-models/v1/chordnet.onnx`.

## Where it comes from

`chordnet.onnx` is an unmodified copy of the file published at
<https://huggingface.co/musetric/chordmini-onnx> (same SHA-256): the ONNX export of the
ChordMini chord recognizer (ChordNet "2E1D", 170 chord labels). Nothing was retrained or
changed here; this repository only hosts the file at a stable address.

A file under `v1/` never changes. A new model would go under a new folder.

## Licence

MIT, see [NOTICE.md](NOTICE.md). The model card states that the training-data provenance of
the upstream checkpoint is not documented.

Lyrikoz is an independent project, not affiliated with Musetric or ChordMini.
