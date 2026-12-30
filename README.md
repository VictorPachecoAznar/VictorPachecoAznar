<div align="center">

<img src="assets/banner.gif" width="520" alt="Semantic features of a garden scene, rendered from a radiance mesh">

# Víctor Pacheco Aznar

<a href="https://github.com/VictorPachecoAznar"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=1772D0&center=true&vCenter=true&width=520&lines=MSc+Geomatics+%40+ETH+Z%C3%BCrich;3D+vision+%C2%B7+radiance+fields;Remote+sensing+%C2%B7+aerial+imagery;Turning+sensor+data+into+3D+understanding" alt="MSc Geomatics @ ETH Zürich · 3D vision · remote sensing"></a>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/victor-pacheco-aznar/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vpachecoaznar@gmail.com)
![Zürich](https://img.shields.io/badge/Z%C3%BCrich,_CH-3D444D?style=for-the-badge&logo=googlemaps&logoColor=white)

</div>

---

👋 Hi, I'm Víctor. I'm drawn to problems where sensor data becomes something you can actually interpret — usually in 3D, somewhere between vision, remote sensing, and ML.

Right now I'm doing my MSc in Geomatics at ETH Zürich, focused on remote sensing and 3D vision, and I work as a research assistant in Prof. Konrad Schindler's lab on Gaussian splatting and surface reconstruction 🔬
Before that I finished my BSc at UPC, where I graduated top of my cohort 🥇. I enjoy research that doesn't just stay in a notebook, but becomes clean, reproducible code that others can pick up and use.

🚀 My current interests lie in **computer vision · 3D perception · remote sensing · drones & autonomy.**

## 🛰️ Featured work

### Open-Vocabulary 3D Segmentation of Radiance Meshes
*MSc semester project, ETH Zürich (Photogrammetry & Remote Sensing Lab)*

Building on [Radiance Meshes](https://github.com/half-potato/radiance_meshes) for the 3D reconstruction, I trained
semantic features on top of it: a frozen 2D vision-language teacher (CLIP, via AMRADIO) distilled into the
tetrahedral mesh. Then I tested whether the distilled features stay consistent across views and
form meaningful 3D regions. The 3D student ends up **more view-consistent than the 2D teacher
it learned from** (mean cosine 0.889 → 0.994): the tetrahedral structure acts as a geometry-aware prior.

Evaluated on the NeRF *Garden* scene over 116k matched keypoints and ~13M tetrahedra.

→ **[Project page](https://victorpachecoaznar.github.io/RadianceM_3DSemSeg/)** · **[Report](https://ethz.ch/content/dam/ethz/special-interest/baug/igp/photogrammetry-remote-sensing-dam/documents/pdf/Student_Theses/2026/vpacheco_radiance_meshes.pdf)**

### Evaluation of Automated Segmentation Methods on Orthophotos of the Port of Barcelona
*Bachelor's thesis · Port de Barcelona × UPC · graded 10/10 with honours, best individual AI project at UPC-EPSEB* 🏆

An open-source Python library (`apb_spatial_computer_vision`) for text-prompted segmentation
of large aerial images: **Grounding DINO** turns text into bounding boxes, **SAM** turns boxes into masks,
and spatial SQL in **DuckDB** cleans up the results. Image pyramids are built with **GDAL** in parallel.
Packaged with Conda environments, a PyPI release, CI/CD and MkDocs documentation.

→ **[Thesis](https://hdl.handle.net/2117/456055)** · **[Code](https://github.com/VictorPachecoAznar/TFG)** · **[Documentation](https://victorpachecoaznar.github.io/TFG/)**

## 🧰 Tech stack

**Languages**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-E16737?style=flat-square)

**ML / Computer vision**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Weights & Biases](https://img.shields.io/badge/Weights_%26_Biases-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black)
![RAPIDS](https://img.shields.io/badge/RAPIDS-7400B8?style=flat-square&logo=nvidia&logoColor=white)

**Geospatial & 3D**<br>
![GDAL](https://img.shields.io/badge/GDAL-5CAE58?style=flat-square&logo=osgeo&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![Photogrammetry](https://img.shields.io/badge/Photogrammetry-3D444D?style=flat-square)
![LiDAR](https://img.shields.io/badge/LiDAR_%2F_point_clouds-3D444D?style=flat-square)
![NeRF](https://img.shields.io/badge/NeRF_%2F_radiance_fields-3D444D?style=flat-square)
![Gaussian splatting](https://img.shields.io/badge/Gaussian_splatting-3D444D?style=flat-square)
![SLAM](https://img.shields.io/badge/SLAM-3D444D?style=flat-square)

**Infrastructure**<br>
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![HPC](https://img.shields.io/badge/HPC-3D444D?style=flat-square)
![Docker](https://img.shields.io/badge/Docker_%2F_Apptainer-2496ED?style=flat-square&logo=docker&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white)

## 🎓 Education

- **MSc Geomatics**, ETH Zürich — remote sensing, photogrammetry, 3D vision *(2025–present)*
- **BSc Geoinformation & Geomatics Engineering**, UPC — **rank 1 of cohort**, 8.72/10 *(2021–2025)*

## 🌍 Languages

I'm a language enthusiast and currently study multiple languages:

<img src="https://flagcdn.com/es.svg" width="22" alt="ES"> Catalan & Spanish (native) · <img src="https://flagcdn.com/gb.svg" width="22" alt="EN"> English (C2, CPE) · <img src="https://flagcdn.com/de.svg" width="22" alt="DE"> German (C1) · <img src="https://flagcdn.com/fr.svg" width="22" alt="FR"> French & <img src="https://flagcdn.com/it.svg" width="22" alt="IT"> Italian (advanced) · <img src="https://flagcdn.com/cn.svg" width="22" alt="ZH"> Chinese (lower intermediate)
