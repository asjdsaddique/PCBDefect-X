<!-- Template note: same layout as VIRO_README.md. Search for "EDIT:" for the spots that need your repo-specific details. -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050816,50:0E7490,100:7E22CE&height=190&section=header&text=PCBDefect-X&fontSize=58&fontColor=FFFFFF&animation=fadeIn&fontAlignY=36&desc=Deep%20Learning%20PCB%20Defect%20Detection%20%C2%B7%20RF-DETR%20%C2%B7%20ONNX%20%C2%B7%20TensorRT&descAlignY=58&descSize=16" width="100%" alt="PCBDefect-X banner" />

<a href="https://pcb-defect-x.vercel.app">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=3000&pause=900&color=22D3EE&center=true&vCenter=true&width=900&lines=Finds+and+localizes+PCB+manufacturing+defects;RF-DETR+Nano+trained+on+DeepPCB;78.8%25+mAP%4050+on+366+held-out+images;Deployed+with+ONNX+Runtime+and+TensorRT+FP16" alt="Typing SVG" />
</a>

<br/>

<a href="https://pcb-defect-x.vercel.app"><img src="https://img.shields.io/badge/%F0%9F%8C%90%20Live%20demo-pcb--defect--x-22D3EE?style=for-the-badge&labelColor=050816" alt="Live demo" /></a>
<a href="https://pcb-defect-x.vercel.app/research"><img src="https://img.shields.io/badge/%F0%9F%93%84%20Research-page-7E22CE?style=for-the-badge&labelColor=050816" alt="Research page" /></a>
<a href="https://github.com/AsjidSiddique/PCBDefect-X"><img src="https://img.shields.io/badge/Source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source" /></a>
<a href="https://asjid-siddique-chi.vercel.app/projects/pcbdefect-x"><img src="https://img.shields.io/badge/Portfolio-case%20study-050816?style=for-the-badge&logo=vercel&logoColor=22D3EE" alt="Portfolio case study" /></a>

<br/>

<img src="https://skillicons.dev/icons?i=python,pytorch,opencv,numpy,pandas,fastapi,nextjs,vercel,git&theme=dark" alt="Tools" />
<br/>
<img src="https://img.shields.io/badge/RF--DETR_Nano-22D3EE?style=flat-square" alt="RF-DETR" />
<img src="https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime" />
<img src="https://img.shields.io/badge/TensorRT_FP16-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="TensorRT" />
<img src="https://img.shields.io/github/last-commit/AsjidSiddique/PCBDefect-X?style=flat-square&color=0E7490" alt="Last commit" />

</div>

---

## 🧭 About

**PCBDefect-X** is an end-to-end computer-vision system that **detects and localizes manufacturing defects on printed circuit boards** from a single image. It is built on the **DeepPCB** dataset with an **RF-DETR Nano** detector — and goes beyond a notebook: reproducible data pipeline, rigorous held-out evaluation, optimized inference, and a live demo.

---

## 🏆 Results (held-out test set)

<div align="center">

| Test images | Defect classes | mAP@50 | mAP@50:95 | Precision | Recall | F1 |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **366** | **6** | **78.8%** | **39.3%** | **90.0%** | **74.8%** | **81.4%** |

</div>

> Precision / recall / F1 are reported at the selected operating threshold. All numbers come from a test split never used for training or model selection.

---

## ✨ Highlights

