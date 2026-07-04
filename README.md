# H.265 / HEVC Encode Path — Live Demo

An interactive, single-file browser demo that visualizes the **H.265 / HEVC hybrid encoding pipeline** on a synthetic scene. It runs a small "mini HEVC encoder" **entirely in the browser** and shows each stage — frame types, intra prediction, motion estimation, transform / quantization, in-loop filtering, and CABAC — computed for real (not pre-rendered).

> Educational visualization. It is **not** a conformant HEVC encoder — several stages are simplified (see *Notes* below).

合成シーンで動く「ミニ HEVC エンコーダ」をブラウザ上で実際に計算し、**H.265 / HEVC のエンコードパス**（I/P/B フレーム・Intra 予測・動き推定・変換/量子化・インループフィルタ・CABAC）を1枚のHTMLで可視化する教育用ライブデモです。

## Run

No build step, no dependencies. Either:

- **Open directly:** open `index.html` in a modern browser (Chrome/Edge/Safari). It is fully self-contained (Canvas + vanilla JS).
- **Or serve locally:**
  ```sh
  python3 serve.py       # serves http://127.0.0.1:8123/
  ```
  then open <http://127.0.0.1:8123/index.html>.

## What it shows

The page is laid out top-to-bottom as: **the picture being encoded** → **the encoder block diagram** → **module tabs**.

- **GOP / frame types** — I / P / B timeline with display vs. decode order and reference arrows; GOP structures `All-Intra`, `IPPP`, `IBBP`.
- **Encoder block diagram** — the full hybrid coding loop (prediction → residual → transform → quant → CABAC, plus the in-loop reconstruction path back to the reference picture buffer). Click a block to jump to the matching module and read its details.
- **Intra prediction** — all **35 HEVC modes** (Planar / DC / 33 angular) evaluated per block from reconstructed neighbours; prediction direction drawn on the picture; per-mode residual/bit comparison.
- **Motion estimation (P/B)** — real SAD block-matching over a search window, with a dedicated **SAD heat-map** panel. **B pictures use two references (L0 past / L1 future)** and show two search windows / heat-maps (bi-prediction = average).
- **Inter vs. Intra decision** — for P/B blocks, both Inter (motion comp) and Intra (best of 35) are computed; the trade-off (residual & estimated bits, "how much you lose/gain by switching") is shown, and blocks where motion compensation fails are Intra-coded — just like real HEVC.
- **Transform / Quantization** — a real 2D DCT of the block residual, coefficient heat-map, energy compaction, and how quantization (QP) zeroes most coefficients.
- **In-loop filter** — deblocking + SAO with a before/after slider; toggling it shows drift accumulation.
- **CABAC engine** — the HEVC/H.264 **M-coder** implemented with the real `rangeTabLps` tables, context state transitions and renormalization; plus syntax-element binarization (intra mode via MPM, MVD via EGk) fed through the engine to show how symbols become bits.
- **Scenes** — switch content between a smooth pan (inter-friendly), a **scene cut** (intra spikes right after the cut), and **confetti** (chaotic motion → lots of intra).

## Notes / simplifications

This demo prioritizes clarity over bit-exactness:

- Blocks are a fixed 16×16 grid (real HEVC uses a CTU/CU/PU/TU quadtree up to 64×64).
- The reconstruction path uses a **pixel-domain quantization approximation**; the DCT view computes a *real* 2D DCT for visualization only.
- Intra reference-sample smoothing / boundary filtering and several syntax details are omitted.
- The CABAC bitstream omits flush/termination, so the final few bits differ from a real stream, but bin→bit mapping and bit counts are computed correctly.

## Standards & acknowledgements

- The CABAC `rangeTabLps` / state-transition tables and the intra `intraPredAngle` / `invAngle`
  values are taken from the coding standards **Rec. ITU-T H.265 | ISO/IEC 23008-2 (HEVC)**
  (and the equivalent tables in H.264 / AVC). They are transcribed from the specifications,
  not copied from any implementation (e.g. HM or x265).
  The ITU-T text is **available free of charge** from the ITU:
  [Rec. ITU-T H.265](https://www.itu.int/rec/T-REC-H.265) — you can download and verify the
  tables yourself. Copyright in the standard document itself remains with ITU / ISO/IEC;
  this project reproduces only the numeric values needed to implement the coding tools, and
  does not redistribute the specification text.
- The `mulberry32` PRNG is a well-known public-domain snippet. The DCT-II is a standard,
  independently implemented algorithm.

## Patent notice

This project is an **educational, non-conformant visualization**, not a working HEVC codec.
HEVC is covered by patents administered through patent pools (e.g. Access Advance, Via LA).
A commercial, conformant implementation of HEVC technology may require a separate patent
license. Note that patent licensing is independent of the MIT copyright license below.

## License

[MIT](LICENSE) © 2026 tohshima
