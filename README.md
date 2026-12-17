# Cosmic Palette

Cosmic Palette is an Astronomy Club project that introduces stellar astrophysics and scientific Python through the construction and analysis of Hertzsprung-Russell (H-R) diagrams. The project uses real stellar data from SIMBAD to study parallax, distance, temperature, luminosity, colour, spectral classification, stellar radiation, and stellar populations.

**Mode:** Online + Offline | **Mentees:** 10 to 12

---

## Team

### Mentors
- Anushka
- Dhairya Garg
- Khushi Yadav
- Ankita Chatterjee
- Shriom Gupta

### Mentees
- Deepanshu
- Dev Amipara
- Isma Jabeen
- Harsh Maheshwari
- Rashi
- Parth Jayesh Krishnani
- Sanchit Sharma
- Nikhil Gurjar
- Udit Amit
- Vivek Kumar Gupta
- Tanmay Kansal
- Kavya Nasine

---

## Project Overview

Cosmic Palette takes students from Python basics to a complete, data-driven study of stellar populations:

- **Stellar properties:** distance, parallax, magnitude, colour index, temperature, luminosity, and spectral type.
- **H-R diagrams:** constructed from SIMBAD data and compared across distance and stellar-population selections.
- **Spectral sequence:** exploration of the O-B-A-F-G-K-M classification.
- **Radiation modelling:** Planck's Law, Wien's Law, the Stefan-Boltzmann Law, and UV/visible/infrared emission fractions.
- **Three-dimensional spectra:** temperature-wavelength-intensity and interactive H-R representations.
- **Narrowband observations:** comparison of H-alpha, [S II], and [O III] filters.
- **Stellar populations:** evolutionary tracks, binaries, kinematics, and observational selection effects.

---

## Repository Structure

```text
Cosmic-Pallete/
├── README.md
├── notebooks/
│   ├── 1. Python_for_Beginners_Simple_Guide.ipynb
│   ├── 2.AstroPython_Compact_Assignment.ipynb
│   ├── 3. AstroPandas_New_Compact_Assignment.ipynb
│   ├── 4. Matplotlib_for_beginners.ipynb
│   ├── 5. AstroPlot_Compact_Assignment.ipynb
│   ├── 6. Narrowband_Lab_Visual_Explainer.ipynb
│   ├── 7. HR_Diagram_from_SIMBAD_Cosmic_Palette_.ipynb
│   └── (bonus) stellar_population_simbad_extended_results.ipynb
├── Submissions/
│   ├── Deepanshu_260326/
│   ├── Dev_260109/
│   ├── Harsh_260434/
│   ├── Isma_260478/
│   ├── Kavya_260527/
│   ├── Nikhil_260693/
│   ├── Parth_260735/
│   ├── Rashi_260830/
│   ├── Sanchit_260922/
│   ├── Tanmay_261010079/
│   ├── Udit_K26027/
│   └── Vivek_261208/
├── results/
│   ├── 3d_interactive/
│   │   └── hr_3d_interactive.html
│   ├── Plots and Images/
│   └── Used Catalouges/
├── report/
│   └── Cosmic_Palette_Doc.pdf
├── slides/
│   ├── 1. Light_HR_Diagram_HackMD_Interactive_Slides_Images.md
│   ├── 2. astrophysics_emission_lines_hackmd_visual_edition.md
│   ├── 3. astronomical_data_science_simbad_adql_hackmd.md
│   ├── 4. scientific_data_cleaning_astronomy_hackmd.md
│   └── 5. Stellar_Populations_and_Observational_Astronomy_HackMD.md
└── quizzes/
    └── Cosmic Pallete Quiz 1.pdf
```

The repository does not currently contain a `requirements.txt`, data directory, or Python scripts directory. Data used and produced by the notebooks is stored in the `Submissions/` and `results/` folders.

---

## Notebooks

The numbered notebooks provide the project sequence:

1. Python fundamentals
2. Python-based astronomical calculations
3. Pandas and astronomical catalogues
4. Matplotlib basics
5. Astronomical plotting
6. Narrowband imaging lab
7. H-R diagram construction from SIMBAD
8. Bonus: extended stellar-population analysis

Open the notebooks in Jupyter or upload them to Google Colab.

---

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/guptashriom2006-create/Cosmic-Pallete.git
cd Cosmic-Pallete
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

- **Windows:** `venv\Scripts\activate`
- **macOS/Linux:** `source venv/bin/activate`

### 3. Install the Libraries

```bash
pip install numpy pandas matplotlib scipy astropy astroquery jupyter
```

### 4. Run the Notebooks

```bash
jupyter notebook
```

Open a notebook from the `notebooks/` directory. Google Colab can also be used without local setup.

---

## Results

- **Interactive 3D plot:** [`results/3d_interactive/hr_3d_interactive.html`](results/3d_interactive/hr_3d_interactive.html)
- **Plots and images:** [`results/Plots and Images/`](results/Plots%20and%20Images/)
- **Catalogue files:** [`results/Used Catalouges/`](results/Used%20Catalouges/)
- **Project document:** [`report/Cosmic_Palette_Doc.pdf`](report/Cosmic_Palette_Doc.pdf)
- **Session slides:** [`slides/`](slides/)
- **Quiz:** [`quizzes/Cosmic Pallete Quiz 1.pdf`](quizzes/Cosmic%20Pallete%20Quiz%201.pdf)

---

## Learning Outcomes

- Learn scientific Python with NumPy, Pandas, Matplotlib, and Jupyter.
- Understand parallax, magnitude, colour index, temperature, luminosity, and spectral type.
- Construct and interpret H-R diagrams using real stellar data.
- Explore the O-B-A-F-G-K-M spectral sequence.
- Model stellar radiation using Planck's, Wien's, and Stefan-Boltzmann laws.
- Study narrowband H-alpha, [S II], and [O III] observations.
- Gain experience with astronomical catalogues, data cleaning, uncertainty, selection effects, and scientific interpretation.

---

## Mentee Submission Guide

Each mentee should submit work inside their existing folder under `Submissions/`.

### 1. Fork and Clone

1. Fork the repository on GitHub.
2. Clone the fork:

```bash
git clone https://github.com/YourUsername/Cosmic-Pallete.git
cd Cosmic-Pallete
```

### 2. Add Your Work

Place notebooks, CSV files, and image outputs in your assigned folder, for example:

```text
Submissions/Your_Name/
```

Use assignment subfolders when useful, as in `Submissions/Deepanshu_260326/Assignment 2/` and `Submissions/Deepanshu_260326/Assignment 4/`.

### 3. Commit and Push

```bash
git add Submissions/Your_Name/
git commit -m "Submit assignment - Your Name"
git push origin main
```

### 4. Open a Pull Request

Open a pull request from your fork to `guptashriom2006-create/Cosmic-Pallete` and include a short description of the files submitted.