- 🔬 **Reproducible pipeline** — deterministic dataset conversion, fixed train/val/test splits, preprocessing, augmentation and config management
- 🎯 **Object detection** — RF-DETR Nano localizes defects across 6 classes (open, short, mousebite, spur, pin-hole, spurious copper)
- ⚡ **Optimized inference** — exported to **ONNX Runtime** and **TensorRT FP16**, with **parity validation** against the original model and deployment **smoke checks**
- 🌐 **Live demo** — FastAPI inference service behind a Next.js front end
- 📄 **Research write-up** — methodology and results on the [research page](https://pcb-defect-x.vercel.app/research)

---

## 🏗️ Pipeline

```mermaid
flowchart LR
    A[(DeepPCB<br/>raw data)] --> B[Deterministic<br/>conversion]
    B --> C[Train / val / test<br/>split]
    C --> D[Preprocess +<br/>augment]
    D --> E[Train<br/>RF-DETR Nano]
    E --> F{{Evaluate on<br/>366 held-out images}}
    E --> G[Export<br/>ONNX]
    G --> H[TensorRT<br/>FP16]
    G --> I[Parity validation<br/>+ smoke checks]
    H --> I
    I --> J[FastAPI<br/>inference]
    J --> K([Next.js<br/>live demo])
```

---

## 🤖 Models & formats used

| Model / format | Type | Role in the project |
|---|---|---|
| **RF-DETR Nano** | Real-time DETR-family transformer object detector | The detection model — trained on DeepPCB and evaluated on the 366-image held-out test set |
| **ONNX** | Portable model format | Export of the trained detector; **parity-validated** against the original PyTorch outputs |
| **ONNX Runtime** | Inference engine | Backs the live demo / FastAPI service |
| **TensorRT (FP16)** | GPU-optimized engine | Faster half-precision inference path, with parity validation and deployment **smoke checks** |

**Dataset:** DeepPCB · **6 defect classes** · **Metrics:** mAP@50, mAP@50:95, precision, recall, F1

---

## 🧰 Tech stack

| Area | Tools |
|---|---|
| Language & ML | Python · PyTorch · NumPy · Pandas |
| Detection | RF-DETR Nano |
| Vision | OpenCV |
| Deployment | ONNX Runtime · TensorRT (FP16) |
| Serving | FastAPI |
| Front end | Next.js · Vercel |

---

## 🚀 Getting started

```bash
git clone https://github.com/AsjidSiddique/PCBDefect-X.git
cd PCBDefect-X
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt                       # EDIT: your requirements file
```

```bash
# EDIT: replace with your real entry points / scripts
python scripts/prepare_data.py      # convert + split DeepPCB
python scripts/train.py             # train RF-DETR Nano
python scripts/evaluate.py          # metrics on the held-out test set
python scripts/export_onnx.py       # ONNX export + parity check
uvicorn api.main:app --reload       # FastAPI inference service
```

---

## 🗂️ Project structure

<!-- EDIT: paste the output of `tree -L 2 -I "node_modules|.venv|__pycache__"` -->

```text
PCBDefect-X/
├── data/          # DeepPCB conversion + splits
├── src/           # training, evaluation, inference
├── api/           # FastAPI service
├── web/           # Next.js front end
└── docs/          # figures and results
```

---

## ⚠️ Notes & limitations

- Evaluated on **DeepPCB** only; performance on other boards, lighting or camera setups is untested.
- mAP@50:95 (39.3%) is notably lower than mAP@50 (78.8%), meaning localization is good but tight-box precision has room to improve — a clear direction for future work.

---

## 🔗 Links

| | |
|---|---|
| **🌐 Live demo** | [pcb-defect-x.vercel.app](https://pcb-defect-x.vercel.app) |
| **💻 Source code** | [github.com/AsjidSiddique/PCBDefect-X](https://github.com/AsjidSiddique/PCBDefect-X) |
| **📄 Research page** | [pcb-defect-x.vercel.app/research](https://pcb-defect-x.vercel.app/research) |
| **🗂️ Portfolio case study** | [asjid-siddique-chi.vercel.app/projects/pcbdefect-x](https://asjid-siddique-chi.vercel.app/projects/pcbdefect-x) |
| **🧑‍💻 My portfolio** | [asjid-siddique-chi.vercel.app](https://asjid-siddique-chi.vercel.app) |
| **📑 Resume** | [asjid-siddique-chi.vercel.app/resume](https://asjid-siddique-chi.vercel.app/resume) |
| **💼 LinkedIn** | [linkedin.com/in/asjidsiddique469](https://www.linkedin.com/in/asjidsiddique469/) |
| **🐙 GitHub profile** | [github.com/AsjidSiddique](https://github.com/AsjidSiddique) |

### 🚀 More projects

| Project | What it is | Source | Portfolio |
|---|---|---|---|
| **FraudShield** | Explainable fraud detection | [GitHub](https://github.com/AsjidSiddique/Fraudshield) | [Case study](https://asjid-siddique-chi.vercel.app/projects/fraudshield) |
| **Viro.pk** | Production e-commerce platform | [GitHub](https://github.com/AsjidSiddique/VIRO) | [Case study](https://asjid-siddique-chi.vercel.app/projects/viro) |
| **OS Kernel Simulator** | CPU scheduling & paging simulator | [GitHub](https://github.com/AsjidSiddique/OS-Kernel-Simulator) | [Case study](https://asjid-siddique-chi.vercel.app/projects/os-kernel-simulator) |

---

## 👨‍💻 Author

<div align="center">

**Asjid Siddique** — Software Engineering student @ NUST · Building toward AI/ML research

<a href="https://asjid-siddique-chi.vercel.app"><img src="https://img.shields.io/badge/Portfolio-050816?style=for-the-badge&logo=vercel&logoColor=22D3EE" alt="Portfolio" /></a>
<a href="https://github.com/AsjidSiddique"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://www.linkedin.com/in/asjidsiddique469/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:asjadsaddique4@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

<br/><br/>

⭐ If you find this useful, a star on the repo means a lot.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7E22CE,50:0E7490,100:050816&height=110&section=footer" width="100%" alt="footer" />

</div>
