<!-- # MRSplotter -->


[![DOI](https://img.shields.io/badge/DOI-10.5281/zenodo.24195226-383B96?style=for-the-badge)](https://doi.org/10.5281/zenodo.24195226)[![Documentation](https://img.shields.io/badge/Docs-Read_the_Docs-383B96?style=for-the-badge&logo=readthedocs&logoColor=white)](https://mrsplotter.readthedocs.io)


<h1><img src="resources/icon-512x512.png" alt="MRS Plotter Logo" height="60" style="vertical-align: middle;"> MRSplotter</h1>


<!-- <h1><img src="resources\icon-512x512.png" alt="MRS Plotter Logo" height="150" style="vertical-align: middle;"> </h1> -->

Open source software for visualizing and generating publication-ready plots from processed <sup>1</sup>H magnetic resonance spectroscopy data.

### License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for full details.

 
## Overview

MRSplotter is a specialized software tool designed for visualizing magnetic resonance spectroscopy data and generating publication-quality figures from various file formats. The application accommodates both single-voxel and multivoxel spectral data files. Users can view and edit the data and subsequently export it in CSV or standardized XML format. This workflow enables modifications, such as adding missing information, before using the files for plotting. MRSplotter produces a range of plot types, including subplots and overlaid spectra, and exports figures suitable for both publication and presentation.

<h1><img src="resources/GUI.png" alt="MRS Plotter GUI" height="440" style="vertical-align: middle;"> </h1> 

*Full software documentation is available at [mrsplotter.readthedocs.io](https://mrsplotter.readthedocs.io).*

## Windows Installation

Download the latest release from the GitHub releases page. Extract the contents of the ZIP file to a desired location on your computer. Navigate to the extracted folder and run `MRSplotter.exe` to launch the application.

[![Download](https://img.shields.io/badge/Download_Latest_Release-383B96?style=for-the-badge)](https://github.com/lilively/MRSplotter/releases/latest)


## Installation from Source
The software can also be run from source using Python. Ensure you have Python 3.8 or higher installed. The simplest way to obtain the program is downloading the source code as a ZIP file from this repository and extracting it, or cloning with git.

Clone the repository from GitHub to your local machine:
```bash
git clone https://github.com/lilively/MRSplotter
```
Navigate to the project directory and run the main script:
```bash
python main.py
```


## Requirements

### System Requirements
- **Operating System:** Windows 10 or 11 (may work on Windows 7/8)
- **RAM:** 4GB minimum, 8GB+ recommended for larger datasets
- **Disk Space:** 200MB minimum
- **Permissions:** Write access for saving plots

### For Python Installation

**Python 3.8+** with the following packages (see [requirements.txt](requirements.txt)):
- PyQt6 >= 6.4.0
- matplotlib >= 3.5.0
- numpy >= 1.21.0
- pandas >= 1.3.0
- regex >= 2022.1.18
- openpyxl >=3.1.0

Install dependencies:
```bash
pip install -r requirements.txt
```
## How to Cite
 
If you use MRSplotter in your research, please cite it. Citation metadata are provided in [CITATION.cff](CITATION.cff); on GitHub you can also use the **"Cite this repository"** button in the sidebar to copy the reference in APA or BibTeX format.
 
The DOI below always points to the latest release. To cite the exact version you used, take its DOI from the [Zenodo record](https://doi.org/10.5281/zenodo.18186303).
 
> Tóth, L., & Julià-Sapé, M. (2026). *MRSplotter* [Computer software]. https://doi.org/10.5281/zenodo.18186303
 
```bibtex
@software{toth_mrsplotter_2026,
  author  = {Tóth, Lili and Julià-Sapé, Margarida},
  title   = {MRSplotter},
  year    = {2026},
  doi     = {10.5281/zenodo.18186303},
  url     = {https://github.com/lilively/MRSplotter}
}
```


## Funding and Acknowledgments

This software was developed at the **Metabolomics and Imaging Data Lab (MIDAlab)** within the **Institut de Biotecnologia i de Biomedicina (IBB)** at the **Universitat Autònoma de Barcelona (UAB)**.

### Academic Affiliations & Supervision
* **PhD Researcher:** **Lili Tóth** 
  * *Affiliation:* Department of Biochemistry and Molecular Biology, Faculty of Biosciences, Universitat Autònoma de Barcelona.
  * *Fellowship:* Recipient of the **B21P0049** predoctoral fellowship from the Universitat Autònoma de Barcelona.
* **PhD Supervisor:** **Dr. Margarida Julià-Sapé**
  * *Affiliation:* MIDAlab, Institut de Biotecnologia i de Biomedicina (IBB) & Department of Biochemistry and Molecular Biology, Faculty of Biosciences, Universitat Autònoma de Barcelona.

### Financial Support
The authors gratefully acknowledge financial support from the following funding agencies and projects:

* **Instituto de Salud Carlos III (ISCIII, Spain):**
  * Proyectos de Investigación en Salud 2020: Grants `PI20/00064` and `PI20/00360`.
  * **CIBER-BBN:** Centro de Investigación Biomédica en Red en Bioingeniería, Biomateriales y Nanomedicina (Grant `CB06/01/0010`), an initiative of ISCIII co-funded by the European Regional Development Fund (EU FEDER).
* **Spanish National Research Agencies & Ministries:**
  * Agencia Española de Investigación (AEI): Project `PID2024-155606OB-I00`.
  * Ministerio de Economía y Competitividad: Project `SAF2014-52332-R`.
  * Ministerio de Educación y Ciencia (MEC): Project `SAF2005-03650`.
* **Generalitat de Catalunya:**
  * Xarxa de Referència en Tecnologies de la Salut (Xartecsalut), Grant `2021 XARDI 00021`.
* **European Union Framework Programmes:**
  * Sixth Framework Programme (FP6): Grant `FP6-2002-LIFESCIHEALTH-503094`.
  * Fifth Framework Programme (FP5): Grant `FP5-IST-1999-10310`.
