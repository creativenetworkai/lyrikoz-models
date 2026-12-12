# Third-party notices

## Musetric ChordMini ONNX (model files)

- Source: https://huggingface.co/musetric/chordmini-onnx
- Usage: `v1/chordnet.onnx` is an unmodified copy of the file of that name.
- License: MIT according to the model card, inherited from the upstream ChordMini weights;
  the card states that conversion to ONNX does not change the weight licence.
- The plan was baked by its publisher from librosa 0.11.0 (ISC licence); Lyrikoz contains
  no librosa code.

## ChordMini (model lineage, as documented by the model card)

- Source: https://github.com/ptnghia-j/ChordMini
- Usage: ChordNet "2E1D" architecture and the `checkpoints/2e1d_model_best.pth` weights
  from which the ONNX classifier was exported; the 170-label vocabulary in
  `model/config.json` follows the reference runner.
- License: MIT (upstream `LICENSE`).
- **Training-data provenance: not documented.** The model card says: "Training-data
  provenance of the upstream checkpoint is not documented here." Nothing here establishes
  which recordings or annotations the weights were trained on.

MIT License

Copyright (c) 2026 ChordMini contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
