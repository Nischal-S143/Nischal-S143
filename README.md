<p align="center">
  <img src="./assets/vision.svg" width="100%" alt="Nischal Saxena — Computer vision, AI systems and open source" />
</p>

<p align="center">
  <b>CSE (AI/ML) undergraduate · Research intern · Open-source contributor</b><br/>
  I build and benchmark computer vision, machine learning and full-stack AI systems.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/saxenanischal/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:nischalsaxena02@gmail.com"><img src="https://img.shields.io/badge/Email-263449?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/pulls?q=is%3Apr+author%3ANischal-S143+is%3Apublic"><img src="https://img.shields.io/badge/Open_source-Pull_requests-238636?style=flat-square&logo=github&logoColor=white" alt="Public pull requests" /></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/Nischal-S143/space-shooter/main/assets/space-shooter.gif" />
</p>

## Open source

I contribute to [**Kornia**](https://github.com/kornia/kornia-rs), a Rust computer vision library, with a focus on GPU acceleration, numerical correctness, image processing and regression testing.

| **15 merged PRs** | **2 open PRs** | **18 submitted PRs** |
| :---: | :---: | :---: |
| [Merged contributions](https://github.com/kornia/kornia-rs/pulls?q=is%3Apr+author%3ANischal-S143+is%3Amerged) | [Current work](https://github.com/kornia/kornia-rs/pulls?q=is%3Apr+author%3ANischal-S143+is%3Aopen) | [All Kornia PRs](https://github.com/kornia/kornia-rs/pulls?q=is%3Apr+author%3ANischal-S143) |

<sub>Kornia contribution counts verified 27 December 2026.</sub>

### Selected contributions

| Area | Contribution | Status |
| --- | --- | --- |
| CUDA / optical flow | [Fixed-point Lucas–Kanade image pyramids](https://github.com/kornia/kornia-rs/pull/2054) | Merged |
| GPU image processing | [Grayscale and RGBA CUDA remap, CPU border parity](https://github.com/kornia/kornia-rs/pull/2028) | Merged |
| GPU image processing | [Bayer border correctness for thin images](https://github.com/kornia/kornia-rs/pull/2020) | Merged |
| Numerical computing | [Double-precision SVD convergence](https://github.com/kornia/kornia-rs/pull/1922) | Merged |
| 3D vision | [Orbital and rig reconstruction presets](https://github.com/kornia/kornia-rs/pull/1789) | Merged |
| Image codecs | [OpenEXR RGB reader](https://github.com/kornia/kornia-rs/pull/1717) | Merged |
| CUDA / optical flow | [Sparse fixed-point Lucas–Kanade tracking](https://github.com/kornia/kornia-rs/pull/2063) | Open |
| SIMD / numerical safety | [Wide-window fixed-point LK overflow fix](https://github.com/kornia/kornia-rs/pull/2075) | Open |

<details>
<summary><b>More open-source contributions</b></summary>

| Contribution | Status |
| --- | --- |
| [Empty-image spatial padding](https://github.com/kornia/kornia-rs/pull/1991) | Merged |
| [Bilateral filter NaN validation](https://github.com/kornia/kornia-rs/pull/1968) | Merged |
| [Shared CUDA and VPI correctness helpers](https://github.com/kornia/kornia-rs/pull/1935) | Merged |
| [AprilTag size validation for reconstruction](https://github.com/kornia/kornia-rs/pull/1772) | Merged |
| [Explicit Rust unsafe operations in AprilTag](https://github.com/kornia/kornia-rs/pull/1663) | Merged |
| [CUDA SIFT documentation](https://github.com/kornia/kornia-rs/pull/1654) | Merged |
| [Contour grayscale conversion](https://github.com/kornia/kornia-rs/pull/1577) | Merged |
| [16-bit PNG decoder regression tests](https://github.com/kornia/kornia-rs/pull/1561) | Merged |
| [Python bindings flip tests](https://github.com/kornia/kornia-rs/pull/1535) | Merged |
| [H.264 encoder dependency documentation](https://github.com/kornia/kornia-rs/pull/1655) | Closed |
| [JdeRobot RoboticsAcademy — Real Drone Tello exercise catalog](https://github.com/JdeRobot/RoboticsAcademy/pull/4160) | Closed |
| [Smartshop — UI/UX improvements](https://github.com/akshat-gupta-111/smartshop/pull/1) | Merged |

</details>

## Benchmarks & engineering evidence

<table>
<tr>
<td width="33%" valign="top">

**15.8×**

**Faster pyramid construction**

8.596 → 0.545 ms

1080p fixed-point LK pyramid with derivatives. CPU versus CUDA, device-resident input.

[Merged PR #2054](https://github.com/kornia/kornia-rs/pull/2054#benchmarks)

</td>
<td width="33%" valign="top">

**5.59×**

**Faster end-to-end tracking**

6.368 → 1.140 ms

1080p, 100 points. Includes both image uploads, pyramid construction and tracking.

[Open PR #2063](https://github.com/kornia/kornia-rs/pull/2063#benchmarks)

</td>
<td width="33%" valign="top">

**6,100 / 6,100**

**Bit-for-bit tracking parity**

12 benchmark cases

Tracking positions, status and errors matched the CPU reference on this test matrix.

[Open PR #2063](https://github.com/kornia/kornia-rs/pull/2063)

</td>
</tr>
</table>

| Additional validation | Result | Evidence |
| --- | --- | --- |
| RGB CUDA remap | Largest relative timing change **0.21%** across original RGB benchmark cases | [PR #2028](https://github.com/kornia/kornia-rs/pull/2028#benchmarks) |
| CUDA Bayer conversion | **0 / 632** mismatches against CPU in a separate comparison matrix | [PR #2020](https://github.com/kornia/kornia-rs/pull/2020) |
| Two-tower video retrieval | **24.86% Recall@50** vs. 22.74% popularity baseline (+2.12 percentage points) | [KuaiRec benchmark](https://github.com/Nischal-S143/Two-tower-video-recommender#kuairec-benchmark) |

<sub>GPU timings are local measurements on an NVIDIA RTX 3050 Laptop GPU versus an Intel Core i5-12450H for the optical-flow comparisons. Pyramid timing excludes upload, first-use compilation and tracking. Tracking timing is from an open PR and varies across runs. The video retrieval benchmark is offline. Linked reports contain setup, methodology, limitations and reproducibility details.</sub>

## Selected projects

| Project | What it does | Technologies |
| --- | --- | --- |
| [**Two-tower video recommender**](https://github.com/Nischal-S143/Two-tower-video-recommender) | Personalized retrieval evaluated on KuaiRec with 846,414 distinct positive training pairs | PyTorch · embeddings · retrieval |
| [**EnterpriseRAG**](https://github.com/Nischal-S143/EnterpriseRAG) | Knowledge retrieval, document Q&A, citations and role-based access control | FastAPI · Next.js · FAISS · Gemini |
| [**Chakravyuh**](https://github.com/Nischal-S143/Chakravyuh) | Honeypot system for analyzing intrusions and presenting threat intelligence | Python · security · full-stack |
| [**LUMO**](https://github.com/Nischal-S143/LUMO) | AI-assisted internship discovery, resume parsing and interview preparation | Django · Python · Gemini |
| [**Voice agent backend**](https://github.com/Nischal-S143/voice_agent) | Lead capture, scheduled callbacks and WhatsApp follow-ups | FastAPI · Sarvam · Whapi |
| [**CreatorOS**](https://github.com/Nischal-S143/Creator-OS) | Multi-tenant foundation for an AI marketing platform; agent features planned | FastAPI · Next.js · YugabyteDB |

## Research & experience

**Research Intern · IIIT Guwahati**  
Investigated machine learning surrogates for MOSFET electrical characteristics using TCAD-generated data, focusing on LightGBM for faster prediction.

**AI-based Project Management System Intern · GLA University**  
Worked on an AI-enabled university project management platform supporting students, mentors and evaluation workflows.

**AI Intern · SkillCred**  
Worked on practical AI, machine learning and natural language processing applications.

**B.Tech Computer Science (AI/ML) · GLA University**  
Third-year undergraduate · CGPA 8.01

## Achievements

- **2nd Runner-up — VisionX 8-Hour Hackathon**, Hack4Tech Club, for [Chakravyuh](https://github.com/Nischal-S143/Chakravyuh).
- **Smart India Hackathon 2026 — internal shortlist**, for SpillTrace, an oil-spill detection and vessel-attribution project.
- **Microsoft Certified: Azure Fundamentals (AZ-900)** — 814/1000.
- **National-level swimming runner-up.**
- Participated in HackCBS 8.0 and an AI/ML workshop by IIT Kanpur TechGyaan.

## Engineering toolkit

| Domain | Tools |
| --- | --- |
| Computer vision & GPU | Rust · CUDA · OpenCV · Kornia · NumPy |
| Machine learning | PyTorch · TensorFlow · LightGBM · scikit-learn · FAISS |
| Backend & data | Python · FastAPI · Django · Node.js · SQL · PostgreSQL · MongoDB |
| Frontend | TypeScript · JavaScript · Next.js · React · Tailwind CSS |
| Development | Git · Linux · Docker · AWS · Azure · GitHub Actions |

## GitHub activity

<p align="center">
  <a href="https://github.com/Nischal-S143"><img width="49%" alt="GitHub statistics" src="https://github-readme-stats.vercel.app/api?username=Nischal-S143&show_icons=true&hide_border=true&theme=transparent" /></a>
  <a href="https://github.com/Nischal-S143"><img width="49%" alt="GitHub contribution streak" src="https://nirzak-streak-stats.vercel.app/?user=Nischal-S143&hide_border=true&theme=transparent" /></a>
</p>

<p align="center">
  <a href="https://github.com/Nischal-S143"><img width="52%" alt="Most used programming languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nischal-S143&layout=compact&hide_border=true&theme=transparent" /></a>
</p>

---

<p align="center"><a href="https://www.linkedin.com/in/saxenanischal/">LinkedIn</a> · <a href="mailto:nischalsaxena02@gmail.com">Email</a> · <a href="https://github.com/Nischal-S143?tab=repositories">All repositories</a></p>
