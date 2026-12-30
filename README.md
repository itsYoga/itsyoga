# YuJia Liang

**Incoming CS M.S. at NCKU · Apple WWDC26 Swift Student Challenge Winner · Ex-ITRI Research Assistant**  
B.S. Computer Science, NTOU '26 · Taiwan

<p>
  <a href="https://yujialiang.com"><img src="https://img.shields.io/badge/Website-yujialiang.com-18181B?style=flat-square" alt="Website"/></a>
  <a href="https://yujialiang.com/YuJia_resume.pdf"><img src="https://img.shields.io/badge/Resume-PDF-18181B?style=flat-square" alt="Resume"/></a>
  <a href="https://www.linkedin.com/in/yujia-liang-77ab022a7/"><img src="https://img.shields.io/badge/LinkedIn-YuJia%20Liang-18181B?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:ch993115@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-18181B?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

I build on-device ML systems, audio DSP, computer vision pipelines, and native developer tools—focusing on measurable evaluation, low-latency deployment, and software people can actually use.

---

## Selected Work

### [RiffNode](https://github.com/RiffNode/riffnode-wwdc2026) · *WWDC26 Swift Student Challenge Winner*
Native guitar effects studio for iPadOS and macOS built entirely with Apple frameworks ([case study](https://yujialiang.com/portfolio/riffnode)).
- Low-latency `AVAudioEngine` + custom Audio Unit pipeline running an 11-stage board at **~59× real time** (p99.9 buffer < 0.5 ms of its 2.67 ms budget), plus a Swift/Accelerate port of Neural Amp Modeler matching the reference renderer at **132–135 dB SNR**.
- Tool-calling tone assistant over 13 rig tools backed by on-device **Apple Foundation Models** (with swappable CLI/API providers), clamping every model-proposed value to its `ParameterSpec` bounds before reaching DSP.

`Swift 6` `SwiftUI` `AVFoundation` `Audio Unit` `Accelerate/vDSP` `Foundation Models`

### [Soredemo](https://github.com/soredemo-dev/soredemo) · *Open Source (MIT)*
Mac screen recorder that explains its edits and lets your own coding agent cut takes into launch videos ([soredemo.dev](https://soredemo.dev)).
- Records an accessibility observation log alongside video so cursor motion, zooms, and steps are derived from ground truth—every zoom states its reason and can be overridden.
- Integrates Claude Code and Codex via an Agent tab and read-only **CLI/MCP** server, landing every agent edit as a single named undo step. Zero third-party dependencies.

`Swift 6` `SwiftUI` `ScreenCaptureKit` `AVFoundation` `Metal` `MCP`

### [Volleyball Match Analysis](https://github.com/DL-Volleyball-Analysis/volleyball-analysis) · *NTOU CSE Capstone Silver Award*
Single-camera broadcast volleyball analysis pipeline—started as a senior capstone and rebuilt solo as versioned, cached research stages ([project site](https://dl-volleyball-analysis.github.io/volleyvision-website/)).
- Panning/zooming court registration (**0.10 m** median error), YOLO26s + BoT-SORT tracking (**IDF1 0.690 / HOTA 0.636** on SportsMOT), ball-weighted per-player action classification (**macro F1 0.303 → 0.678** on 16 unseen matches), rally detection (**F1 0.742**), and ballistic 3D ball flights.
- React + FastAPI match review web app with play-by-play filtering, 2D/3D tactics boards, and per-player statistics.

`Python` `PyTorch` `YOLO` `VballNet` `BoT-SORT` `OpenCV` `FastAPI` `React` `Docker`

### OffAir · *Independent Research*
Acoustic and evaluation audit of AI music detectors under real-world playback and compression.
- Audits 5 detectors (SpecTTTra, CLAP/MERT/MuQ-SVM, ArtifactNet) at a fixed 5% FPR across **19 processing and re-recording conditions** on **9,998** SONICS/FMA tracks and **672** deduplicated TikTok tracks.
- Shows algorithmic reverb underestimates physical rooms: across 40 measured rooms, detection spans **1.7%–98.2%** (tracking direct-to-reverberant ratio), while speaker filtering and ambient noise shift rates by < 2 pp.
- Exposes a format-shortcut failure when only human tracks are re-encoded (up to **91%** human false positives on MuQ-SVM), dropping to **1.2%–12.2%** once both classes are matched.

`Python` `PyTorch` `scikit-learn` `librosa`

### [ToneLeak](https://github.com/missing-fundamental/ToneLeak) · *Independent Research*
Counterfactual audit of source leakage in reference-conditioned guitar tone models ([overview](https://yujialiang.com/portfolio/toneleak)).
- Audits 2,040 published Fx embeddings (99.3% tone BA, 87.3% source-decodable) and shows training-time linear projection and DANN adversaries only hide linear views—dropping a linear probe to chance (42.5%) while an MLP probe still reads **94.2%** (DANN: **90.6%**).
- Reports preregistered negative results: per unit of embedding motion, source swaps behave like content swaps (**R ≈ 1.02**), with ~0.55 cents vibrato difference.

`Python` `PyTorch` `scikit-learn` `librosa` `NumPy`

### [oops](https://github.com/itsYoga/oops) · *Published on [crates.io](https://crates.io/crates/oops-sh)*
Copy-on-write CLI safety layer in Rust (`run`, `diff`, `undo`, `commit`) built for autonomous coding agents.
- Provides **O(1) undo** via rootless Linux OverlayFS in a nested user namespace and macOS APFS `clonefile` snapshots, refusing to run unsandboxed on unsupported platforms.

`Rust` `OverlayFS` `Linux Namespaces` `APFS`

---

## Open Source

- **[kubernetes/kubernetes](https://github.com/kubernetes/kubernetes)** — Fixed `CopyConfig` shallow-copying `ExecProvider` in `client-go` and a concurrent map write data race in `kubectl diff --prune`, with `-race` regression tests ([#144719](https://github.com/kubernetes/kubernetes/pull/144719), [#144721](https://github.com/kubernetes/kubernetes/pull/144721)).
- **[apple/container](https://github.com/apple/container)** — Fixed IPv4/IPv6 address family checking and rule deduplication in `PacketFilter` ([#2608](https://github.com/apple/container/pull/2608)).
- **[pytorch/pytorch](https://github.com/pytorch/pytorch)** — Fixed `heartbeat_timeout` parameter documentation mismatch in `torch.distributed.elastic` `create_handler` ([#210244](https://github.com/pytorch/pytorch/pull/210244)).
- **[huggingface/transformers](https://github.com/huggingface/transformers)** — Fixed six broken v5 migration guide examples across `WeightConverter`, `TokenizersBackend`, BPE initialization, `AutoImageProcessor.register`, and `transformers chat` ([#51807](https://github.com/huggingface/transformers/pull/51807)).

---

## Experience & Background

- **Teaching Assistant, Introduction to iOS Application Development** — National Taiwan Ocean University *(Sep. 2026 – Jan. 2027)*
- **AI Image Recognition Research Assistant** — ITRI, Electronic & Optoelectronic System Research Labs *(Jul. – Aug. 2025)*  
  Trained multi-task YOLOPX driving perception (**0.972** drivable-area mIoU, **0.793** lane mIoU, **0.838** mAP@0.5), extended the codebase (~1,900 lines), and owned edge deployment to NVIDIA Jetson Nano via pruning, ONNX, and TensorRT/PyCUDA (~15 FPS inference, ZMQ/ROS streaming).
- **Education**
  - M.S. in Computer Science and Information Engineering, National Cheng Kung University *(Incoming)*
  - B.S. in Computer Science and Engineering, National Taiwan Ocean University *(2022 – 2026)*

---

## Technical Stack

| Domain | Tools & Frameworks |
|---|---|
| **Languages** | Python, Swift, Rust, C++, Go, Verilog, TypeScript, Dart, SQL |
| **ML & Audio / Vision** | PyTorch, TensorFlow, OpenCV, ONNX Runtime, TensorRT, YOLO, scikit-learn, NumPy, librosa, ROS, Jetson Nano |
| **Apple Platforms** | Swift 6, SwiftUI, AVFoundation, Audio Unit, Accelerate/vDSP, ScreenCaptureKit, Core Image, Metal, Foundation Models, Vision |
| **Web & Infrastructure** | React, Next.js, FastAPI, Celery, Flutter, MCP, Docker, Redis, PostgreSQL, Firebase, GCP, GitHub Actions, pytest, SwiftPM |

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/itsYoga/itsyoga/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/itsYoga/itsyoga/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub contribution grid snake animation" src="https://raw.githubusercontent.com/itsYoga/itsyoga/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

<sub>Outside of code: <a href="https://yujialiang.com/photography">photography</a> (darkroom officer at NTUPhoto), volleyball, guitar, and scuba diving.</sub>
