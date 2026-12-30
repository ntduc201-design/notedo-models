# Notedo models

Model files that the Notedo app downloads on first use. This repository holds no app code.
Each model belongs to its authors and is redistributed under its own licence (full texts in `licenses/`).
The files sit at the top of this repository; the app downloads them from a fixed commit.

| File | Model | Authors | Licence | Changes |
|---|---|---|---|---|
| `saxvln.onnx` | MVSep Mega 53 Stems v1, saxophone and violin heads | Roman Solovyev (ZFTurbo), MVSep | MIT ([confirmed for the weights](https://github.com/ZFTurbo/Music-Source-Separation-Training/issues/245)) | Only the two heads kept; exported to ONNX with Eli White's bs-roformer-web tools; int8 weights |
| `fcpe.onnx` | FCPE | CN_ChiTu | MIT | ONNX export |
| `transkun.bin`, `transkun-heads.bin` | Transkun V2 | Yujia Yan | MIT | ONNX export (Neothesia, gutowskid777), packed for the app |
| `beats.bin` | Beat This! small0 | Foscarin, Schlüter, Widmer (JKU Linz) | MIT | ONNX export (jenila-ai), packed for the app |
| `genre.onnx` | musicnn MSD | Jordi Pons, Xavier Serra (MTG, UPF) | ISC | ONNX export |

Sources: [Music-Source-Separation-Training v1.0.21](https://github.com/ZFTurbo/Music-Source-Separation-Training/releases/tag/v1.0.21),
[FCPE](https://github.com/CNChTu/FCPE), [Transkun](https://github.com/Yujia-Yan/Transkun),
[Beat This!](https://github.com/CPJKU/beat_this), [musicnn](https://github.com/jordipons/musicnn).

The authors give no warranty. The MVSep Mega 53 author notes that he holds no copyright on all of the training audio.
