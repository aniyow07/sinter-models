# Models for Sinter

These are other people's models, converted to ONNX so that [Sinter](https://github.com/aniyow07/Sinter) can run them. Sinter's setup downloads them from here. The weights are not retrained; only the file format changed. The conversion scripts are in Sinter's [`tools/export`](https://github.com/aniyow07/Sinter/tree/main/tools/export), and each one is tested against the original.

| Files | Original | Licence |
| --- | --- | --- |
| `mel_band_roformer_kim.onnx` | [Mel-Band RoFormer vocal model](https://huggingface.co/KimberleyJSN/melbandroformer) by Kimberley Jensen | MIT |
| `beat_this_final0.onnx` | [Beat This!](https://github.com/CPJKU/beat_this) by the Institute of Computational Perception, JKU Linz | MIT |
| `songformer_head.onnx` | [SongFormer](https://github.com/ASLP-lab/SongFormer) by ASLP-lab | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| `songformer_muq_*.onnx` | [MuQ](https://huggingface.co/OpenMuQ/MuQ-large-msd-iter) by Tencent AI Lab | [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): **non-commercial use only** |
| `songformer_musicfm_*.onnx` | [MusicFM](https://huggingface.co/minzwon/MusicFM) by Minz Won and others | MIT |

Changes to all of them: exported to ONNX (opset 17), split into several networks where Sinter runs them in parts, and attention fused into one operator in the RoFormer and the two encoders.

Demucs and drone are not here: Sinter's setup gets them from their makers.

The licence texts are in [`licences`](licences). The files are under [Releases](https://github.com/aniyow07/sinter-models/releases).
