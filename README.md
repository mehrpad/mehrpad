<div align="center">

# Mehrpad Monajem

**Researcher in Machine Learning, Scientific Computing and Research Software**

I build machine learning models and software systems for large-scale scientific data.

[Google Scholar](https://scholar.google.com/citations?user=ifgg2YAAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/mehrpad/) · [Email](mailto:mehrpad.monajem@gmail.com)

</div>

---

## About

I am a computational scientist at Friedrich-Alexander-Universität Erlangen-Nürnberg (FAU), with more than seven years of experience in machine learning research and scientific software.

My main work is deep learning on 3D point clouds, GPU computing and end-to-end data systems. The main application is **atom probe tomography (APT)**, a microscopy technique that maps materials in 3D, atom by atom, and produces datasets of millions of atoms. My work covers instrument control, data acquisition, calibration, simulation, 3D reconstruction and neural network training.

I also work with **language models**: I fine-tune embedding and reranking models for scientific literature search, and earlier co-authored a [paper on sentiment prediction](https://doi.org/10.1109/ICSC50631.2021.00068).

---

## Featured Projects

### [PyCCAPT](https://github.com/mehrpad/pyccapt): run an atom probe and calibrate its data
An open-source Python package that covers an APT experiment from instrument control and data acquisition to calibration, reconstruction and visualization. Developed and validated on FAU's OXCART atom probe, and designed to be adapted to other instruments.

[Documentation](https://pyccapt.readthedocs.io/en/latest/) · [PyPI](https://pypi.org/project/pyccapt/) · [Paper](https://doi.org/10.1002/jemt.70011)

### [MicroSegAPT](https://github.com/mehrpad/MicroSegAPT): find microstructure in atom probe data with deep learning
A compact point–voxel neural network that labels every ion in a 3D reconstruction, identifying precipitates, chemically ordered regions, solute clusters and phase boundaries. It works from ion positions and the mass spectrum alone, without a manually prepared range file or element list.

[Paper (arXiv)](https://arxiv.org/abs/2612.37851)

### [Literature Search for Language Models](https://github.com/mehrpad/MSEI_mcp_server): answer research questions from real papers
A retrieval server that gives AI assistants access to a research group's publications, returning source passages, tables, figures and citations. Built on the Model Context Protocol (MCP) and the Qdrant vector database; the server code is public. In separate ongoing work, I adapt Qwen3-VL embedding and reranking models (2B and 8B) to materials science text and figures, using LoRA fine-tuning and knowledge distillation.

### Laboratory automation

- **[TDS Data Acquisition](https://github.com/mehrpad/TDS-data-acquisition)**: desktop software that runs temperature-programmed resistivity experiments, controlling the power supply and logging data live.
- **[PT100 Heating Stage Controller](https://github.com/mehrpad/pt100-temperature-control-heating-stage)**: a standalone Arduino controller that holds a laboratory heating stage at its target temperature, with PID control and SD-card logging.
- **[OXCART Transfer Arm](https://github.com/mehrpad/oxcart-transfer-arm)**: Arduino control for the sample transfer arm in the OXCART atom probe's buffer chamber.

---

## Experience

**Research Associate, FAU Erlangen-Nürnberg** · 2026 – present  
Research software and laboratory data infrastructure within NFDI-MatWerk: instrument connectivity, automated metadata capture, FAIR research data and language-model-based literature search.

**Doctoral Researcher, FAU Erlangen-Nürnberg** · 2021 – 2026  
Computational and instrumentation methods for quantitative atom probe tomography, including PyCCAPT, GPU data pipelines, physics-based simulation and machine learning for 3D reconstruction. *Defense pending.*

**Research Assistant in Machine Learning, Fraunhofer IIS** · 2019 – 2021  
Deep learning for novel view synthesis and stereo vision, with training environments on Google Kubernetes Engine.

---

## Core Technologies

Python · C/C++ · CUDA · PyTorch · JAX · Hugging Face · Qdrant · Docker · Kubernetes · Slurm · Linux · CI/CD

---

## Contact

I am happy to hear about research and engineering positions, collaborations and software projects: [mehrpad.monajem@gmail.com](mailto:mehrpad.monajem@gmail.com)

My publications are on [Google Scholar](https://scholar.google.com/citations?user=ifgg2YAAAAAJ&hl=en).
