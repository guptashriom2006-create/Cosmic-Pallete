---
title: "Astrophysics of Emission Lines and Nebulae — Visual Edition"
subtitle: "Broadband and narrowband observations, Hα, [O III], [S II], ionized gas, and star-forming regions"
tags: [astronomy, astrophysics, nebulae, emission-lines, narrowband-imaging, star-formation]
---

# Astrophysics of Emission Lines and Nebulae

*Visual teaching edition: scientific plots, real observatory images, and clean process diagrams.*

> **The big idea:** Different atoms and ions emit light at characteristic wavelengths. By selecting those wavelengths with filters, astronomers can make maps of the gas in nebulae and learn about its ionization, density, excitation, and relation to star formation.

This module is designed as a beginner-friendly teaching note for an astronomy project. It moves from how a camera selects light, to how atoms produce spectral lines, and finally to how those lines reveal the structure of nebulae.

**Visual note:** The plots and flowcharts are rendered directly by Mermaid inside HackMD. Astronomical photographs are embedded from the official ESO and ESA/Hubble image servers, so there are no local image paths to upload. The diagrams are explanatory; the observatory images are real data products with credits and source links.

## Learning outcomes

By the end of this module, students should be able to:

- Explain the difference between broadband and narrowband observations.
- Describe the physical difference between emission and absorption lines.
- Explain how Hα, [O III], and [S II] photons are produced.
- Interpret the notation H II, O III, S II, and the square brackets in [O III] and [S II].
- Describe how hot young stars create ionized hydrogen regions.
- Explain why different emission lines highlight different parts of a nebula.
- Understand why narrowband colour composites are often false-colour images.

## Suggested teaching sequence

| Part | Topic | Suggested time |
|---|---|---:|
| 1 | Broadband versus narrowband imaging | 10–12 min |
| 2 | Emission and absorption | 10–12 min |
| 3 | Hα, [O III], and [S II] | 20 min |
| 4 | Ionized gas and star-forming nebulae | 15 min |
| 5 | Reading a narrowband image + activity | 15–20 min |

---

## 1. Start with the question: what light reaches the camera?

A telescope does not simply take a picture of “an object” in the abstract. It collects incoming electromagnetic radiation. A filter placed in front of the detector controls which wavelengths are allowed to reach the sensor.

Two broad approaches are especially useful for optical astronomy:

- **Broadband imaging:** records light over a relatively wide wavelength interval.
- **Narrowband imaging:** records light within a small wavelength interval, often centred on a particular emission line.

### 1.1 Broadband observations

A broadband filter transmits a wide section of the spectrum. Common optical filters include U, B, V, R, and I, or camera channels such as red, green, and blue.

A broadband image can contain a mixture of:

- Continuum light from stars.
- Continuum light from hot gas.
- Starlight scattered by dust.
- Emission lines that happen to fall inside the filter's passband.
- Absorption features that reduce the light at selected wavelengths.

Broadband imaging is useful for capturing the overall appearance of an object: stars, clusters, galaxies, dust lanes, and the broad morphology of nebulae.


**Real example — the Orion Nebula in a broad optical view**

