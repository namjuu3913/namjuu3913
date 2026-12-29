<div align="center">

# Justin (JunHyeok Choi)

**Systems & Local AI Infrastructure Engineer**  
Building low-latency local inference pipelines, C++/CUDA systems, and on-prem multi-node clusters in Vancouver, BC.

<p>
  <a href="https://justin.reminh.com">
    <img src="https://img.shields.io/badge/Portfolio-18181b?style=flat-square&logo=cloudflarepages&logoColor=38bdf8" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/justinchoi3913">
    <img src="https://img.shields.io/badge/LinkedIn-18181b?style=flat-square&logo=linkedin&logoColor=38bdf8" alt="LinkedIn" />
  </a>
  <a href="https://www.youtube.com/@JChoiDev">
    <img src="https://img.shields.io/badge/YouTube-18181b?style=flat-square&logo=youtube&logoColor=f43f5e" alt="YouTube" />
  </a>
</p>

</div>

---

### Featured Demos

<table>
  <tr>
    <td width="33%" align="center">
      <a href="https://www.youtube.com/watch?v=4zXmSKqgxSU">
        <img src="https://img.youtube.com/vi/4zXmSKqgxSU/hqdefault.jpg" alt="deltaAnima voice chat and barge-in demo" width="100%" />
      </a>
      <br />
      <b>deltaAnima — Voice & Barge-in</b><br />
      <sub><code>1.43s</code> p50 E2E · <code>105ms</code> TTFT · 100% Local</sub>
    </td>
    <td width="33%" align="center">
      <a href="https://www.youtube.com/watch?v=Mw141ns6UOw">
        <img src="https://img.youtube.com/vi/Mw141ns6UOw/hqdefault.jpg" alt="deltaAnima autonomous Library of Ruina MCP gameplay" width="100%" />
      </a>
      <br />
      <b>deltaAnima — MCP Autoplay</b><br />
      <sub><i>Library of Ruina</i> state polling & live commentary</sub>
    </td>
    <td width="33%" align="center">
      <a href="https://www.youtube.com/watch?v=LlMkRJD6vBc">
        <img src="https://img.youtube.com/vi/LlMkRJD6vBc/hqdefault.jpg" alt="deltaAuxReflex VR mecha sim with local AI copilot" width="100%" />
      </a>
      <br />
      <b>deltaAuxReflex — VR AI Copilot</b><br />
      <sub>Voice HUD · Sub-100ms <code>OpenDecider</code> evasion</sub>
    </td>
  </tr>
</table>

---

### Selected Projects

| Project | Focus | Highlights |
|---|---|---|
| **[deltaAnima](https://github.com/deltaAnima/deltaAnima_V3)** | Local 3D Voice AI & Agent | Multi-node pipeline (`SGLang`, custom STT/TTS, `C++20` SIMD emotion engine, `FAISS/Redis` RAG, MCP gameplay). Measured `1,432ms` p50 E2E voice latency. |
| **[SeePlusPlus](https://github.com/deltaAnima/SeePlusPlus)** & **[CUDA ANN](https://github.com/namjuu3913/number-recognition-ANN-with-CUDA-prac)** | Low-Level C++ & CUDA | `AVX2/AVX-512` SIMD, 64B cache-line alignment, zero-copy FFmpeg C API, `pybind11`, and a raw `CUDA C++` neural network built from scratch. |
| **[deltaAuxReflex](https://github.com/namjuu3913/deltaAuxReflex)** | VR Mecha Sim & BCI | Open-source (`Apache-2.0`) Unity VR 6DoF combat sim integrating a DIY 8-channel `OpenBCI/ESP32-S3` EEG pipeline and `OpenDecider` logic. |
| **[On-Prem AI Homelab](https://justin.reminh.com)** | Infrastructure & NetSec | Multi-node `VMware ESXi 8.0` / `Proxmox` / `K8s` cluster (`RTX 5090`, `2x 3090`, `3050`) behind `FortiGate 60F` & segmented `Cisco` VLANs. |

---

### Core Stack

| Area | Technologies |
|---|---|
| **Languages** | `C++17/20/23` · `CUDA` · `Python` · `Rust` · `C#` |
| **AI & Low-Level** | `SGLang` · `llama.cpp` · `FAISS` · `Redis` · `FastMCP` · `pybind11` · `AVX2 / AVX-512` |
| **Infra & Tools** | `Ubuntu Linux` · `Docker` · `Kubernetes` · `VMware ESXi / vCenter` · `Unity 3D` · `Neovim` |

### Highlights
- **Security & Reversing:** CyberSci 2026 regional competitor (reversing & hardware specialist); NCL team top 9% (`305 / 3,638` teams).
- **Bare-Metal Optimization:** Migrated local TTS inference from WSL2 to bare-metal Ubuntu Linux for a `3x` speedup.