![Wide-field optical view of the Orion Nebula from ESO's VLT Survey Telescope](https://cdn.eso.org/images/wallpaper4/eso1723a.jpg)

*Observation example. A wide-field optical view of M42. The image shows stars, glowing gas, reflection components, and dark dust together. Credit: ESO/VST. [Image page and observing details](https://www.eso.org/public/images/eso1723a/).*

### 1.2 Narrowband observations

A narrowband filter transmits only a small interval around a selected wavelength. For example, a filter centred near 656.3 nm can isolate the Hα emission line. Other common filters are centred near the [O III] lines around 500.7 nm and the [S II] doublet around 671.6 and 673.1 nm.

A narrowband image can therefore answer a more targeted question:

- Where is ionized hydrogen glowing?
- Where is doubly ionized oxygen emitting?
- Where is singly ionized sulfur emitting?

The filter does not identify an entire nebula by itself. It produces an image of the light that passes through that filter. Stars can still appear because stars emit continuum light at those wavelengths too, although much of their light is rejected by a narrow filter.

### 1.3 Compare the two approaches

```mermaid
flowchart LR
    A[Light from nebula] --> B[Choose an optical filter]
    B --> C[Broadband filter<br/>wide wavelength interval]
    B --> D[Narrowband filter<br/>narrow wavelength interval]
    C --> E[Stars + continuum + several lines]
    D --> F[Selected line signal<br/>for example H-alpha]
    E --> G[General view of the object]
    F --> H[Map of selected emitting gas]
```

*Figure 1. The filter decides which wavelengths contribute most strongly to the image.*

| Property | Broadband | Narrowband |
|---|---|---|
| Wavelength range | Relatively wide | Relatively narrow |
| Main use | Overall appearance, continuum, colours | Isolating selected emission lines |
| Typical information | Stars, dust, continuum, broad structure | Distribution of a particular emitting ion or transition |
| Light collected | More total light | Less total light, but more selective |
| Common filters | U, B, V, R, I; RGB | Hα, [O III], [S II] |
| Strength | General-purpose view | Highlights line-emitting gas and subtle structures |

### 1.4 What does a filter actually do?

A useful simplified model is:

\[
C \propto \int F_\lambda\,T(\lambda)\,R(\lambda)\,d\lambda,
\]

where:

- \(F_\lambda\) is the incoming spectral flux from the object,
- \(T(\lambda)\) is the filter transmission,
- \(R(\lambda)\) is the detector response,
- \(C\) is the recorded signal (ignoring some calibration and observing details).

A broadband filter has a broad transmission curve. A narrowband filter has a much narrower transmission peak. If an emission line falls within that peak, the camera records that line efficiently compared with wavelengths that the filter blocks.

Two useful filter properties are:

- **Central wavelength:** the wavelength around which the filter is designed to transmit.
- **FWHM (full width at half maximum):** the wavelength interval between the points where transmission is half its peak value.

Optical narrowband filters are often only a few nanometres wide, although the exact bandwidth depends on the filter and observing application. A filter must be matched to the wavelength that reaches the telescope; source velocity or redshift can shift the observed line away from its rest wavelength.


#### Plot: broadband and narrowband filter transmission

```mermaid
---
config:
  themeVariables:
    xyChart:
      backgroundColor: "#ffffff"
      titleColor: "#17324d"
      xAxisLabelColor: "#334155"
      yAxisLabelColor: "#334155"
      plotColorPalette: "#64748b, #14b8a6, #ef4444, #8b5cf6"
---
xychart-beta
    title "Schematic filter transmission curves"
    x-axis "Wavelength (nm)" 400 --> 700
    y-axis "Transmission" 0 --> 1
    line "Broad optical passband" [0.02, 0.25, 0.72, 0.95, 0.97, 0.97, 0.97, 0.97, 0.97, 0.97, 0.97, 0.97, 0.92, 0.80, 0.50, 0.05]
    line "[O III] filter" [0, 0, 0, 0.01, 0.08, 1, 0.05, 0, 0, 0, 0, 0, 0, 0, 0, 0]
    line "H-alpha filter" [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.03, 1, 0.07, 0]
    line "[S II] filter" [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.05, 1, 0.02]
```

*Plot A. Conceptual filter curves, not measured transmission profiles. The plotted grid is coarse: Hα is near 656.3 nm and the [S II] doublet is near 671.6/673.1 nm. Real filters have measured shapes, finite bandwidths, and wavelength shifts with angle and temperature.*

Read the plot this way: the broadband curve admits a large range of wavelengths, while each narrowband curve passes only a small region around its target line. This is why narrowband images isolate nebular structures that may be blended with stars and continuum light in a broad image.

### 1.5 Why narrowband imaging helps under light pollution

A narrowband filter blocks much of the broad-spectrum background light from the sky, while allowing a selected nebular line to pass. This can improve contrast for emission nebulae. It does not remove every source of background, nor is it equally useful for every target: a galaxy or reflection nebula dominated by continuum light may lose much of its signal through a very narrow filter.



#### Real example: one nebula, separate emission-line images

![Swan Nebula M17 shown through separate SII, H-alpha, OIII and HeII filters, with false-colour composites below](https://esahubble.org/media/archives/fitsimages/original/dean_salman_2.jpg)

*Observation example. The upper panels show separate monochrome narrowband observations of the Swan Nebula (M17), including [S II], Hα and [O III]. The lower panels show examples of combining channels into false-colour images. Credit: Dean Salman and the ESA/ESO/NASA Photoshop FITS Liberator. [ESA/Hubble image page](https://esahubble.org/projects/fits_liberator/fitsimages/dean_salman_2/).*

Look carefully at the upper panels: the same nebula does not have exactly the same brightness pattern in each filter. That difference is the scientific information. The composite below is a visual encoding of the separate line maps, not a natural-colour photograph.

<details>
<summary><strong>Quick check: Which image would you choose?</strong></summary>

- To show a star cluster and its surrounding dust in a general, natural-looking view: start with **broadband** imaging.
- To map where ionized hydrogen emits Hα: use an **Hα narrowband** image.
- To study how the [O III]-emitting gas is distributed: use an **[O III] narrowband** image.
</details>

---

## 2. Emission and absorption: how atoms interact with light

Atoms and ions do not have arbitrary internal energies. Their electrons occupy allowed energy levels. When an electron moves between two levels, the atom or ion can absorb or emit a photon whose energy matches the difference between those levels.

\[
\Delta E = h\nu = \frac{hc}{\lambda}
\]

where \(h\) is Planck's constant, \(\nu\) is frequency, \(c\) is the speed of light, and \(\lambda\) is wavelength.

### 2.1 Emission

An atom or ion in an excited state can move to a lower-energy state and release the energy difference as a photon.

- The electron or ion loses internal energy.
- A photon is emitted at a characteristic wavelength.
- In a spectrum, an emission line appears as a bright feature above the local continuum.

A cloud of hot, low-density gas can produce bright emission lines. If the gas emits strongly at Hα, for example, an Hα filter can make that gas stand out in an image.

### 2.2 Absorption

An atom or ion can absorb a photon if the photon's energy matches an allowed transition to a higher energy state.

- The photon is removed from the beam passing through the gas.
- An electron moves to a higher energy level.
- In a spectrum with a bright background continuum, the absorbed wavelength appears as a dark absorption line.

A common example is a cooler gas layer in front of a hotter, brighter source. The gas absorbs selected wavelengths from the background spectrum.

### 2.3 What do the spectra look like?

```mermaid
flowchart LR
    subgraph ABS[Absorption]
        A1[Electron at lower level E1] -->|absorbs photon h-nu| A2[Electron at higher level E2]
    end
    subgraph EM[Emission]
        E2[Electron at higher level E2] -->|emits photon h-nu| E1[Electron at lower level E1]
    end
```

*Figure 2. Absorption moves an electron to a higher energy state; emission occurs when it moves to a lower state.*

| Spectrum | Visual appearance | Physical interpretation |
|---|---|---|
| Continuous | Smooth spread of wavelengths | Many wavelengths are present without strong narrow features |
| Emission-line | Bright narrow lines | Gas adds photons at selected wavelengths |
| Absorption-line | Dark narrow lines over a continuum | Foreground material removes photons at selected wavelengths |


#### Plot: where common nebular lines appear in an optical spectrum

```mermaid
---
config:
  themeVariables:
    xyChart:
      backgroundColor: "#ffffff"
      titleColor: "#17324d"
      xAxisLabelColor: "#334155"
      yAxisLabelColor: "#334155"
      plotColorPalette: "#ef4444, #14b8a6, #f59e0b"
---
xychart-beta
    title "Illustrative nebular emission-line strengths"
    x-axis "Line wavelength" ["H-beta 486", "[O III] 496", "[O III] 501", "H-alpha 656", "[S II] 672", "[S II] 673"]
    y-axis "Relative intensity (arbitrary)" 0 --> 10
    bar "Hydrogen lines" [2, 0, 0, 9, 0, 0]
    bar "[O III] lines" [0, 4, 8, 0, 0, 0]
    bar "[S II] lines" [0, 0, 0, 0, 5, 4]
```

*Plot B. A teaching schematic showing the locations of common lines. The bar heights are invented arbitrary values to make the wavelength groups visible; they are not a measured spectrum and real line strengths vary from object to object.*

### 2.4 A useful distinction

An **emission line** is a feature in a spectrum. A **narrowband image** is a two-dimensional map made by recording light through a filter centred on that feature. Spectroscopy tells us how the light is distributed with wavelength at a location; narrowband imaging tells us how selected line brightness is distributed across the sky.

<details>
<summary><strong>Quick check: Why does an emission line appear bright?</strong></summary>

Because the gas adds photons at that particular wavelength, producing more flux there than in the neighbouring continuum.
</details>

---

## 3. Three important nebular emission lines

Three widely used optical emission features are Hα, [O III], and [S II]. Each is associated with a different atomic species and physical process.

### 3.1 At-a-glance comparison

| Line | Common optical wavelength(s) | Ion / process | What it often helps trace |
|---|---:|---|---|
| Hα | 656.28 nm | Hydrogen recombination; Balmer \(n=3\rightarrow2\) | Warm ionized hydrogen and H II regions |
| [O III] | 495.9 nm and 500.7 nm | Doubly ionized oxygen, \(\mathrm{O}^{2+}\); forbidden transitions | Higher-excitation, strongly ionized gas |
| [S II] | 671.6 nm and 673.1 nm | Singly ionized sulfur, \(\mathrm{S}^{+}\); forbidden transitions | Lower-ionization zones, ionization fronts, and shocks; doublet ratio can diagnose electron density |

Wavelengths above are rounded, commonly quoted optical values. Precise values depend on the air/vacuum wavelength convention and the particular transition.

### 3.2 Hα — hydrogen alpha

**Hα is the red Balmer-alpha line of hydrogen at approximately 656.28 nm.** It is produced when a hydrogen electron makes the transition from principal energy level \(n=3\) to \(n=2\).

The important subtlety is that an H II region is made of ionized hydrogen, but the Hα photon is emitted by hydrogen after an electron recombines with a proton and enters a bound state.

A simplified sequence is:

1. A hot young star emits ultraviolet (UV) photons.
2. A sufficiently energetic UV photon ionizes a neutral hydrogen atom:

   \[
   \mathrm{H^0}+\gamma_{\mathrm{UV}}\rightarrow \mathrm{H^+}+e^-.
   \]

3. A free electron later recombines with a proton:

   \[
   \mathrm{H^+}+e^-\rightarrow \mathrm{H^*}+\text{photons}.
   \]

4. During the cascade through bound energy levels, a transition from \(n=3\) to \(n=2\) can emit an Hα photon.

```mermaid
flowchart TD
    A[Hot young star emits UV photon] --> B[Neutral hydrogen H I]
    B -->|photoionization| C[Proton H+ plus free electron]
    C -->|electron recombines with proton| D[Excited neutral hydrogen]
    D -->|electron cascade: n = 3 to n = 2| E[H-alpha photon: 656.28 nm]
```

*Figure 3. Hα is emitted after an electron recombines with a proton and the resulting hydrogen atom makes the n = 3 to n = 2 transition.*

**Why Hα is useful:** It is a strong tracer of warm ionized hydrogen in many H II regions and other ionized environments. An Hα image often outlines the glowing gas around young, hot stars.

### 3.3 [O III] — doubly ionized oxygen

The notation **[O III]** refers to emission from doubly ionized oxygen:

\[
\mathrm{O}^{2+}
\]

The ion has lost two electrons. The most commonly imaged optical [O III] lines are near 495.9 nm and 500.7 nm, with 500.7 nm usually the stronger of the pair.

The square brackets are important. They indicate a **forbidden transition** in the spectroscopic selection-rule sense. “Forbidden” does not mean impossible. It means that the transition has a low probability compared with ordinary allowed transitions. Its upper state can live long enough for the ion to radiate in the low-density gas found in nebulae. In a sufficiently dense environment, collisions can de-excite the ion before it emits the photon, weakening the forbidden line.

The [O III] lines are commonly strong in high-excitation regions exposed to energetic radiation, such as parts of H II regions and planetary nebulae. They often highlight hotter or more highly ionized zones, but the exact morphology depends on the temperature, density, radiation field, abundance, and geometry of the gas.

### 3.4 [S II] — singly ionized sulfur

The notation **[S II]** refers to singly ionized sulfur:

\[
\mathrm{S}^{+}
\]

The important optical [S II] doublet lies near 671.6 nm and 673.1 nm. Like [O III], these are forbidden lines produced by low-probability transitions in the ion.

[S II] emission is often enhanced in lower-ionization or partially ionized zones, including the edges of H II regions and shock-excited gas. It is useful in studies of shock fronts, outflows, and supernova remnants as well as ordinary nebulae.

**A particularly useful feature:** The relative strength of the two [S II] lines (the 671.6/673.1 nm doublet ratio) depends on electron density over the relevant nebular density range. This makes the pair a useful electron-density diagnostic when measured from a calibrated spectrum.


#### Plot: why the [S II] doublet is density-sensitive

```mermaid
---
config:
  themeVariables:
    xyChart:
      backgroundColor: "#ffffff"
      titleColor: "#17324d"
      xAxisLabelColor: "#334155"
      yAxisLabelColor: "#334155"
      plotColorPalette: "#f59e0b"
---
xychart-beta
    title "Schematic [S II] doublet ratio versus electron density"
    x-axis "Electron density (cm^-3; logarithmic steps)" ["10", "30", "100", "300", "1,000", "3,000", "10,000", "30,000"]
    y-axis "I(6716) / I(6731)" 0 --> 1.6
    line "[S II] ratio (illustrative)" [1.44, 1.43, 1.39, 1.24, 0.92, 0.63, 0.46, 0.44]
```

*Plot C. The doublet ratio falls from a low-density limit near 1.44 toward a high-density limit near 0.44 (for typical nebular conditions). Intermediate values require a proper atomic calculation at an assumed electron temperature; this schematic curve is for understanding the trend, not for reading off precision densities. [Reference on the [S II] diagnostic](https://academic.oup.com/mnras/article/396/2/788/1025056).*

### 3.5 What does the square-bracket notation mean?

| Notation | Meaning | Ionization state |
|---|---|---|
| H I | Neutral hydrogen | Hydrogen retains its electron |
| H II | Ionized hydrogen | Hydrogen has lost one electron; it is a proton |
| O II | Singly ionized oxygen | Oxygen has lost one electron |
| O III | Doubly ionized oxygen | Oxygen has lost two electrons |
| S II | Singly ionized sulfur | Sulfur has lost one electron |
| [O III] | Forbidden emission lines from O²⁺ | Low-probability transition in the ion |
| [S II] | Forbidden emission lines from S⁺ | Low-probability transition in the ion |

Roman numerals count the ionization stage: **I is neutral; II is once ionized; III is twice ionized.** Square brackets identify forbidden transitions, not a different chemical element.

### 3.6 Why do these lines show different parts of a nebula?

A useful first-order interpretation is:

- **Hα:** traces much of the warm ionized hydrogen in an H II region.
- **[O III]:** often becomes prominent in higher-ionization gas exposed to a harder radiation field.
- **[S II]:** often highlights lower-ionization boundaries and shocked or partially ionized gas.

These are tendencies, not universal rules. A line map is shaped by several properties at once: ion abundance, electron temperature, electron density, radiation field, dust extinction, geometry, and the detailed atomic physics of the transition.

---

## 4. Ionized hydrogen, oxygen, and sulfur

### 4.1 What is ionization?

Ionization occurs when an atom loses one or more electrons. The remaining positively charged particle is an ion. A gas containing ions and free electrons is called a **plasma**.

For example:

\[
\begin{aligned}
\mathrm{H^0} &\rightarrow \mathrm{H^+}+e^- \\
\mathrm{O^+} &\rightarrow \mathrm{O^{2+}}+e^- \\
\mathrm{S^0} &\rightarrow \mathrm{S^+}+e^-.
\end{aligned}
\]

These equations show possible ionization steps; actual nebulae contain a mixture of ionization states, not just one species each.

### 4.2 Photoionization by hot stars

Young massive stars have high surface temperatures and emit large numbers of ultraviolet photons. Some of these photons carry enough energy to remove electrons from atoms in the surrounding gas.

For hydrogen, the threshold energy for ionization from the ground state is 13.6 eV. When UV photons ionize hydrogen, they create protons and free electrons. The gas can then emit recombination radiation, including Hα.

Oxygen and sulfur have their own ionization thresholds and multiple possible ionization states. A harder radiation field can create a larger fraction of highly ionized species such as O²⁺.

### 4.3 Recombination versus collisional excitation

The three lines are not produced by exactly the same process:

- Hα is a **recombination line**: an electron is captured by a proton and cascades through hydrogen energy levels.
- [O III] and [S II] are **collisionally excited forbidden lines**: free electrons collide with ions, excite them, and the ions later radiate as they de-excite.

This difference is important. It is one reason why line ratios can be used to infer the physical conditions of nebular gas.

### 4.4 A process map

```mermaid
flowchart TD
    A[Young hot star emits UV photons] --> B[UV photons enter nearby gas]
    B --> C[Atoms are photoionized]
    C --> D[Free electrons and positive ions form a plasma]
    D --> E[Electrons recombine with ions]
    D --> F[Electron collisions excite ions]
    E --> G[Hydrogen recombination lines, including H-alpha]
    F --> H[Forbidden lines such as O III and S II]
    G --> I[Narrowband line images]
    H --> I
    I --> J[Maps of nebular structure and physical conditions]
```

A simplified cross-section can help explain why the three lines may highlight different parts of a nebula:

```mermaid
flowchart LR
    A[Hot star] --> B[Inner high-ionization gas<br/>O III may be strong]
    B --> C[Warm ionized hydrogen<br/>H-alpha emission]
    C --> D[Ionization boundary or lower-ionization gas<br/>S II may be enhanced]
    D --> E[Mostly neutral molecular material]
```

*This is a teaching model, not a universal layered structure. Real nebulae are clumpy and asymmetric; line-emitting zones can overlap.*


#### Colour-coded view of the same idea

```mermaid
flowchart LR
    A((Hot young star)) --> B[High-ionization gas<br/>[O III] can be strong]
    B --> C[Ionized hydrogen zone<br/>H-alpha recombination]
    C --> D[Low-ionization edge / shock<br/>[S II] can be enhanced]
    D --> E[Mostly neutral molecular gas]
    classDef star fill:#fff0b3,stroke:#d97706,color:#573500,stroke-width:2px
    classDef oxygen fill:#c9f5ee,stroke:#0f9f8f,color:#064e3b
    classDef hydrogen fill:#ffe0e0,stroke:#e05252,color:#7f1d1d
    classDef sulfur fill:#f2e5ff,stroke:#8b5cf6,color:#4c1d95
    classDef neutral fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    class A star
    class B oxygen
    class C hydrogen
    class D sulfur
    class E neutral
```

The colours in this diagram are a key for the **physical zones**, not a literal colour photograph. The real spatial arrangement depends on the shape of the cloud, the positions and temperatures of the stars, and the presence of shocks and dust.

---

## 5. Nebulae and star-forming regions

A **nebula** is an extended cloud of gas and/or dust in space. Nebulae are not all the same. Their appearance depends on what is illuminating or energising the material.

### 5.1 Some important types

| Type | What makes it visible? | Typical appearance / context |
|---|---|---|
| Emission nebula | Gas is excited or ionized and emits light | Glowing gas; often includes H II regions |
| Reflection nebula | Dust scatters light from nearby stars | Often blue because shorter wavelengths scatter efficiently |
| Dark nebula | Dust blocks background starlight | Dark silhouettes against brighter regions |
| Planetary nebula | Ejected outer layers of an evolved star are ionized by its hot remnant | Shells, rings, and complex line emission |
| Supernova remnant | Shock waves heat and excite ejected material and surrounding gas | Filaments and shock-excited emission |


**A real map of star-forming gas in a galaxy**

![ESO MUSE image of spiral galaxy NGC 4303 showing ionized gas and stellar populations](https://cdn.eso.org/images/large/eso2110b.jpg)

*Observation example. ESO's MUSE observations of NGC 4303 combine several wavelength bands. The golden knots mainly trace ionized hydrogen, oxygen and sulfur gas associated with newly born stars; the bluish background traces stellar populations. Credit: ESO/PHANGS. [Image page and filter information](https://www.eso.org/public/images/eso2110b/).*

This is a useful bridge from a single nebula to star formation across an entire galaxy: emission-line maps locate ionized gas around young stars, while other wavelengths trace stars, dust and molecular gas.


For an explanation of how ESO combines broadband stellar light with Hα and other gas-emission measurements, see [ESO's illustrated guide to the many faces of galaxies](https://www.eso.org/public/blog/the-many-faces-of-galaxies/).


### 5.2 What is an H II region?

An **H II region** is a region of ionized hydrogen. It usually surrounds one or more hot, young stars whose ultraviolet radiation ionizes the nearby gas.

The name can be confusing at first:

- H I means neutral hydrogen.
- H II means hydrogen that has lost one electron.
- Hα is a photon emitted during a hydrogen recombination cascade.

So an H II region is named for its dominant ionization state, even though one of its most recognisable optical lines is emitted when electrons recombine with protons.


**Observed example — a line-informed view of the Orion Nebula**

![MUSE colour composite of the Orion Nebula](https://cdn.eso.org/images/wallpaper4/eso1407d.jpg)

*ESO/MUSE composite of M42. The colour image was built from selected wavelength regions in an integral-field spectroscopic dataset; the displayed colours encode selected spectral information rather than simple natural colour. Credit: ESO/MUSE consortium/R. Bacon. [Open the ESO source page](https://www.eso.org/public/images/eso1407d/).*

### 5.3 From a molecular cloud to a glowing nebula

A simplified star-formation story is:

1. A cold, dense molecular cloud contains gas and dust.
2. Gravity causes parts of the cloud to contract.
3. Dense cores form protostars; some eventually become massive, hot stars.
4. Massive young stars emit intense UV radiation.
5. UV photons ionize the surrounding hydrogen, creating an H II region.
6. Recombination and collisional excitation produce emission lines.
7. Radiation pressure, stellar winds, and supernovae can reshape the surrounding gas and influence later star formation.

```mermaid
flowchart LR
    A[Cold molecular cloud<br/>H2 + dust] --> B[Gravity causes collapse]
    B --> C[Dense cores and protostars]
    C --> D[Young massive stars]
    D -->|UV radiation| E[Gas becomes ionized]
    E --> F[H II region]
    F --> G[Emission lines: H-alpha, O III, S II]
    D --> H[Winds and radiation reshape cloud]
    H --> I[Gas compressed or dispersed]
```

*Figure 4. A simplified sequence from cold molecular material to star formation and an ionized nebula. Real regions are irregular and can contain several generations of stars.*

### 5.4 How the three lines can map different zones

Imagine a young massive star embedded in a gas cloud:

- Close to the star, the radiation field can be energetic enough to produce highly ionized species, making [O III] prominent in suitable conditions.
- A broader region of warm ionized hydrogen can emit Hα through recombination.
- Near an ionization boundary, or where shocks disturb the gas, [S II] can become relatively strong.

This is a useful mental picture, but do not treat the zones as perfectly concentric shells. Nebulae are clumpy, dusty, asymmetric, and affected by multiple stars, flows, and shocks.

---

## 6. Turning line images into colour images

A camera normally gives us data from each filter as a separate image. To make a colour composite, image processors assign each filter image to a colour channel.

Two common mappings are:

### HOO palette

- Hα → red
- [O III] → green and blue (cyan/teal)

This is popular because it gives Hα a red appearance and makes the oxygen structures stand out in cyan or blue-green.

### SHO / Hubble-style palette

- [S II] → red
- Hα → green
- [O III] → blue

This is a **false-colour** mapping. The assigned display colours are chosen to distinguish different line maps; they are not necessarily the colours the eye would see from the nebula. Other palettes and channel combinations are also used.

```mermaid
flowchart TD
    A[Three aligned monochrome images] --> B[ S II image ]
    A --> C[ H-alpha image ]
    A --> D[ O III image ]
    B --> E[Assign display channels]
    C --> E
    D --> E
    E --> F[SHO composite
S II = red, H-alpha = green, O III = blue]
```

*Figure 5. False-colour imaging assigns display colours to separate emission-line images so their spatial distributions can be compared.*

### Why false colour is scientifically useful

It allows several line maps to be shown in one composite. If a region is bright in [O III] but faint in [S II], it can appear with a different colour from a region that is strong in [S II]. The colour then encodes the relative line signals, rather than simply reproducing natural visual colour.

**Never interpret a false-colour palette without checking its legend.** Red in one image may represent Hα; in another, it may represent [S II].

---

## 7. A small Python activity: visualise the line wavelengths

The following code draws a schematic optical spectrum with the locations of Hα, [O III], and [S II]. The line widths and relative heights are illustrative. This is not a measured spectrum and not a real filter transmission curve.

```python
import numpy as np
import matplotlib.pyplot as plt

wavelength = np.linspace(470, 690, 5000)  # nm

def gaussian(x, center, sigma, amplitude=1.0):
    return amplitude * np.exp(-0.5 * ((x - center) / sigma) ** 2)

spectrum = (
    gaussian(wavelength, 495.9, 0.35, 0.45) +
    gaussian(wavelength, 500.7, 0.35, 1.00) +
    gaussian(wavelength, 656.28, 0.45, 0.90) +
    gaussian(wavelength, 671.6, 0.35, 0.35) +
    gaussian(wavelength, 673.1, 0.35, 0.30)
)

plt.figure(figsize=(11, 4.5))
plt.plot(wavelength, spectrum, linewidth=1.5)

for x, label in [
    (495.9, "[O III] 495.9"),
    (500.7, "[O III] 500.7"),
    (656.28, "Hα 656.28"),
    (671.6, "[S II] 671.6"),
    (673.1, "[S II] 673.1"),
]:
    plt.axvline(x, linestyle="--", alpha=0.65)
    plt.text(x, 1.03, label, rotation=90, va="top", ha="right", fontsize=8)

plt.xlabel("Wavelength (nm)")
plt.ylabel("Illustrative relative intensity")
plt.title("Where the main nebular emission lines appear")
plt.ylim(0, 1.15)
plt.grid(alpha=0.2)
plt.tight_layout()
plt.show()
```

### Exercise: calculate photon energy

Photon energy can be calculated from:

\[
E=\frac{hc}{\lambda}.
\]

Using electron-volts and nanometres, a convenient form is:

\[
E(\mathrm{eV})\approx\frac{1239.84}{\lambda(\mathrm{nm})}.
\]

```python
line_wavelengths_nm = {
    "H-alpha": 656.28,
    "[O III] 500.7": 500.7,
    "[S II] 671.6": 671.6,
    "[S II] 673.1": 673.1,
}

for name, wavelength_nm in line_wavelengths_nm.items():
    energy_ev = 1239.84 / wavelength_nm
    print(f"{name:15s}: {energy_ev:.3f} eV")
```

**Think about it:** The photon energies of these optical lines are around a few electron-volts. The UV photons that ionize hydrogen must exceed 13.6 eV. These are different steps in the physical story: energetic UV radiation creates ions; lower-energy optical photons are emitted later as the gas recombines or ions de-excite.

---

## 8. Reading a set of nebular images


### From a spectrum at one point to a spectrum at every point: the data cube

![ESO illustration of the MUSE Orion Nebula data cube](https://cdn.eso.org/images/large/eso1407b.jpg)

*The MUSE illustration shows the idea of an integral-field data cube: two spatial dimensions plus wavelength. An astronomer can extract a wavelength slice to make a map, or extract a spectrum from an individual position. Credit: ESO/MUSE consortium/R. Bacon/L. Calçada. [ESO source page](https://www.eso.org/public/images/eso1407b/).*

A conventional image has two spatial axes, usually called \(x\) and \(y\). An integral-field spectrograph adds a wavelength axis \(\lambda\), so the data are often represented as \(I(x,y,\lambda)\). A narrow wavelength slice from that cube can produce a line map, while a spectrum at one pixel reveals which lines are present at that position.


Suppose you are given four aligned images of the same nebula:

1. A broadband RGB image.
2. An Hα image.
3. An [O III] image.
4. An [S II] image.

Use this sequence to interpret them:

```mermaid
flowchart TD
    A[Start with broadband RGB] --> B[Locate stars, dust and overall morphology]
    B --> C[Inspect H-alpha map]
    C --> D[Identify widespread ionized hydrogen emission]
    D --> E[Inspect [O III] map]
    E --> F[Look for high-excitation / highly ionized structures]
    F --> G[Inspect [S II] map]
    G --> H[Look for low-ionization edges and shock-related structures]
    H --> I[Compare the three maps and check the colour legend]
    I --> J[Propose a physical interpretation]
```

Ask these questions:

- Does Hα cover a large fraction of the nebula?
- Is [O III] concentrated near the exciting stars, or does it trace a different structure?
- Are there bright [S II] filaments or boundaries that could indicate shocks or partially ionized gas?
- Could dust extinction hide part of the emission?
- Are the images aligned, calibrated, and taken with comparable spatial resolution?
- Is the composite using HOO, SHO, or some other palette?

**Do not over-interpret a single colour image.** Stronger line emission can be caused by changes in abundance, excitation, density, temperature, geometry, extinction, or instrument response. To identify the cause, astronomers often combine images with spectra and physical models.

---

## 9. Common misconceptions to correct

| Misconception | Better interpretation |
|---|---|
| “H II means Hα.” | H II means singly ionized hydrogen; Hα is a particular hydrogen emission line. |
| “Hα is emitted by a bare proton.” | Hα is emitted by a bound hydrogen atom during an electron transition after recombination. |
| “[O III] means oxygen has lost three electrons.” | O III means doubly ionized oxygen, O²⁺. The spectroscopic numeral counts the ionization stage. |
| “Forbidden lines cannot happen.” | They are low-probability transitions that can be observed in low-density nebular gas. |
| “A narrowband image contains only line photons.” | It is dominated by the selected passband, but continuum and other nearby features may still contribute. |
| “Red always means hydrogen.” | The mapping depends on the colour palette and must be checked. |
| “Every nebula has the same nested shells.” | Real gas is clumpy and shaped by stars, dust, flows, shocks, and geometry. |
| “A bright [S II] patch proves there is a shock.” | It can be a clue, but the interpretation needs additional evidence and often spectra. |

---

## 10. Classroom / camp activity: become a nebular detective

### Setup

Show students the three line maps (Hα, [O III], [S II]) or the conceptual illustrations in this note. Explain the line key before showing a false-colour composite.

### Student task

Ask each group to complete this table:

| Observation | What it may indicate | What else should be checked? |
|---|---|---|
| Hα is bright across a large region | Extensive warm ionized hydrogen | Dust extinction, continuum subtraction, density/temperature |
| [O III] is concentrated in a compact zone | A higher-ionization region may be present | Exciting-star temperature, ionization parameter, abundance |
| [S II] is bright along a sharp boundary | A low-ionization front or shock may be present | [S II] doublet ratio, other shock tracers, spectra |
| Broadband image shows dust pillars | Dense material is sculpted by radiation and winds | Image scale, wavelength, and multiwavelength context |

### Discussion prompts

1. Why can the Hα image look different from the broadband RGB image of the same object?
2. Why is [O III] often associated with higher-excitation gas?
3. Why are the two [S II] lines useful together rather than treating them as one broad feature?
4. Why is a narrowband colour composite not necessarily a natural-colour photograph?
5. What additional observations would help distinguish photoionization from shock excitation?

### Expected outcome

Students should understand that the filters are not just changing the colour of a photograph. They are selecting different physical signals from the gas. Comparing the maps is a way to infer how the nebula is structured and what processes are occurring inside it.

---

## 11. Final summary

- **Broadband** imaging collects light over a wide wavelength range and gives a general view of stars, dust, and continuum emission.
- **Narrowband** imaging isolates a small wavelength interval around a chosen emission line.
- **Emission** occurs when an atom or ion releases a photon as it moves to a lower-energy state.
- **Absorption** occurs when matter takes up a photon and moves to a higher-energy state.
- **Hα (656.28 nm)** is the hydrogen Balmer \(n=3\rightarrow2\) recombination line, commonly used to map ionized hydrogen.
- **[O III] (495.9, 500.7 nm)** comes from doubly ionized oxygen and is often strong in higher-excitation gas.
- **[S II] (671.6, 673.1 nm)** comes from singly ionized sulfur; its doublet ratio can diagnose electron density, and it often highlights low-ionization or shock-excited gas.
- Hot young stars emit UV photons that ionize surrounding gas, creating H II regions and emission nebulae.
- Different line maps reveal different aspects of the gas, but interpretation depends on more than colour or brightness alone.

> **The central lesson:** Broadband images show us the overall scene. Narrowband images let us ask what the gas is doing.

---

## References and further reading

These resources provide further explanations of broadband and narrowband observations, nebular line emission, and the use of emission-line ratios:

1. [Swinburne COSMOS — Broadband](https://astronomy.swin.edu.au/cosmos/b/Broadband)
2. [Swinburne COSMOS — Narrowband](https://astronomy.swin.edu.au/cosmos/N/Narrowband)
3. [Leiden University MOSDEF — Physical properties of star-forming regions](https://mosdef.strw.leidenuniv.nl/for-the-public/public/physical-properties/)
4. [The Open University — Narrow-band images](https://www.open.edu/openlearn/mod/oucontent/view.php?id=143149&section=4.3)
5. [Astronomy.com — Broadband and narrowband imaging filters](https://www.astronomy.com/observing/is-there-a-difference-between-visual-and-imaging-filters/)
6. [Sky & Telescope — Palettes of the Deep Sky](https://skyandtelescope.org/astronomy-resources/palettes-of-the-deep-sky/)
7. [ESO — The many faces of galaxies: stars, gas, dust, Hα and MUSE](https://www.eso.org/public/blog/the-many-faces-of-galaxies/)
8. [ESA/Hubble — Swan Nebula narrowband filter examples (M17)](https://esahubble.org/projects/fits_liberator/fitsimages/dean_salman_2/)
9. [ESO — MUSE composite of the Orion Nebula](https://www.eso.org/public/images/eso1407d/)
10. [ESO — MUSE views of the Orion Nebula and the data-cube concept](https://www.eso.org/public/images/eso1407b/)
11. [ESO — MUSE observations of NGC 4303](https://www.eso.org/public/images/eso2110b/)
12. [Osterbrock-style [S II] density diagnostic discussion, MNRAS](https://academic.oup.com/mnras/article/396/2/788/1025056)
13. [Mermaid XY Chart documentation](https://mermaid.js.org/syntax/xyChart)

### Figure credits and image-use notes

The astronomical images in this note are embedded from the original ESO and ESA/Hubble image servers; the credit for each image appears in its caption. The Mermaid charts are original teaching schematics, not observational data. The filter curves and line strengths are deliberately illustrative. For formal publication or redistribution, follow the image-use terms on the linked ESO and ESA/Hubble pages.

