---
title: "From the First Stars to Gaia: Stellar Populations, Spectra and Observational Selection"
tags: astronomy, astrophysics, stellar-populations, spectroscopy, gaia, hr-diagram
---


> **Math rendering in HackMD**  
> Inline equations use `$...$`. Display equations use the single-line form `$$ equation $$`, which HackMD supports. If you are viewing this in an editor rather than the rendered preview, the LaTeX source may be visible until you switch to **View mode**.

# From the First Stars to Gaia
## Stellar populations, spectral classification, radiation physics and the reality of astronomical catalogues

> **Central idea of this lesson**
>
> The stars that exist in the Galaxy and the stars that appear in our catalogue are not necessarily the same sample. To understand a star, we need to connect its formation history, chemical composition, spectrum, temperature, radius, luminosity, distance and motion. To understand a *population* of stars, we must also understand where our targets live and which objects our telescope was capable of detecting.

This lesson follows one connected route:

1. How the Universe made the first stars and how later generations became chemically enriched.
2. What astronomers mean by Population I, II and III, and how Galactic components preserve the Milky Way's history.
3. How starlight carries information: thermal radiation, blackbodies, Planck's law, Wien's law and the Stefan–Boltzmann law.
4. How spectra lead to the O–B–A–F–G–K–M sequence, and why luminosity classes are needed.
5. How temperature, colour, spectral type, radius and luminosity come together in the Hertzsprung–Russell diagram.
6. Why a survey never detects every star under identical conditions.
7. How completeness, selection functions and measurement uncertainties affect conclusions drawn from catalogues.
8. Why nearby and distant stellar samples can look dramatically different—and how astronomers account for that.

---

## Contents

- [1. Begin at the beginning: the Universe before stars](#1-begin-at-the-beginning-the-universe-before-stars)
- [2. The first stellar generation: Population III](#2-the-first-stellar-generation-population-iii)
- [3. Chemical enrichment and later generations](#3-chemical-enrichment-and-later-generations)
- [4. Population I and Population II](#4-population-i-and-population-ii)
- [5. Where these stars live in the Milky Way](#5-where-these-stars-live-in-the-milky-way)
- [6. How do we actually distinguish stellar populations?](#6-how-do-we-actually-distinguish-stellar-populations)
- [7. First understand the light: thermal and blackbody radiation](#7-first-understand-the-light-thermal-and-blackbody-radiation)
- [8. Planck's law: the shape of a stellar spectrum](#8-plancks-law-the-shape-of-a-stellar-spectrum)
- [9. Wien's displacement law and the wavelength of peak emission](#9-wiens-displacement-law-and-the-wavelength-of-peak-emission)
- [10. Ultraviolet, visible and infrared: stars emit broad spectra](#10-ultraviolet-visible-and-infrared-stars-emit-broad-spectra)
- [11. Why isn't the Sun green?](#11-why-isnt-the-sun-green)
- [12. From a spectrum to a spectral class](#12-from-a-spectrum-to-a-spectral-class)
- [13. The O–B–A–F–G–K–M sequence](#13-the-obafgkm-sequence)
- [14. Subclasses and the information in a spectral type](#14-subclasses-and-the-information-in-a-spectral-type)
- [15. Luminosity classes: why the spectral letter is not enough](#15-luminosity-classes-why-the-spectral-letter-is-not-enough)
- [16. Connect temperature, radius, luminosity, colour and brightness](#16-connect-temperature-radius-luminosity-colour-and-brightness)
- [17. The Hertzsprung–Russell diagram: the stellar family portrait](#17-the-hertzsprung-russell-diagram-the-stellar-family-portrait)
- [18. What the H–R diagram can and cannot tell us about populations](#18-what-the-hr-diagram-can-and-cannot-tell-us-about-populations)
- [19. Observational selection effects: the telescope chooses the sample](#19-observational-selection-effects-the-telescope-chooses-the-sample)
- [20. We cannot observe all stars under the same conditions](#20-we-cannot-observe-all-stars-under-the-same-conditions)
- [21. Catalogue completeness: how much have we actually found?](#21-catalogue-completeness-how-much-have-we-actually-found)
- [22. Measurement uncertainties: what do the error bars mean?](#22-measurement-uncertainties-what-do-the-error-bars-mean)
- [23. Why can nearby and distant stellar samples look so different?](#23-why-can-nearby-and-distant-stellar-samples-look-so-different)
- [24. How to account for selection effects in a real stellar catalogue](#24-how-to-account-for-selection-effects-in-a-real-stellar-catalogue)
- [25. Real survey examples: Gaia and SDSS/SEGUE](#25-real-survey-examples-gaia-and-sdsssegue)
- [26. A worked example and teaching questions](#26-a-worked-example-and-teaching-questions)
- [27. Take-home picture](#27-take-home-picture)
- [References and further reading](#references-and-further-reading)

---

# 1. Begin at the beginning: the Universe before stars

To understand why stars are grouped into different populations, we need to travel back to a time when there were no stars, no galaxies and no planets.

The Universe is about **13.8 billion years old**. In its earliest stages it was extremely hot and dense. As it expanded, it cooled. During the first few minutes, nuclear reactions produced mostly hydrogen and helium nuclei, along with tiny amounts of other light nuclei such as lithium. Much later, when the Universe had cooled enough for electrons to combine with nuclei, neutral atoms formed and light could travel freely. This happened roughly 380,000 years after the Big Bang; the released radiation is observed today as the cosmic microwave background.

But there was a problem for the future of astronomy:

**The early Universe had almost no elements heavier than helium.**

There was no meaningful supply of carbon, oxygen, silicon, calcium or iron in the primordial gas. Those elements had to be produced later.

### A simplified cosmic timeline

![Cosmic timeline from primordial gas to stellar generations](assets/cosmic_stellar_timeline.png)

The first stars are thought to have formed in dense gas clouds inside early dark-matter structures. Gravity pulled gas inward. Compression raised the density and temperature in the central regions, eventually allowing nuclear fusion to begin.

NASA's Webb science explainer describes the first stars as possibly forming as early as roughly **100 million years after the Big Bang**. The exact timing and properties remain active research questions. [NASA: What Were the First Stars Like?](https://science.nasa.gov/mission/webb/science-overview/science-explainers/what-were-the-first-stars-like/)

### Why did the first stars matter so much?

The first stars changed the Universe in at least three major ways:

1. **They produced the first heavy elements.** Nuclear reactions inside stars built elements beyond the primordial hydrogen and helium.
2. **They changed their surroundings.** Their ultraviolet radiation ionised and heated nearby gas, helping drive the transition from the cosmic dark ages towards the reionisation era.
3. **They created the material for later generations.** Stellar winds, supernova explosions and other forms of mass loss returned newly made elements to surrounding gas.

This means that the chemical composition of a star is not just a list of elements. It is a record of what happened before that star was born.

---

# 2. The first stellar generation: Population III

The first generation of stars is called **Population III**.

The defining idea is simple:

> Population III stars formed from nearly pristine primordial material, before earlier stars had enriched the gas with heavy elements.

In astronomical language, a *metal* means **any element heavier than helium**. Therefore carbon, nitrogen, oxygen, neon, magnesium, silicon and iron are all called metals in stellar astrophysics. This is different from the everyday or chemical meaning of the word.

### What were Population III stars probably like?

We do not know their exact masses, temperatures or lifetimes. The first stars formed in an environment very different from the modern Milky Way:

- The gas contained almost no elements heavier than helium.
- There was very little dust compared with today's star-forming regions.
- Molecular hydrogen was an important coolant.
- The gas may have fragmented differently from modern molecular clouds.
- Many theoretical models predict that the first generation included massive stars, but the exact initial mass distribution is still debated.

Massive stars burn through their nuclear fuel quickly. If the first stars were predominantly massive, many would have lived for only a few million years before ending as supernovae or collapsing into compact remnants.

Some possible end states include:

- Core-collapse supernovae.
- Pair-instability supernovae for certain very massive stars.
- Direct collapse into black holes.
- Neutron-star or black-hole remnants, depending on the progenitor.

These deaths and mass-loss events would have dispersed the first heavy elements into nearby gas.

### Have astronomers directly found a Population III star?

**No individual, metal-free Population III star has yet been resolved and confirmed as a stellar object.** However, the observational picture has become more exciting in 2026: astronomers have reported a strong candidate *signature* of a Population III stellar population in gas around a very distant galaxy.

An extremely metal-poor star is not automatically a Population III star. Even a tiny amount of iron or another heavy element means that some earlier enrichment occurred.

> **New research update — published 3 December 2026**
>
> Maiolino and collaborators reported a high-resolution JWST/NIRSpec-IFU confirmation of a strong He II $\lambda1640$ emission-line source about 3 proper kiloparsecs from the galaxy GN-z11, at redshift $z=10.6$. The emission is supported by an independent H$\gamma$ detection at the same location. The reported He II equivalent width is greater than 20 Å, and no metal lines are detected. The authors argue that Population III stars are the most plausible explanation for the ionising source.
>
> **How should we describe this carefully?** It is important evidence for a candidate Population III stellar population through the emission of surrounding gas. It is not a resolved observation of an individual metal-free star's photosphere. The distinction between detecting a stellar population's indirect signature and directly imaging/spectroscopically classifying one individual star matters.
>
> Paper: [Maiolino et al. (published 3 December 2026), *The search for Population III: Confirmation of a HeII emitter with no metal lines at z=10.6*](https://doi.org/10.1093/mnras/stag2336) — accepted manuscript in *Monthly Notices of the Royal Astronomical Society*.

NASA's explainer provides the physical background for why the first stars must have formed from primordial hydrogen and helium. The December 2026 JWST result is a newer observational development and should be included when describing the current search. [NASA: What Were the First Stars Like?](https://science.nasa.gov/mission/webb/science-overview/science-explainers/what-were-the-first-stars-like/)

> **Interesting connection:** Some of the oldest stars found in the Milky Way are not the first stars. Their atmospheres contain small but measurable quantities of heavy elements, so they must have formed from gas that had already been enriched by earlier stars.

---

# 3. Chemical enrichment and later generations

When stars produce heavy elements, those elements do not remain locked inside the star forever. Stellar winds, planetary-nebula ejection and supernova explosions can return material to the interstellar medium.

The gas from which later stars form can therefore contain the chemical products of earlier generations.

This process is called **chemical enrichment** or **chemical evolution**.

```mermaid
flowchart TD
    A["Primordial gas<br/>mostly hydrogen and helium"] --> B["First stars<br/>Population III"]
    B --> C["Nuclear fusion makes heavier elements"]
    C --> D["Winds, explosions and stellar mass loss"]
    D --> E["Enriched interstellar gas"]
    E --> F["Later stars form<br/>including Population II"]
    F --> G["Further enrichment over time"]
    G --> H["Metal-richer star-forming gas"]
    H --> I["Population I stars and later generations"]
```

This is a simplified sequence, not a perfectly one-directional conveyor belt. Galaxies can accrete fresh gas, lose enriched gas in outflows, merge with other galaxies and experience multiple episodes of star formation. Different regions can therefore follow different chemical histories.

### What exactly is metallicity?

Astronomers often describe a star's iron abundance relative to the Sun using:

$$ [\mathrm{Fe/H}] = \log_{10} \left(\frac{N_{\mathrm{Fe}}}{N_{\mathrm{H}}}\right)_* - \log_{10} \left(\frac{N_{\mathrm{Fe}}}{N_{\mathrm{H}}}\right)_\odot $$

where:

- $N_{\mathrm{Fe}}$ is the number abundance of iron.
- $N_{\mathrm{H}}$ is the number abundance of hydrogen.
- The asterisk refers to the observed star.
- The solar subscript refers to the Sun.

Interpretation:

| $[\mathrm{Fe/H}]$ | Meaning |
|---:|---|
| 0.0 | Same iron-to-hydrogen ratio as the Sun |
| -1.0 | One-tenth of the solar iron-to-hydrogen ratio |
| -2.0 | One-hundredth of the solar iron-to-hydrogen ratio |
| +0.3 | About twice the solar iron-to-hydrogen ratio |

A metallicity of $[\mathrm{Fe/H}]=-2$ does **not** mean that the star has no metals. It means its iron-to-hydrogen ratio is about one-hundredth of the solar value.

Iron is not the only useful element. Astronomers also measure alpha elements such as oxygen, magnesium, silicon, calcium and titanium. The ratio $[\alpha/\mathrm{Fe}]$ can help reveal the timescale and type of earlier enrichment.

For example, many old thick-disk and halo stars are alpha-enhanced compared with typical thin-disk stars at similar iron abundance. This is evidence that their gas experienced a different star-formation and enrichment history.

---

# 4. Population I and Population II

The historical Population I / Population II distinction was developed by Walter Baade in the 1940s. He noticed that different regions of galaxies contain different kinds of stars: spiral-disk regions show young, massive, blue stars and active star-forming material, while globular clusters and many galactic spheroids are dominated by old, redder stars.

The modern interpretation is richer than the original two-category picture, but the labels remain useful.

## 4.1 Population II: old and generally metal-poor

Population II stars are generally associated with the early stages of galaxy formation and chemical enrichment.

Typical characteristics include:

- Old ages, often many billions of years.
- Lower metallicities than typical thin-disk Population I stars.
- A strong presence in the stellar halo and globular clusters.
- Many stars with eccentric, inclined or otherwise dynamically hot Galactic orbits.
- Chemical abundance patterns that preserve evidence of early supernovae and early star formation.

Population II is not a synonym for “red star”. Population II stars can have a wide range of masses, temperatures and evolutionary states. A hot horizontal-branch star and a cool red giant can both belong to an old, metal-poor population.

## 4.2 Population I: relatively metal-rich stars

Population I stars are commonly associated with the Galactic disk, especially the thin disk and star-forming regions.

Typical characteristics include:

- Higher metallicity, on average, than old halo stars.
- A broad range of ages, including young stars and stars several billion years old.
- A strong association with gas-rich star-forming regions.
- Many stars on relatively circular orbits around the Galactic centre.
- Young massive O- and B-type stars in spiral arms and associations.

The Sun is a Population I star. It is about 4.6 billion years old, so “Population I” does not mean “formed yesterday”. The category refers to a broad chemical and Galactic context.

## 4.3 Population III: the first, metal-free generation

Population III is the theoretical first generation of stars, formed before the interstellar medium had been enriched by stellar nucleosynthesis. Their defining feature is essentially zero metallicity.

| Population | Chemical composition | Broad historical meaning | Directly confirmed? |
|---|---|---|---|
| III | Primordial; essentially no elements heavier than helium | First stars | No individual metal-free star confirmed; a strong indirect JWST candidate signature was reported in December 2026 |
| II | Generally metal-poor | Ancient generations formed after initial enrichment | Yes |
| I | Generally more metal-rich | Later generations, especially common in the disk | Yes |

### Do not treat these labels as three perfectly separate boxes

The terms Population I and II are useful shorthand, not a complete modern model of the Milky Way. Metallicity, age, alpha-element abundance, position and motion form continuous distributions. The bulge, thick disk and halo each contain internal subpopulations.

**The key question is not simply “Is this star Population I or II?” It is “What combination of age, chemistry, motion and location tells us how this star formed?”**

---

# 5. Where these stars live in the Milky Way

The Milky Way is not a uniform cloud of stars. It contains several structural components. Their spatial distributions, chemical abundances, ages and motions differ.

![Schematic side-on and face-on views of the Milky Way's stellar components](assets/milky_way_components.png)

## 5.1 Thin disk

The thin disk is the flattened, relatively narrow component containing much of the Milky Way's gas, dust and ongoing star formation.

Typical properties:

- Contains young, intermediate-age and old stars.
- Includes many relatively metal-rich Population I stars.
- Has relatively high rotational support: many stars move on near-circular orbits around the Galactic centre.
- Contains spiral arms, molecular clouds, open clusters and star-forming regions.
- Has a relatively small vertical scale height compared with the thick disk.

**What does it tell us?**

The thin disk records the more recent and continuing growth of the Milky Way. Young O- and B-type stars, H II regions and molecular clouds trace active star formation.

## 5.2 Thick disk

The thick disk is more vertically extended and dynamically hotter than the thin disk.

Typical properties:

- Stars are generally older than the youngest thin-disk populations.
- Its metallicity distribution is shifted to lower values on average, although it overlaps the thin disk.
- Many stars are alpha-enhanced.
- Orbits are more vertically extended and have larger random motions than typical thin-disk orbits.

**What does it tell us?**

The thick disk preserves evidence of an earlier, more intense phase of Milky Way formation. Its chemistry and kinematics help constrain early star formation, heating, gas accretion and possible merger events.

## 5.3 Stellar halo

The stellar halo is a diffuse, roughly spheroidal component surrounding the disk and bulge.

Typical properties:

- Contains many old and metal-poor stars.
- Includes globular clusters and stellar streams.
- Has a broad distribution of orbital energies and angular momenta.
- Contains stars on eccentric, inclined and sometimes retrograde orbits.
- Shows substructure from disrupted smaller galaxies and star clusters.

**What does it tell us?**

The halo is one of the best places to study the early assembly of the Milky Way. Streams and chemical patterns can preserve evidence of smaller galaxies that were accreted and disrupted as the Milky Way grew.

## 5.4 Galactic bulge and bar

The central region is dense and dynamically complex. The Milky Way has a barred, boxy/peanut-shaped central structure.

The bulge is not a single chemically uniform population:

- It contains many old stars.
- Its metallicity distribution is broad.
- It includes stars with different formation histories.
- Its dynamics are influenced by the Galactic bar.

**What does it tell us?**

The bulge provides clues about rapid early star formation, the growth of the bar, and the redistribution of stars and gas within the Galaxy.

## 5.5 A compact comparison

| Galactic component | Typical age / chemistry | Typical motion | What it reveals |
|---|---|---|---|
| Thin disk | Broad ages; relatively metal-rich on average | Near-circular rotation; dynamically colder | Ongoing and prolonged star formation |
| Thick disk | Generally older; often alpha-enhanced | Larger vertical and random motions | Earlier, more intense formation history |
| Stellar halo | Generally old; broad and often low metallicity | Eccentric, inclined, sometimes retrograde | Accretion, mergers and early assembly |
| Bulge / bar | Chemically diverse; many old stars | Complex bar-supported orbits | Central growth and dynamical evolution |

The Milky Way review by Bland-Hawthorn and collaborators discusses how the thin disk, thick disk, bulge/bar and halo differ spatially, chemically and kinematically. [Annual Review: Streams, Substructures, and the Early History of the Milky Way](https://doi.org/10.1146/annurev-astro-032620-021917)

---

# 6. How do we actually distinguish stellar populations?

A star's position in the sky is not enough. Its colour is not enough. Its spectral class is not enough.

Astronomers combine several kinds of evidence.

## 6.1 Chemical composition: read the stellar fossil record

A spectrum contains absorption features associated with elements and ions. By modelling the stellar atmosphere, astronomers can estimate the abundances of iron, magnesium, silicon, calcium, oxygen and many other elements.

Useful quantities include:

- $[\mathrm{Fe/H}]$: iron abundance relative to the Sun.
- $[\alpha/\mathrm{Fe}]$: alpha-element enhancement relative to iron.
- Individual abundance ratios such as $[\mathrm{Mg/Fe}]$, $[\mathrm{Ca/Fe}]$ and $[\mathrm{C/Fe}]$.

A metal-poor, alpha-enhanced star on a halo-like orbit is a strong candidate for an old halo population. A more metal-rich star on a near-circular disk orbit is more consistent with a disk population.

Neither conclusion should be based on a single measurement without considering uncertainty.

## 6.2 Kinematics: how does the star move?

Astronomers use:

- **Proper motion:** apparent angular motion across the sky.
- **Radial velocity:** motion towards or away from us, measured using Doppler shifts.
- **Parallax:** geometric distance.
- **Galactic velocity components:** motion after converting measurements into a Galactic coordinate system.

A large sample of stars can reveal dynamically distinct groups even when their colours overlap.

## 6.3 Location: where is the star?

The probability that a star belongs to the thin disk, thick disk, bulge or halo depends partly on its position relative to the Galactic plane and centre.

But location alone is not a final classification. Halo stars can pass through the disk, and disk stars can have large vertical excursions.

## 6.4 Age: when did the star form?

Age estimates can come from:

- Comparing a cluster's H–R or colour–magnitude diagram with stellar-evolution models.
- The main-sequence turnoff of a star cluster.
- Stellar rotation or activity in suitable cases.
- Asteroseismology.
- Chemical and kinematic context.

Age estimates for individual field stars can be uncertain. A cluster is especially useful because its stars are approximately coeval and share a common distance and initial chemical environment.

## 6.5 Why this matters

Two stars can both be G2-type stars and still have very different formation histories.

One may be a metal-rich thin-disk star. Another may be a metal-poor halo star. Their temperatures can be similar while their abundances and orbital histories are very different.

> **Important distinction**
>
> - **Stellar population:** a grouping by formation history, chemistry, location and/or motion.
> - **Spectral class:** a classification based mainly on the appearance of a star's spectrum and its effective temperature.
> - **Luminosity class:** a spectral classification related to surface gravity and evolutionary state.

We will now build the physical connection between a star's temperature and the spectrum that we observe.

---

# 7. First understand the light: thermal and blackbody radiation

A star is hot. Its photosphere emits electromagnetic radiation over a wide range of wavelengths.

Much of the observed optical and near-infrared continuum from a normal star can be approximated by **thermal radiation**.

A useful idealisation is a **blackbody**.

A blackbody is an ideal object that absorbs all incident electromagnetic radiation and emits a spectrum determined only by its temperature. No real stellar photosphere is a perfect blackbody, but the model is powerful because it describes the broad shape of the continuum.

### What happens when an object gets hotter?

Think about a piece of metal being heated:

- At first it emits mainly infrared radiation and may not visibly glow.
- As it becomes hotter, it begins to glow dull red.
- At still higher temperatures, it appears orange, yellowish or white.
- At very high temperatures, its spectrum shifts more strongly towards shorter wavelengths.

Stars follow the same broad thermal trend.

Hotter photospheres have their spectral energy distributions shifted towards shorter wavelengths.

### The electromagnetic spectrum

| Region | Approximate wavelength | What it is useful for in stellar astronomy |
|---|---:|---|
| Ultraviolet (UV) | Shorter than ~380–400 nm | Hot stars, ionised gas, energetic stellar atmospheres |
| Visible | ~380–750 nm | Many stellar colours and classical optical spectra |
| Infrared (IR) | Longer than ~700–750 nm | Cool stars, dust-obscured regions, brown dwarfs |

The boundaries are approximate; different fields and instruments use slightly different conventions.

A star does **not** emit only at the wavelength corresponding to its visible colour. It emits a broad distribution of radiation across a large range of wavelengths.

---

# 8. Planck's law: the shape of a stellar spectrum

Planck's law describes the spectral radiance emitted by an ideal blackbody at temperature $T$.

For radiation expressed per unit wavelength:

$$ B_\lambda(T) = \frac{2hc^2}{\lambda^5} \frac{1}{\exp\left(\frac{hc}{\lambda k_{\mathrm B}T}\right)-1} $$

where:

- $B_\lambda(T)$ is spectral radiance per unit wavelength.
- $h$ is Planck's constant.
- $c$ is the speed of light.
- $\lambda$ is wavelength.
- $k_{\mathrm B}$ is Boltzmann's constant.
- $T$ is absolute temperature in kelvin.

The equation looks intimidating, but its physical message is straightforward:

1. The temperature determines the overall shape of the spectrum.
2. A hotter blackbody emits more radiation per unit area.
3. The peak shifts towards shorter wavelengths as temperature increases.
4. The radiation is spread across a broad range of wavelengths, not concentrated at one wavelength.

![Planck blackbody curves for several stellar temperatures](assets/planck_blackbody_curves.png)

The plotted curves are ideal blackbody curves. Real stars have absorption lines and continuum modifications caused by the physical conditions in their atmospheres.

### A small but important technical detail

Planck's law can be written per unit wavelength ($B_\lambda$) or per unit frequency ($B_\nu$). These are not interchangeable by simply replacing frequency with $c/\lambda$; the corresponding spectral-density transformation includes a Jacobian factor.

Therefore, the wavelength of the peak of $B_\lambda$ is not the same numerical wavelength as the peak obtained from $B_\nu$. In this lesson, when we use Wien's wavelength law, we mean the peak of the **wavelength form** of the blackbody spectrum.

---

# 9. Wien's displacement law and the wavelength of peak emission

Wien's displacement law connects the temperature of a blackbody to the wavelength at which its wavelength-based spectral radiance peaks.

$$ \boxed{\lambda_{\max}T = 2.898\times10^{-3}\ \mathrm{m\,K}} $$

A convenient form is:

$$ \lambda_{\max}(\mathrm{nm}) = \frac{2.898\times10^6}{T(\mathrm K)} $$

The hotter the object, the shorter its peak wavelength.

## 9.1 Three examples

### Example 1: The Sun

The Sun's effective temperature is about $5772\ \mathrm K$.

$$ \lambda_{\max} = \frac{2.898\times10^6}{5772} \approx 502\ \mathrm{nm} $$

That peak lies in the visible region, near blue-green wavelengths.

### Example 2: A hot O-type star

For $T=30,000\ \mathrm K$:

$$ \lambda_{\max} = \frac{2.898\times10^6}{30000} \approx 97\ \mathrm{nm} $$

That is in the ultraviolet.

### Example 3: A cool M-type star

For $T=3000\ \mathrm K$:

$$ \lambda_{\max} = \frac{2.898\times10^6}{3000} \approx 966\ \mathrm{nm} $$

That is in the near-infrared.

| Example temperature | Approximate peak wavelength | Spectral region |
|---:|---:|---|
| 30,000 K | 97 nm | Ultraviolet |
| 10,000 K | 290 nm | Ultraviolet |
| 5,772 K | 502 nm | Visible |
| 4,500 K | 644 nm | Red part of visible |
| 3,000 K | 966 nm | Near-infrared |

### Does this mean an O star emits no visible light?

No. This is a common misunderstanding.

The wavelength at the peak is where the blackbody curve is highest. The star still emits radiation over a wide range of wavelengths. A hot O star emits visible light as well as a much larger ultraviolet contribution.

Likewise, a cool M star emits some visible red light even though much of its output lies at longer wavelengths.

OpenStax's blackbody-radiation chapter explains Wien's law and demonstrates how the peak moves to shorter wavelengths for hotter objects. [OpenStax: Blackbody Radiation](https://openstax.org/books/university-physics-volume-3/pages/6-1-blackbody-radiation)

---

# 10. Ultraviolet, visible and infrared: stars emit broad spectra

A star's spectrum is a distribution, not a single colour.

This is crucial when connecting temperature to observed colour.

- A hot star may peak in the UV but still emit strongly in blue and visible wavelengths.
- The Sun peaks in the visible but emits substantial infrared and ultraviolet radiation as well.
- A cool red dwarf emits a large fraction of its energy in the red and infrared.
- Brown dwarfs are often best studied in infrared wavelengths because their atmospheres are so cool.

### Why use different telescopes and detectors?

Different instruments are sensitive to different wavelength ranges.

- Optical instruments can measure visible light and many absorption lines.
- UV telescopes can study hot stars and ionising radiation.
- Near- and mid-infrared instruments can probe cooler stars and dusty regions.
- Radio and submillimetre facilities can trace molecular gas and star-forming environments.

A survey made in visible light and a survey made in infrared do not observe identical versions of the same stellar field. They have different sensitivities, extinction effects, source-confusion limits and target-selection functions.

This will become extremely important when we discuss why catalogues differ.

---

# 11. Why isn't the Sun green?

This is a great question because it reveals the difference between a spectrum's *peak* and the colour we perceive.

The Sun's effective temperature is about 5772 K. Wien's law places the peak of its wavelength-based blackbody curve near 500 nm, in the blue-green part of the visible spectrum.

So why do we not see a green Sun?

Because the Sun does not emit only green light.

Its spectrum is broad across the visible band. It emits substantial blue, green, yellow, orange and red light. When these visible wavelengths reach our eyes together, the response of our three types of cone cells combines to produce a colour sensation close to white.

NASA describes the Sun as appearing white in images because it emits all the visible colours at once; when combined, those colours make white light. [NASA: Why Does NASA Observe the Sun in Different Colors?](https://svs.gsfc.nasa.gov/vis/a010000/a013800/a013859/script_31299_00.html)

### What about the yellow Sun we see from Earth?

The atmosphere changes the appearance of sunlight.

- Shorter wavelengths are scattered more strongly by air molecules.
- The direct sunlight can look slightly yellowish when the Sun is high in the sky.
- Near sunrise and sunset, the light travels through a longer atmospheric path. More blue light is scattered out of the direct beam, so the Sun can appear orange or red.

The Sun's intrinsic spectrum has not suddenly changed temperature at sunset. The path through the atmosphere has changed.

### What about green or orange images of the Sun from NASA?

Scientific images are often made using narrow wavelength filters, including ultraviolet and extreme-ultraviolet bands that human eyes cannot see. The data are then assigned visible colours so that we can interpret the structures.

A green or orange solar image may therefore be a **false-colour representation** of a particular wavelength, not the natural colour of the Sun.

**Teaching takeaway:** The colour you see depends on the spectrum, the observing filter, the detector and the human visual system. A star's apparent colour is not a complete description of its emitted radiation.

---

# 12. From a spectrum to a spectral class

Now we can ask: how do astronomers turn a stellar spectrum into a classification?

When a spectrograph spreads starlight into its component wavelengths, the spectrum usually contains:

1. A broad continuum, whose overall shape is strongly related to temperature.
2. Absorption lines and bands, produced by atoms, ions and molecules in the star's atmosphere.
3. In some cases, emission lines, which can indicate stellar winds, chromospheres, accretion or other energetic processes.

The absorption features are not random. Different atoms and ions absorb at specific wavelengths because their electrons can move between particular energy levels.

This produces a stellar spectral fingerprint.

![Schematic spectral absorption features across the OBAFGKM sequence](assets/spectral_sequence_schematic.png)

## 12.1 Why do absorption lines change with temperature?

The strength of a spectral line depends on several things:

- How many atoms of an element are present.
- Whether those atoms are neutral or ionised.
- Whether their electrons occupy the energy levels needed for a particular transition.
- The pressure and density of the stellar atmosphere.
- The star's rotation and other broadening mechanisms.

Temperature strongly affects excitation and ionisation.

For example, hydrogen Balmer lines are strongest around a temperature of roughly 10,000 K—not because A-type stars have more hydrogen, but because their atmospheric conditions place a particularly large number of hydrogen atoms in the second energy level. Those atoms can then absorb photons and produce strong Balmer absorption features.

At much higher temperatures, hydrogen becomes more ionised. At much lower temperatures, fewer neutral hydrogen atoms have electrons in the required excited state.

This is why hydrogen lines become weaker towards both the hottest and coolest ends of the sequence.

OpenStax discusses this temperature dependence and the history of stellar spectral classification. [OpenStax: The Spectra of Stars and Brown Dwarfs](https://openstax.org/books/astronomy/pages/17-3-the-spectra-of-stars-and-brown-dwarfs)

---

# 13. The O–B–A–F–G–K–M sequence

The standard sequence, from hottest to coolest, is:

$$ \boxed{\mathrm{O\;-\;B\;-\;A\;-\;F\;-\;G\;-\;K\;-\;M}} $$

A familiar mnemonic is:

**Oh Be A Fine Girl/Guy, Kiss Me.**

The order is historical. Early spectral schemes were arranged using the strengths of hydrogen absorption lines. Later work showed that temperature explains much of the sequence, and Annie Jump Cannon reorganised the useful classes into the modern order.

The approximate temperature ranges below are useful teaching values. Exact boundaries depend on subtype and calibration.

| Class | Approx. effective temperature | Typical colour | Main spectral clues |
|---|---:|---|---|
| O | Above 30,000 K | Blue | Ionised helium and highly ionised atoms; weak hydrogen |
| B | 10,000–30,000 K | Blue-white | Neutral helium is prominent; hydrogen is present |
| A | 7,500–10,000 K | White | Strongest hydrogen Balmer absorption |
| F | 6,000–7,500 K | Yellow-white | Strong Ca II H and K; metal lines increasingly important |
| G | 5,200–6,000 K | Yellow / yellow-white | Many metal lines; weaker hydrogen; solar-type spectra |
| K | 3,700–5,200 K | Orange | Strong neutral-metal lines; very weak hydrogen |
| M | 2,400–3,700 K | Red | Molecular bands, especially titanium oxide in many spectra |

## 13.1 O-type stars: the hottest blue stars

**Temperature:** above about 30,000 K  
**Typical colour:** blue  
**Examples:** 10 Lacertae and other hot O-type stars

O-type stars have extremely hot photospheres. Many atoms are highly ionised. Their visible spectra can show ionised helium (especially He II) and lines from highly ionised elements. Neutral hydrogen is relatively less prominent than in cooler stars.

Why are O stars important?

- They emit enormous amounts of ultraviolet radiation.
- They ionise surrounding hydrogen and help create H II regions.
- Their winds can inject energy and momentum into the interstellar medium.
- Their short lifetimes make them useful tracers of very recent star formation.

O stars are rare because the most massive stars are short-lived and because high-mass stars are intrinsically uncommon compared with low-mass stars.

## 13.2 B-type stars: hot blue-white stars

**Temperature:** about 10,000–30,000 K  
**Typical colour:** blue-white  
**Examples:** Rigel and Spica

B-type spectra commonly show strong neutral-helium features, along with hydrogen absorption. They are cooler than O stars but still hot and luminous.

Many B stars live long enough to move away from their exact birth sites, but young B-star associations still provide useful evidence of recent star formation.

## 13.3 A-type stars: the strongest hydrogen Balmer lines

**Temperature:** about 7,500–10,000 K  
**Typical colour:** white  
**Examples:** Sirius A and Vega

A-type stars have the strongest visible hydrogen Balmer absorption lines.

The reason is the population of hydrogen atoms in the second energy level. Near the A-star temperature range, enough neutral hydrogen atoms are in the right state to absorb photons in the Balmer transitions.

At higher temperatures much of the hydrogen is ionised; at lower temperatures too few neutral hydrogen atoms occupy the second level.

This is a beautiful example of how atomic physics allows astronomers to infer the physical conditions of a distant atmosphere.

## 13.4 F-type stars: the transition towards solar-type stars

**Temperature:** about 6,000–7,500 K  
**Typical colour:** yellow-white  
**Examples:** Canopus and Procyon

Hydrogen Balmer lines are still visible but are weaker than in A-type stars. Ionised calcium (especially the Ca II H and K features) and numerous metal lines become increasingly useful.

F-type stars are useful in Galactic studies because their spectra can contain measurable information about chemical composition.

## 13.5 G-type stars: the Sun's family

**Temperature:** about 5,200–6,000 K  
**Typical colour:** yellow or yellow-white  
**Examples:** the Sun (G2 V)

The solar spectrum contains many absorption lines from iron, calcium, sodium and other elements. G-type spectra are particularly useful for detailed chemical-abundance work.

The Sun is classified as **G2 V**:

- G2: spectral subtype, indicating its temperature and spectral features.
- V: luminosity class, indicating a main-sequence dwarf.

The Sun is often used as a reference for stellar abundance measurements.

## 13.6 K-type stars: orange stars

**Temperature:** about 3,700–5,200 K  
**Typical colour:** orange  
**Examples:** Arcturus and Aldebaran

K-type spectra show prominent neutral-metal absorption features. Hydrogen lines are generally weak. Molecular features begin to become more important towards the coolest K stars.

Both K dwarfs and K giants exist. Their temperatures may overlap, but their radii, luminosities and surface gravities are different—one reason the luminosity class is needed.

## 13.7 M-type stars: cool red stars

**Temperature:** about 2,400–3,700 K  
**Typical colour:** red  
**Examples:** Proxima Centauri and Betelgeuse

M-type spectra are rich in molecular absorption bands, particularly titanium oxide (TiO) in many ordinary M-star spectra. Other molecules can also contribute, depending on temperature and chemistry.

M stars include some of the most common stars in the Galaxy: low-mass red dwarfs. They also include enormous red giants and red supergiants.

This is an important warning:

> An M-type spectrum tells us that the photosphere is cool. It does **not** tell us by itself whether the star is a tiny red dwarf or an enormous red supergiant.

That is why we need luminosity classes.

## 13.8 Beyond M: L, T and Y

Astronomers use additional spectral classes for very cool objects, especially brown dwarfs.

| Class | Approximate temperature range | Useful atmospheric features |
|---|---:|---|
| L | ~1,300–2,400 K | Metal hydrides and alkali-metal lines |
| T | ~700–1,300 K | Methane absorption becomes important |
| Y | Generally below ~700 K | Very cool atmospheres; ammonia and other molecular features in suitable cases |

These ranges are approximate and depend on subtype and atmospheric models.

Brown dwarfs do not sustain ordinary long-term hydrogen fusion like main-sequence stars. They cool with time, so their spectral appearance is strongly connected to their age, mass and atmospheric properties.

---

# 14. Subclasses and the information in a spectral type

The letter is only the first part of a spectral classification.

Astronomers subdivide most major spectral classes using numbers from 0 to 9.

For example:

$$ \mathrm{G0 \rightarrow G2 \rightarrow G5 \rightarrow G9} $$

Temperature generally decreases from subtype 0 towards subtype 9 within a class.

A G0 star is hotter than a G9 star. A B0 star is hotter than a B9 star.

The temperature intervals are not exactly equal. The numbers are empirical subdivisions based on comparison with standard spectra.

### What does a spectral type tell us?

A spectral type provides a compact description of the star's photospheric spectral appearance. It is primarily a temperature indicator, but it also reflects atmospheric physics.

It can help us infer:

- Approximate effective temperature.
- Which atomic, ionic and molecular features should be prominent.
- Broad photospheric colour.
- Which models or calibration relations are appropriate.

It does **not**, by itself, tell us:

- The star's mass with high precision.
- Its radius.
- Its total luminosity.
- Its age.
- Its metallicity.
- Whether it belongs to Population I or II.
- Its distance.

For those we need additional measurements and a broader physical model.

---

# 15. Luminosity classes: why the spectral letter is not enough

Imagine two stars with approximately the same effective temperature: both are around 3,600 K.

One is a small red dwarf. The other is a red supergiant.

Their photospheres have similar temperatures, so their broad spectral appearance can both fall in the M class. But their radii and total luminosities differ enormously.

The spectral letter alone cannot distinguish them.

The **Morgan–Keenan (MK) system** therefore combines a spectral type with a luminosity class.

### Common luminosity classes

| Roman numeral | Name | General description |
|---|---|---|
| 0 | Hypergiant (used for some extreme stars) | Exceptionally luminous |
| Ia | Bright supergiant | Very luminous supergiant |
| Iab | Intermediate supergiant | Between Ia and Ib |
| Ib | Less luminous supergiant | Supergiant |
| II | Bright giant | More luminous than ordinary giants |
| III | Giant | Expanded, luminous star |
| IV | Subgiant | Evolving away from the main sequence |
| V | Main-sequence dwarf | Core hydrogen-burning star |

The Sun is **G2 V**. Betelgeuse is commonly classified around **M1–M2 Ia–Iab**. Both are cool-to-intermediate temperature stars relative to the full stellar sequence, but their radii and luminosities are very different.

## 15.1 Why can spectra reveal luminosity class?

The key physical quantity is surface gravity:

$$ g=\frac{GM}{R^2} $$

where:

- $G$ is the gravitational constant.
- $M$ is stellar mass.
- $R$ is stellar radius.

A giant or supergiant has a very large radius. Its surface gravity is usually lower than that of a main-sequence star of comparable mass.

Surface gravity affects atmospheric pressure and density. Pressure influences the appearance of spectral lines through processes such as pressure broadening and changes in the relative strengths of gravity-sensitive lines.

Astronomers compare the observed spectrum with standard stars of known classification and use diagnostic line ratios and profiles to estimate luminosity class.

This is not simply “broad line = dwarf” or “narrow line = giant”. The classification uses multiple features and temperature-dependent standards.

## 15.2 Why luminosity class matters

It helps distinguish stars that have similar temperatures but different evolutionary states and surface gravities.

For instance:

- A K V star is a K-type main-sequence dwarf.
- A K III star is a K-type giant.
- A K I star is a K-type supergiant.

Their spectra and physical properties are not interchangeable.

The luminosity class helps constrain a star's likely radius, evolutionary state and luminosity range. It is a spectral classification, not a direct measurement of radius.

---

# 16. Connect temperature, radius, luminosity, colour and brightness

We now have enough physics to connect the main stellar quantities.

## 16.1 Stefan–Boltzmann law: energy emitted per unit surface area

The total radiative flux from a blackbody surface is:

$$ \boxed{F=\sigma T^4} $$

where:

- $F$ is energy emitted per unit surface area per unit time.
- $\sigma$ is the Stefan–Boltzmann constant.
- $T$ is temperature in kelvin.

The Stefan–Boltzmann constant is approximately:

$$ \sigma=5.6704\times10^{-8}\ \mathrm{W\,m^{-2}\,K^{-4}} $$

This law tells us that the emitted energy per unit surface area increases very rapidly with temperature.

If the temperature doubles:

$$ F_2=\sigma(2T)^4=16\sigma T^4=16F_1 $$

So the surface flux increases by a factor of 16.

## 16.2 Total luminosity depends on radius as well

A star's total luminosity is its surface flux multiplied by its surface area:

$$ L=4\pi R^2F $$

Using the Stefan–Boltzmann law:

$$ \boxed{L=4\pi R^2\sigma T_{\mathrm{eff}}^4} $$

This is one of the most important equations in stellar astrophysics.

It says that luminosity depends on:

1. Surface temperature, through $T^4$.
2. Radius, through $R^2$.

### Example: two stars at the same temperature

Suppose Star A has radius $R_\odot$ and Star B has radius $100R_\odot$. If their temperatures are equal:

$$ \frac{L_B}{L_A} = \left(\frac{100R_\odot}{R_\odot}\right)^2 =10,000 $$

Star B is 10,000 times more luminous even though its surface temperature is the same.

This is why a red supergiant can be enormously luminous while a red dwarf is faint.

## 16.3 Luminosity versus apparent brightness

Luminosity is intrinsic. Apparent brightness is what reaches the telescope.

Ignoring extinction for the moment, the inverse-square law gives:

$$ F_{\mathrm{obs}}=\frac{L}{4\pi d^2} $$

where $d$ is distance.

If distance doubles, observed flux becomes one-quarter. If distance triples, observed flux becomes one-ninth.

A luminous star can look faint if it is far away. A faint star can look bright if it is close enough.

Astronomers therefore distinguish:

- **Apparent magnitude ($m$):** how bright an object appears from Earth.
- **Absolute magnitude ($M$):** how bright it would appear at 10 parsecs.

The distance modulus, including extinction, is:

$$ \boxed{ m-M = 5\log_{10}\left(\frac{d}{10\ \mathrm{pc}}\right)+A } $$

where $A$ is extinction in the relevant photometric band.

If extinction is negligible:

$$ m-M=5\log_{10}(d)-5 $$

when $d$ is in parsecs.

## 16.4 Colour index: measuring colour rather than describing it

Astronomers use photometric filters to measure brightness at selected wavelength ranges.

A simple historical system is UBV:

| Filter | Approximate band | Broad region |
|---|---:|---|
| U | ~360 nm | Ultraviolet |
| B | ~420 nm | Blue |
| V | ~540 nm | Visible |

The colour index is a difference between magnitudes:

$$ \boxed{B-V=m_B-m_V} $$

Because magnitudes run backwards, a blue star that is relatively bright in the B filter has a small or negative $B-V$ value. A redder star has a larger positive value.

Approximate examples:

| Example | Approximate $B-V$ |
|---|---:|
| Hot blue star | Negative, often around -0.3 |
| Vega | Around 0.0 |
| Sun | Around +0.65 |
| Orange giant | Around +1 |
| Cool red star | Often above +1.4 |

These are illustrative values, not universal constants.

## 16.5 Interstellar reddening: the observed colour can be misleading

Dust between the star and the observer scatters and absorbs light. In ordinary diffuse interstellar dust, shorter wavelengths are often attenuated more strongly than longer wavelengths.

A star can therefore appear:

- Fainter than it intrinsically is.
- Redder than its true photospheric colour.

The colour excess is:

$$ E(B-V)=(B-V)_{\mathrm{observed}}-(B-V)_0 $$

where $(B-V)_0$ is the intrinsic colour.

A commonly used approximation for diffuse Milky Way dust is:

$$ A_V\approx R_V E(B-V) $$

with $R_V\approx3.1$ often adopted as a typical value. This is not universal; the dust grain properties and line of sight can change the extinction law.

This is why infrared observations are especially useful for studying regions such as the dusty Galactic plane and Galactic centre.

---

# 17. The Hertzsprung–Russell diagram: the stellar family portrait

We have now discussed temperature, spectral type, colour, radius and luminosity. The Hertzsprung–Russell (H–R) diagram brings two of the most important stellar properties together.

A traditional H–R diagram plots:

- **Horizontal axis:** effective temperature or spectral type.
- **Vertical axis:** luminosity or absolute magnitude.

The axes have a convention that can feel unusual at first:

- Hot stars are on the **left**.
- Cool stars are on the **right**.
- Luminous stars are at the **top**.
- Faint stars are at the **bottom**.

![Illustrative H–R diagram showing the main sequence, giants, supergiants and white dwarfs](assets/hr_diagram_schematic.png)

The plotted points in this figure are a teaching illustration, not a measured star catalogue.

## 17.1 The main sequence

The main sequence is the diagonal band running from the upper left to the lower right.

These stars generate energy mainly through hydrogen fusion in their cores.

Examples:

- O-type main-sequence stars at the hot, luminous end.
- B-, A-, F-, G- and K-type main-sequence stars.
- M-type red dwarfs at the cool, faint end.

The Sun is a G2 V star and lies in the middle of the main sequence.

A key pattern is that the more massive main-sequence stars are generally hotter and more luminous than lower-mass main-sequence stars.

## 17.2 The giant branch

Giants occupy the upper-right part of the H–R diagram.

They are relatively cool but luminous because their radii are large.

As a star evolves away from the main sequence, its internal structure changes. Its outer envelope can expand and cool while its total luminosity rises.

This creates a red-giant region above the main sequence.

## 17.3 Supergiants

Supergiants occupy the upper part of the diagram. They can be hot and blue, cool and red, or intermediate in temperature.

Their large radii allow them to have enormous luminosities.

## 17.4 White dwarfs

White dwarfs are hot but faint because their radii are very small—often comparable to Earth's radius.

They appear in the lower-left portion of the diagram:

- High temperature.
- Low total luminosity.
- Small emitting surface area.

This is a useful reminder that a high surface temperature does not automatically imply a high luminosity.

## 17.5 How do spectral and luminosity classifications appear on the H–R diagram?

| Classification | Typical H–R location |
|---|---|
| O V, B V, A V, F V, G V, K V, M V | Main sequence, from hot/luminous to cool/faint |
| Luminosity class IV | Subgiant region, just above the main sequence |
| Luminosity class III | Giant region, especially the upper-right for red giants |
| Luminosity classes I and II | Upper H–R diagram; supergiants and bright giants |
| White dwarfs | Lower-left: hot but low luminosity |

A luminosity class is related to the star's gravity-sensitive spectrum, and the H–R diagram shows where stars with those physical properties tend to lie.

### What about Population I and Population II?

This is an important subtlety:

**Population I and Population II are not simply two labelled regions of the H–R diagram.**

The diagram primarily shows temperature and luminosity. It does not directly show metallicity, orbital history or formation environment.

However, stellar populations can produce recognisable patterns:

- The main-sequence turnoff in a star cluster gives information about age.
- Old globular clusters show characteristic turnoff points and giant branches.
- Metallicity changes stellar colours, temperatures and evolutionary tracks.
- Different populations can occupy slightly different sequences because their chemical compositions differ.

To identify a Population II star confidently, astronomers combine its H–R position with chemical abundance, age and kinematics.

---

# 18. What the H–R diagram can and cannot tell us about populations

The H–R diagram is extraordinarily powerful, but it is not a complete description of a star.

### It can help us infer:

- Whether a star is on the main sequence or has evolved.
- Approximate effective temperature.
- Luminosity and evolutionary state when distance and extinction are known.
- The turnoff age of a coeval cluster.
- The presence of giant and white-dwarf sequences.
- Differences between stellar populations when combined with chemical information.

### It cannot independently tell us:

- The full chemical composition.
- The star's exact age.
- Its Galactic orbit.
- Whether it is Population I or II with certainty.
- Whether it is an unresolved binary.
- Whether a missing region of the diagram is a real physical absence or a survey-selection effect.

### Real observation: Gaia's H–R diagram

ESA published a famous H–R diagram using more than **four million stars within about 5,000 light-years** from Gaia's second data release.

The diagram showed the main sequence, giant branch and white-dwarf sequence in remarkable detail. It included more than **35,000 white dwarfs**, compared with only a handful with similarly reliable distance information in the Hipparcos-era diagram.

This is a powerful real-world example of a better astrometric catalogue revealing stellar structures that were previously difficult to see.

[ESA: Gaia's Hertzsprung–Russell diagram](https://www.esa.int/Science_Exploration/Space_Science/Gaia/Gaia_s_Hertzsprung-Russell_diagram)

---

# 19. Observational selection effects: the telescope chooses the sample

Now move from the idealised H–R diagram to the real observing process.

Imagine the Milky Way contains an enormous number of stars. You point a telescope towards one region and produce a catalogue of detected objects.

It is tempting to assume that the catalogue represents the true stellar population in that region.

But a telescope does not detect every object.

A survey has a limiting sensitivity, wavelength coverage, angular resolution, exposure time, sky footprint, target-selection rules and data-processing pipeline. Each of these can change which stars enter the final catalogue.

This creates **observational selection effects**.

> **The observed stellar sample is not automatically a random or representative sample of the underlying population.**

## 19.1 Magnitude selection: bright stars are easier to detect

Every survey has a detection limit. A source fainter than that limit may not be detected reliably.

Suppose a hypothetical optical survey is complete only to an apparent magnitude of approximately $m=20$.

The apparent magnitude is related to absolute magnitude, distance and extinction:

$$ m-M=5\log_{10}\left(\frac{d}{10\ \mathrm{pc}}\right)+A $$

Consider two stars at the same distance:

- A low-luminosity red dwarf may be too faint to detect.
- A luminous giant may be easily detectable.

The giant can remain visible at much greater distances.

![Magnitude selection: different stellar luminosities reach different distances in a magnitude-limited survey](assets/magnitude_selection_effect.png)

This is a fundamental source of bias in distant stellar catalogues.

## 19.2 Malmquist bias: bright stars become overrepresented

In a magnitude-limited survey, intrinsically luminous stars can be detected over a much larger volume than faint stars.

For a star with absolute magnitude $M$, ignoring extinction and assuming a sharp apparent-magnitude limit $m_{\mathrm{lim}}$:

$$ d_{\max} = 10^{(m_{\mathrm{lim}}-M+5)/5}\ \mathrm{pc} $$

The accessible volume scales as:

$$ V_{\max}\propto d_{\max}^3 $$

Therefore:

$$ V_{\max}\propto 10^{-0.6M} $$

A difference of only a few magnitudes can produce a large difference in the volume over which a star can be observed.

This is related to **Malmquist bias**: magnitude-limited samples can be biased towards intrinsically brighter objects because those objects can be observed farther away and therefore occupy a larger sampled volume.

It does not mean that the Galaxy has more giants than dwarfs. It may mean that the survey is much more capable of finding giants at large distances.

## 19.3 Colour selection: surveys can deliberately exclude stars

Astronomers often select targets using colour cuts.

For example, a survey might decide to obtain spectra only for sources satisfying a range of $(g-r)$ colour and apparent magnitude.

A star outside the colour range may be detected in the imaging catalogue but never selected for spectroscopy.

A real example comes from the Sloan Digital Sky Survey's SEGUE stellar target selection. Its documented G-star selection used:

$$ 14.0 < r < 20.2 $$

and:

$$ 0.48 < (g-r) < 0.55 $$

Its K-dwarf selection used a different magnitude and colour range.

These cuts were scientifically useful because SEGUE had specific population-study goals. But they also mean that the resulting spectroscopic sample is not an unbiased census of all stars.

[SDSS: SEGUE Stellar Target Selection](https://www.sdss4.org/dr16/algorithms/segue_target_selection_details/)

## 19.4 Dust obscuration and reddening

Interstellar dust can:

- Reduce the received flux.
- Change the observed colour.
- Hide stars behind dense clouds.
- Make optical catalogues incomplete in certain directions.

A survey looking through the Galactic plane may therefore find fewer optical sources in dusty regions than expected from the true stellar density.

Infrared surveys reduce some of the extinction problem, but they introduce their own selection effects, including different angular resolution, background emission and source-confusion limits.

## 19.5 Crowding and source confusion

In a dense stellar field, two stars may be so close together on the sky that the instrument cannot reliably separate them.

Possible outcomes include:

- The two stars are detected as one blended source.
- One star is detected and the other is missed.
- The photometry is assigned to the wrong source.
- The astrometry becomes unreliable.
- The catalogue contains spurious detections.

This is particularly important in globular clusters, the Galactic bulge and crowded star-forming regions.

**Real Gaia example:** Gaia EDR3 documentation notes that incompleteness in close pairs begins below angular separations of roughly 1.5 arcseconds and drops rapidly below about 0.7 arcseconds. The exact behaviour depends on brightness and observing circumstances.

[Gaia EDR3 documentation: close-source limitations](https://gea.esac.esa.int/archive/documentation/GEDR3/)

## 19.6 Bright-end saturation

Selection effects do not only affect faint stars.

Very bright objects can saturate a detector or require special observing modes. Some surveys have bright limits, saturated-source flags or reduced measurement quality for extremely bright stars.

A catalogue may therefore be less complete or less homogeneous at both the bright and faint ends.

## 19.7 Sky coverage and observing conditions

Not every patch of sky is observed with the same depth or under the same conditions.

For ground-based surveys, sensitivity may vary with:

- Atmospheric seeing.
- Airmass.
- Cloud cover and transparency.
- Sky brightness and moonlight.
- Exposure time.
- Filter transmission.
- Detector response.
- Background nebulosity.

For space-based surveys, atmospheric seeing is removed, but detector saturation, stray light, scanning pattern, exposure history, crowding and calibration remain important.

A field observed for longer may reveal fainter stars than a field observed for a shorter time.

## 19.8 Spectroscopic targeting and limited fibres

Imaging surveys can detect many sources, but spectroscopy is more expensive in observing time and instrument resources.

A spectroscopic survey may have:

- A fixed number of fibres or slits.
- A limited exposure time.
- Minimum signal-to-noise requirements.
- Target priorities.
- A colour- and magnitude-based selection algorithm.

As a result, the spectroscopic sample may be a carefully chosen subset of the imaging catalogue—not a random subset.

## 19.9 Proper-motion and variability selection

A survey selecting high-proper-motion stars will favour certain combinations of distance and transverse velocity.

A variability survey depends on cadence: how often the sky was observed and how long the survey lasted. A periodic star can be missed or mischaracterised if the observations are too sparse or badly timed.

Selection therefore depends not only on how bright a star is, but also on how it moves and changes with time.

---

# 20. We cannot observe all stars under the same conditions

This point deserves its own section because it is easy to underestimate.

Imagine comparing two stars:

- One is bright, isolated and nearby.
- The other is faint, crowded by neighbouring sources, behind dust and close to the detection limit.

Even if both are real stars, the quality of their measured properties will be very different.

The first may have:

- High signal-to-noise photometry.
- A precise parallax.
- A high-quality spectrum.
- Reliable colour measurements.

The second may have:

- Large photometric errors.
- A noisy or absent spectrum.
- A poorly constrained parallax.
- Blended flux.
- An uncertain temperature and metallicity.

This means that an analysis that treats every catalogue row as equally reliable can produce misleading results.

### Observations are filtered through an instrument and a pipeline

```mermaid
flowchart TD
    A["Underlying stellar population"] --> B["Light travels through space"]
    B --> C["Distance and interstellar dust"]
    C --> D["Telescope / detector / filter"]
    D --> E["Exposure, background, seeing and resolution"]
    E --> F["Source detection and measurement pipeline"]
    F --> G["Survey target-selection rules"]
    G --> H["Final catalogue"]
    H --> I["Scientific sample after quality cuts"]
    I --> J["Interpretation with selection function and uncertainties"]
```

The catalogue is the end product of all these stages.

A source can fail to appear at several points:

- It may be too faint.
- It may be blended with a neighbour.
- Its light may be heavily extinguished.
- It may fall outside the survey footprint.
- It may not satisfy the colour cuts.
- It may not receive a spectroscopic fibre.
- Its data may fail quality criteria.

**The absence of a star from a catalogue does not prove that the star is physically absent from that region.**

---

# 21. Catalogue completeness: how much have we actually found?

Suppose a survey catalogue contains 100,000 entries.

Does that mean 100,000 stars exist in the region and all have been detected?

No. Some real stars may have been missed, and some catalogue entries may be galaxies, quasars, artefacts or blended sources.

## 21.1 What is catalogue completeness?

Completeness is the fraction of a defined underlying population that is successfully detected and included in the catalogue.

A simple definition is:

$$ \boxed{ C=\frac{N_{\mathrm{detected}}}{N_{\mathrm{true}}} } $$

For example, suppose a region contains 10,000 stars brighter than a defined magnitude limit, and the survey detects 9,000 of them:

$$ C=\frac{9000}{10000}=0.90=90\% $$

This is 90% completeness **for that particular definition of the sample**.

## 21.2 Completeness is not one universal number

A catalogue can be highly complete for bright stars and incomplete for faint stars.

It can be complete in an uncrowded field but incomplete in a globular cluster.

It can detect blue stars well but have a different completeness for very red stars.

A realistic completeness function therefore depends on several variables:

$$ C=C(m,\mathrm{colour},\alpha,\delta,\rho,\mathrm{background},\ldots) $$

where:

- $m$ is apparent magnitude.
- Colour describes the source spectrum.
- $\alpha,\delta$ are sky coordinates.
- $\rho$ is local source density or crowding.
- Background includes sky brightness and diffuse emission.

![Illustrative completeness curves for crowded and low-crowding fields](assets/catalogue_completeness_curve.png)

The plotted curves are illustrative. A real survey must estimate its own recovery efficiency.

## 21.3 How do astronomers measure completeness?

The true number of stars is usually not known perfectly. Astronomers therefore estimate completeness using techniques such as:

### Method A: Artificial-star or injection–recovery tests

1. Create artificial stars with known magnitudes and colours.
2. Insert them into the real science images.
3. Run the same source-detection and measurement pipeline.
4. Check how many injected sources are recovered.
5. Repeat over different magnitudes, colours and positions.

Then:

$$ C(m,\mathrm{colour},\mathrm{position}) = \frac{N_{\mathrm{recovered}}}{N_{\mathrm{injected}}} $$

This is one of the most direct ways to estimate detection completeness, especially in crowded optical and infrared images.

### Method B: Comparison with a deeper reference catalogue

If another survey has deeper observations of the same region, astronomers can cross-match sources and estimate how many objects the shallower survey missed.

This comparison must account for differences in wavelength, resolution, source classification and astrometric matching.

### Method C: Repeat observations

Repeated observations can reveal objects that were missed in some exposures or under certain conditions. They can also help identify variable sources and unstable measurements.

## 21.4 Completeness, purity and accuracy are different

| Concept | Question it answers |
|---|---|
| Completeness | What fraction of real objects did we detect? |
| Purity / reliability | What fraction of catalogue entries are genuine objects of the desired type? |
| Accuracy | How close are the measurements to the true values? |
| Precision | How tightly are repeated measurements or estimated values constrained? |

Example:

There are 10,000 real stars in a defined region. A catalogue contains 8,000 entries, of which 7,600 are genuinely stars from the target population.

$$ \mathrm{Completeness}=\frac{7600}{10000}=76\% $$

$$ \mathrm{Purity}=\frac{7600}{8000}=95\% $$

The catalogue has high purity but only 76% completeness for this target population.

It is mostly correct about the sources it includes, but it has missed many real stars.

### A real-world warning: source count is not full characterisation

Gaia DR3 contains **1,811,709,771 sources**. That does not mean every one of those sources has a high-resolution spectrum, a precise radial velocity, a measured metallicity and a reliable age.

Gaia's different data products cover different subsets of the full source catalogue.

For example, Gaia DR3 includes mean low-resolution BP/RP spectra for roughly 219 million sources and mean RVS spectra for roughly one million sources. The catalogue's source count and the number of sources with a particular measurement are therefore very different quantities.

[Gaia DR3 content summary](https://www.gaia.ac.uk/data-releases/gaia-data-release-3/)

---

# 22. Measurement uncertainties: what do the error bars mean?

Even when a star is detected, its physical properties are not known perfectly.

A catalogue may report a temperature of 5800 K, a parallax of 1.2 mas, or a metallicity of -0.8 dex. Each value has uncertainty.

For scientific analysis, the uncertainty is part of the measurement—not an optional decoration.

## 22.1 Random uncertainties

Random uncertainties cause measurements to fluctuate.

Examples:

- Photon-counting noise.
- Detector read noise.
- Background noise.
- Atmospheric fluctuations.
- Uncertainty in fitting a spectral line.
- Imperfect centroid measurement.

If a detector receives $N$ photons and photon counting is approximately Poissonian, the standard deviation is roughly:

$$ \sigma_N\approx\sqrt{N} $$

The signal-to-noise ratio is approximately:

$$ \mathrm{SNR}\approx\frac{N}{\sqrt{N}}=\sqrt{N} $$

Thus collecting 100 times more photons improves the photon-limited signal-to-noise ratio by a factor of 10.

## 22.2 Systematic uncertainties

Systematic uncertainties shift measurements in a consistent way.

Examples:

- Incorrect calibration or photometric zero point.
- Imperfect detector modelling.
- A systematic parallax offset.
- An inaccurate atmospheric model.
- Incorrect extinction correction.
- A bias in the data-processing pipeline.

Repeating the same observation many times does not automatically remove a systematic error.

A measurement can be very precise but still systematically wrong.

## 22.3 Parallax uncertainty and distance

Parallax is one of the most useful ways to measure stellar distance.

As Earth moves around the Sun, a nearby star appears to shift slightly against much more distant background sources.

The basic relation is:

$$ d(\mathrm{pc})=\frac{1}{p(\mathrm{arcsec})} $$

or:

$$ d(\mathrm{pc})=\frac{1000}{p(\mathrm{mas})} $$

where $p$ is parallax.

For example, if:

$$ p=10\ \mathrm{mas} $$

then:

$$ d=100\ \mathrm{pc} $$

If:

$$ p=1\ \mathrm{mas} $$

then:

$$ d=1000\ \mathrm{pc} $$

The farther away the star is, the smaller its parallax becomes. At some distance, the parallax signal is comparable to its uncertainty.

### Why does fractional parallax error matter?

Suppose a star has:

$$ p=1.0\pm0.1\ \mathrm{mas} $$

Its fractional parallax uncertainty is 10%.

Now consider:

$$ p=0.2\pm0.1\ \mathrm{mas} $$

The fractional uncertainty is 50%.

The second distance estimate is much less secure.

When the fractional parallax uncertainty is small, the approximate fractional distance uncertainty is:

$$ \frac{\sigma_d}{d}\approx\frac{\sigma_p}{p} $$

But when the fractional uncertainty becomes large, simply inverting the measured parallax can produce biased distance estimates. Astronomers then use probability distributions and Bayesian methods, with an appropriate distance prior.

### Can a measured parallax be negative?

Yes. A catalogue can contain a negative measured parallax.

This does **not** mean that the star has a negative physical distance. It means that noise and the astrometric fitting process have produced a measured value below zero.

Do not calculate a physical distance by simply inverting a negative parallax.

## 22.4 Real Gaia example: fainter stars have larger astrometric uncertainties

Gaia EDR3 documentation gives representative five-parameter parallax uncertainties such as:

| Gaia G magnitude | Typical parallax uncertainty |
|---:|---:|
| Brighter than 15 | ~0.02–0.03 mas |
| 17 | ~0.07 mas |
| 20 | ~0.5 mas |
| 21 | ~1.3 mas |

These are typical values, not promises for every individual star. The uncertainty depends on source properties, sky position and the astrometric solution.

![Representative Gaia EDR3 parallax uncertainty versus apparent G magnitude](assets/gaia_parallax_uncertainty.png)

[ESA Gaia EDR3 documentation: astrometric uncertainties](https://gea.esac.esa.int/archive/documentation/GEDR3/)

## 22.5 Photometric uncertainty and colour

Suppose the measured magnitudes are:

$$ m_B=12.00\pm0.02 $$

$$ m_V=11.50\pm0.02 $$

Then:

$$ B-V=m_B-m_V=0.50 $$

For independent errors, uncertainty propagation gives:

$$ \sigma_{B-V} = \sqrt{\sigma_B^2+\sigma_V^2} $$

$$ \sigma_{B-V} = \sqrt{0.02^2+0.02^2} \approx0.028 $$

So the result is:

$$ B-V=0.500\pm0.028 $$

That uncertainty affects any temperature estimate derived from colour.

## 22.6 Spectroscopic uncertainty

Spectroscopic measurements depend on:

- Spectral resolution.
- Signal-to-noise ratio.
- Wavelength calibration.
- Continuum placement.
- Stellar rotation and line broadening.
- Blending between spectral lines.
- The atmospheric model used in the fit.

A noisy spectrum may not constrain weak iron lines well. A metallicity estimate might therefore be reported as:

$$ [\mathrm{Fe/H}]=-1.2\pm0.2 $$

The uncertainty tells us how much confidence to place in the inferred chemical abundance.

## 22.7 Unresolved binaries can distort measurements

Suppose two stars orbit one another but the telescope cannot separate them.

The catalogue may record one blended source.

Consequences:

- The measured flux is the combined flux.
- The colour may differ from either star individually.
- Spectral lines may overlap.
- The source can be placed incorrectly on an H–R diagram.
- A binary can be mistaken for a single unusually luminous star.

For two equal-brightness stars, the combined source is brighter by:

$$ \Delta m=-2.5\log_{10}(2)\approx-0.75\ \mathrm{mag} $$

So an unresolved equal-mass/equal-luminosity binary can appear about 0.75 magnitudes brighter than one component.

This produces a secondary sequence above the main sequence in some colour–magnitude diagrams.

---

# 23. Why can nearby and distant stellar samples look so different?

This is the point where stellar populations, spectral classes, luminosity, dust, selection effects and measurement uncertainties all come together.

Suppose we construct two catalogues:

- **Sample A:** stars within 100 parsecs of the Sun.
- **Sample B:** stars several thousand parsecs away.

We plot their spectral-type distributions.

Perhaps Sample A contains many M-type dwarfs, while Sample B contains a larger fraction of giants and luminous stars.

Does this mean the distant region physically contains a different kind of star?

Possibly—but selection effects must be considered first.

## 23.1 Nearby samples can include intrinsically faint stars

Nearby stars deliver more flux to the telescope because their light has travelled a shorter distance.

A faint red dwarf can therefore be detected nearby even though the same type of star would be too faint at several thousand parsecs.

Nearby samples can include:

- Large numbers of low-luminosity M dwarfs.
- Nearby white dwarfs.
- A broader range of main-sequence luminosities.
- More stars with accurately measured parallaxes.

This is especially true for a well-defined volume-limited sample with sufficiently deep data.

## 23.2 Distant magnitude-limited samples favour luminous stars

At large distances, many low-luminosity dwarfs fall below the survey limit.

Luminous giants and supergiants remain detectable.

A distant catalogue can therefore become dominated by bright objects even if those objects are rare in the true underlying population.

This is a selection effect, not necessarily a real change in the stellar initial mass distribution.

## 23.3 Different Galactic regions really do have different populations

There is also a real astrophysical effect.

A sample close to the Galactic plane is likely to include a larger contribution from the thin disk, while a sample several kiloparsecs above the plane may contain a larger fraction of thick-disk and halo stars.

These components have different average ages, metallicity distributions and orbital properties.

So two catalogues can differ for two reasons at once:

1. **Real Galactic differences:** the underlying stellar populations are genuinely different.
2. **Observational differences:** the telescope and survey are more sensitive to some stars than others.

The scientific challenge is to separate these explanations.

## 23.4 Dust changes the distant sample

Distant stars, particularly those near the Galactic plane, may be viewed through more interstellar dust.

This can make them fainter and redder, changing both the detection probability and the inferred spectral or temperature distribution.

Optical catalogues can therefore under-represent stars behind dense dust clouds.

## 23.5 Proper motion changes with distance

The relationship between transverse velocity and proper motion is:

$$ v_t(\mathrm{km\,s^{-1}}) = 4.74\, \mu(\mathrm{arcsec\,yr^{-1}}) \,d(\mathrm{pc}) $$

For the same transverse velocity, a more distant star has a smaller proper motion.

A survey selecting high-proper-motion objects will therefore favour nearby stars and/or stars with unusually high transverse velocities.

That can produce a sample with a different kinematic and population mix from an all-sky magnitude-limited survey.

## 23.6 A nearby-versus-distant comparison

| Feature | Nearby, volume-limited sample | Distant, magnitude-limited sample |
|---|---|---|
| Faint M dwarfs | More likely to be detected | Often missed |
| White dwarfs | Nearby examples are accessible | Faint ones become difficult |
| Giants | Present, but not necessarily dominant by number | Often overrepresented |
| Supergiants | Rare in a small local volume | Detectable over large distances |
| Parallax | Usually larger and easier to measure | Smaller and often less precise |
| Dust | Often less extinction along the line of sight | Can be substantial, especially in the disk |
| Spatial population | Mainly local solar-neighbourhood mix | Depends strongly on direction and height |
| Proper motion | Larger for a given transverse velocity | Smaller for a given transverse velocity |

### The central lesson

A nearby and a distant sample can look different even when they are drawn from the same underlying stellar population, simply because the faint stars disappear below the detection limit at large distances.

They can also look different because the Milky Way itself changes with position.

A sound analysis must model both effects.

---

# 24. How to account for selection effects in a real stellar catalogue

When analysing a catalogue, do not begin by plotting every row and interpreting the pattern as the Galaxy.

Start by defining what population you want to study.

## Step 1: Define the scientific sample

An example:

> Main-sequence G-type stars within 100 pc, with reliable astrometry and usable photometry.

This definition is much better than “all yellow stars”.

Specify:

- Sky region.
- Distance range.
- Spectral or colour range.
- Luminosity class.
- Magnitude range.
- Required measurements.
- Data-quality thresholds.
- Whether binaries and variables are included.

## Step 2: Read the survey documentation

Before analysing a catalogue, find out:

- Which telescope and instrument collected the data?
- Which wavelength bands were observed?
- What is the nominal magnitude limit?
- What are the bright and faint limits?
- What is the angular resolution?
- Which sky areas were observed?
- What target-selection rules were used?
- Which measurements are available for each source?
- What are the known systematic limitations?

A catalogue's documentation is part of the scientific data.

## Step 3: Inspect data quality and missingness

Example Gaia fields you may encounter include:

| Field | Meaning / use |
|---|---|
| `source_id` | Source identifier |
| `ra`, `dec` | Sky position |
| `parallax` | Measured parallax |
| `parallax_error` | Parallax uncertainty |
| `pmra`, `pmdec` | Proper motion |
| `phot_g_mean_mag` | Mean G-band magnitude |
| `bp_rp` | BP–RP colour |
| `teff_gspphot` | Estimated effective temperature, where available |
| `lum_flame` | Estimated luminosity, where available |
| `ruwe` | Astrometric goodness-of-fit diagnostic |

These are examples; not every Gaia release or source has every field.

Do not assume that a missing temperature or metallicity means the star has no such physical property. It may simply mean that the relevant data product was not available or could not be estimated reliably.

## Step 4: Apply quality filters carefully

A quality filter should be motivated by the science question.

For example:

- Remove or flag sources with unreliable astrometric solutions.
- Retain measurement errors.
- Check for blended sources and close neighbours.
- Inspect the photometric quality diagnostics.
- Be cautious with highly uncertain parallaxes.
- Do not automatically exclude every source with a non-positive parallax.

A common mistake is to apply a very strict quality cut and then forget that the cut itself changes the sample.

## Step 5: Correct for extinction when needed

For a colour index:

$$ (B-V)_0=(B-V)_{\mathrm{observed}}-E(B-V) $$

For a magnitude:

$$ m_0=m_{\mathrm{observed}}-A $$

Use extinction estimates appropriate to the wavelength band and the line of sight. Extinction coefficients are not the same in every filter.

## Step 6: Model the selection function

A selection function describes the probability that an object with given properties enters the final catalogue or analysis sample.

A simple schematic version is:

$$ S=S(m,\mathrm{colour},\mathrm{position},\mathrm{crowding},\ldots) $$

For a magnitude-limited survey, calculate the maximum distance or volume over which a star could have been detected.

A common conceptual weight is:

$$ w_i=\frac{1}{V_{\max,i}} $$

where $V_{\max,i}$ is the accessible volume for star $i$.

This can help correct magnitude-selection effects, but it is not a magic correction. You must also account for sky coverage, extinction, spatial-density variation and the actual target-selection rules.

## Step 7: Compare like with like

When comparing nearby and distant samples:

- Use the same wavelength bands if possible.
- Apply the same spectral or colour definitions.
- Compare matched distance or volume ranges.
- Correct or model extinction.
- Account for the survey's selection function.
- Keep measurement uncertainties.
- Avoid mixing stars with very different quality levels without modelling them.

## Step 8: Report what the catalogue cannot tell you

A scientifically useful result includes:

- The sample definition.
- The survey footprint.
- Magnitude and colour limits.
- Completeness estimates.
- Quality cuts.
- Known biases.
- Measurement uncertainties.
- The range of conclusions that remain robust.

A catalogue analysis is stronger when it states its limitations clearly.

---

# 25. Real survey examples: Gaia and SDSS/SEGUE

## 25.1 Gaia: an enormous catalogue, but different information for different sources

Gaia is an ESA astrometry mission designed to map positions, distances, motions, brightnesses and other properties of astronomical sources.

Gaia DR3 contains **1,811,709,771 sources**.

But different measurements cover different subsets:

- Positions and photometry are available for very large numbers of sources.
- Astrometry is not equally complete or precise for every source.
- Radial velocities are available for a much smaller subset.
- Low-resolution BP/RP spectra cover a much smaller subset than the total source catalogue.
- High-resolution RVS spectra cover a smaller subset still.

This is a major observational lesson:

**A source being present in a catalogue does not mean that every physical parameter has been measured for that source.**

Gaia's scanning pattern, source brightness, crowding, colour and instrument characteristics affect which measurements are available and how precise they are.

Useful resources:

- [Gaia Archive](https://gea.esac.esa.int/archive/)
- [Gaia DR3 overview](https://www.cosmos.esa.int/web/gaia/dr3)
- [Gaia EDR3 documentation](https://gea.esac.esa.int/archive/documentation/GEDR3/)

## 25.2 Gaia's H–R diagram: a real example of statistical power

Gaia's enormous sample made the main sequence, giant branch and white-dwarf sequence visible in extraordinary detail.

It also showed that a very large and precise astrometric dataset can reveal structures that were difficult to study in earlier catalogues.

The key was not merely collecting more stars. It was obtaining useful distances and photometry for a large sample, allowing astronomers to estimate intrinsic brightness and plot the stars in the H–R diagram.

## 25.3 SDSS/SEGUE: the science goals shape the sample

SEGUE—the Sloan Extension for Galactic Understanding and Exploration—was designed to study the structure and formation history of the Milky Way.

It used photometric information and target-selection rules to choose stars for spectroscopy.

Different target categories had different colour and magnitude cuts. For example, some selections were designed for G stars, K dwarfs, K giants, metal-poor stars and other specific populations.

This is scientifically sensible: a survey can deliberately construct samples to answer particular questions.

But it means that the resulting spectroscopic sample must be interpreted using its target-selection function.

[SDSS: SEGUE target-selection details](https://www.sdss4.org/dr16/algorithms/segue_target_selection_details/)

## 25.4 Gaia and close pairs: angular resolution matters

Gaia EDR3 documentation notes that incompleteness in close pairs begins at separations below roughly 1.5 arcseconds and becomes much more severe below approximately 0.7 arcseconds.

This illustrates that catalogue completeness is not determined by magnitude alone. It also depends on how close neighbouring sources are on the sky.

In a globular cluster, where many stars occupy a small angular area, crowding can be a major problem even when the telescope is sensitive enough to detect the individual stars in isolation.

---

# 26. A worked example and teaching questions

## Worked example: why does a distant sample contain more giants?

Imagine a hypothetical survey with a limiting magnitude:

$$ m_{\mathrm{lim}}=20 $$

Assume no extinction for this simple calculation.

### Star A: faint red dwarf

Let:

$$ M=+12 $$

At 100 pc:

$$ m=12+5\log_{10}(100)-5 $$

$$ m=12+10-5=17 $$

It is detectable.

At 1,000 pc:

$$ m=12+5\log_{10}(1000)-5 $$

$$ m=12+15-5=22 $$

It is too faint for this simplified survey.

### Star B: luminous giant

Let:

$$ M=0 $$

At 1,000 pc:

$$ m=0+5\log_{10}(1000)-5 $$

$$ m=10 $$

It is easily detectable.

The telescope can therefore see the giant at a distance where it misses the red dwarf.

If we build a distant catalogue, the giant becomes much more likely to appear in our sample.

This is why the observed number of giants in a distant catalogue cannot be interpreted as the true giant-to-dwarf ratio without accounting for selection.

## Quick conceptual checks

1. Why is an extremely metal-poor Population II star not automatically a Population III star?
2. What does $[\mathrm{Fe/H}]=-1$ mean physically?
3. Why are hydrogen Balmer lines strongest in A-type stars rather than in the hottest O-type stars?
4. What is the difference between spectral type and luminosity class?
5. Why can a cool red supergiant be much more luminous than a hot white dwarf?
6. Why does a hot O star have a Wien peak in the ultraviolet but still emit visible light?
7. Why does the Sun not look green even though its wavelength-based blackbody peak is near 500 nm?
8. What does the main-sequence turnoff tell us about a star cluster?
9. Why does a magnitude-limited survey under-represent faint red dwarfs at large distances?
10. What is the difference between completeness and purity?
11. Why can a negative measured parallax still be scientifically useful?
12. Why can two catalogues of different Galactic regions show different spectral-type distributions even if they use the same telescope?

## Short calculation practice

### A. Wien's law

Estimate the peak wavelength for a star with $T=10,000\ \mathrm K$.

Use:

$$ \lambda_{\max}(\mathrm{nm}) = \frac{2.898\times10^6}{T} $$

### B. Stefan–Boltzmann law

If a star's temperature doubles while its radius stays constant, by what factor does its surface flux change?

### C. Distance modulus

A star has absolute magnitude $M=+4$ and lies at 100 pc. Ignore extinction. What is its apparent magnitude?

### D. Completeness

A recovery simulation inserts 2,000 artificial stars and the pipeline detects 1,600. What is the estimated completeness in that tested bin?

---

# 27. Take-home picture

The entire lesson can be condensed into one chain:

```mermaid
flowchart TD
    A["Cosmic history<br/>primordial gas and first stars"] --> B["Chemical enrichment<br/>Population III → later generations"]
    B --> C["Galactic components<br/>thin disk, thick disk, halo, bulge"]
    C --> D["Stellar atmosphere<br/>temperature, gravity, chemical composition"]
    D --> E["Radiation physics<br/>Planck, Wien and Stefan–Boltzmann"]
    E --> F["Observed stellar spectrum"]
    F --> G["Spectral type + luminosity class"]
    G --> H["Temperature–luminosity position<br/>on the H–R diagram"]
    H --> I["Telescope and survey selection"]
    I --> J["Catalogue completeness and uncertainties"]
    J --> K["Corrected interpretation<br/>of the real stellar population"]
```

The most important idea to carry into observational astronomy is this:

> **A stellar catalogue is not a transparent window onto the Galaxy. It is a measurement product shaped by stellar physics, distance, dust, instruments, observing strategy, target selection, data processing and uncertainty.**

Understanding stars means understanding their spectra and evolution. Understanding stellar populations means understanding how those stars formed and how they are distributed. Understanding a catalogue means understanding which stars could enter it—and which ones were missed.


---

# References and further reading

The following sources were used for the physical explanations, real survey examples and numerical reference points. The links are included so the lesson can be checked and extended.

## Stellar populations and Galactic archaeology

1. **Maiolino et al. (3 December 2026) — The search for Population III: Confirmation of a HeII emitter with no metal lines at z=10.6**  
   [https://doi.org/10.1093/mnras/stag2336](https://doi.org/10.1093/mnras/stag2336)  
   Recent JWST/NIRSpec-IFU result: strong He II emission, no detected metal lines, and a candidate Population III stellar-population interpretation. It is an indirect gas-emission signature, not a resolved image of an individual metal-free star.

2. **NASA Science — What Were the First Stars Like?**  
   [https://science.nasa.gov/mission/webb/science-overview/science-explainers/what-were-the-first-stars-like/](https://science.nasa.gov/mission/webb/science-overview/science-explainers/what-were-the-first-stars-like/)  
   First-star formation and Population III chemistry.

3. **Bland-Hawthorn & Gerhard — The Galaxy in Context: Structural, Kinematic, and Integrated Properties**  
   [https://doi.org/10.1146/annurev-astro-081915-023441](https://doi.org/10.1146/annurev-astro-081915-023441)  
   Overview of the Milky Way's disk, bulge, halo and large-scale structure.

4. **Annual Review — Streams, Substructures, and the Early History of the Milky Way**  
   [https://doi.org/10.1146/annurev-astro-032620-021917](https://doi.org/10.1146/annurev-astro-032620-021917)  
   Galactic components, streams, accretion and the early assembly of the Milky Way.

5. **Robert W. O'Connell — The Classical Concept of Stellar Populations**  
   [https://pages.astro.umd.edu/~rmushotz/ASTRO620/Eage93-pp.pdf](https://pages.astro.umd.edu/~rmushotz/ASTRO620/Eage93-pp.pdf)  
   Historical context for Baade's Population I and Population II distinction.

## Stellar spectra and radiation physics

6. **OpenStax Astronomy — The Spectra of Stars and Brown Dwarfs**  
   [https://openstax.org/books/astronomy/pages/17-3-the-spectra-of-stars-and-brown-dwarfs](https://openstax.org/books/astronomy/pages/17-3-the-spectra-of-stars-and-brown-dwarfs)  
   Spectral sequence, temperature dependence of absorption lines, brown-dwarf classes.

7. **OpenStax University Physics — Blackbody Radiation**  
   [https://openstax.org/books/university-physics-volume-3/pages/6-1-blackbody-radiation](https://openstax.org/books/university-physics-volume-3/pages/6-1-blackbody-radiation)  
   Planck's law, Wien's displacement law and the Stefan–Boltzmann law.

8. **OpenStax Astronomy — The Electromagnetic Spectrum**  
   [https://openstax.org/books/astronomy-2e/pages/5-2-the-electromagnetic-spectrum](https://openstax.org/books/astronomy-2e/pages/5-2-the-electromagnetic-spectrum)  
   Electromagnetic wavelength ranges, stellar radiation and temperature.

9. **NRAO — Essential Radio Astronomy: Radiation Fundamentals**  
   [https://www.cv.nrao.edu/~sransom/web/Ch2.html](https://www.cv.nrao.edu/~sransom/web/Ch2.html)  
   Planck's law in frequency and wavelength forms; blackbody radiation fundamentals.

10. **NASA Goddard — Why Does NASA Observe the Sun in Different Colors?**  
   [https://svs.gsfc.nasa.gov/vis/a010000/a013800/a013859/script_31299_00.html](https://svs.gsfc.nasa.gov/vis/a010000/a013800/a013859/script_31299_00.html)  
   Why sunlight appears white and why solar images can use false colours.

## H–R diagrams, Gaia and survey selection

11. **ESA — Gaia's Hertzsprung–Russell Diagram**  
    [https://www.esa.int/Science_Exploration/Space_Science/Gaia/Gaia_s_Hertzsprung-Russell_diagram](https://www.esa.int/Science_Exploration/Space_Science/Gaia/Gaia_s_Hertzsprung-Russell_diagram)  
    Real Gaia H–R diagram, main sequence, giant branch and white dwarfs.

12. **ESA Gaia Archive**  
    [https://gea.esac.esa.int/archive/](https://gea.esac.esa.int/archive/)  
    Access to Gaia astrometry, photometry, spectra and derived parameters.

13. **Gaia EDR3 Documentation**  
    [https://gea.esac.esa.int/archive/documentation/GEDR3/](https://gea.esac.esa.int/archive/documentation/GEDR3/)  
    Astrometric uncertainties, source validation, close-pair limitations and completeness.

14. **Gaia DR3 — Gaia in the UK**  
    [https://www.gaia.ac.uk/data-releases/gaia-data-release-3/](https://www.gaia.ac.uk/data-releases/gaia-data-release-3/)  
    Gaia DR3 source counts and the different data products available for subsets of sources.

15. **SDSS — SEGUE Stellar Target Selection**  
    [https://www.sdss4.org/dr16/algorithms/segue_target_selection_details/](https://www.sdss4.org/dr16/algorithms/segue_target_selection_details/)  
    Real colour cuts, magnitude limits and target categories used to select stellar spectra.

16. **SIMBAD Astronomical Database**  
    [https://simbad.cds.unistra.fr/simbad/](https://simbad.cds.unistra.fr/simbad/)  
    Look up stellar classifications and literature references for individual objects.

17. **VizieR Catalogue Service**  
    [https://vizier.cds.unistra.fr/](https://vizier.cds.unistra.fr/)  
    Search and download published astronomical catalogues.

---

## Notes on the figures in this lesson

The figures in `assets/` were created specifically for this teaching file.

- `cosmic_stellar_timeline.png` — conceptual timeline of cosmic and stellar generations.
- `milky_way_components.png` — schematic side-on and face-on Galactic components.
- `planck_blackbody_curves.png` — blackbody spectra calculated from Planck's law for representative temperatures.
- `spectral_sequence_schematic.png` — simplified, illustrative spectral bands showing how diagnostic features change along the spectral sequence. It is not a measured spectral atlas.
- `hr_diagram_schematic.png` — illustrative synthetic H–R diagram, not a catalogue plot.
- `magnitude_selection_effect.png` — calculated apparent-magnitude curves for hypothetical stars with different absolute magnitudes.
- `catalogue_completeness_curve.png` — illustrative recovery-completeness curves for different crowding conditions.
- `gaia_parallax_uncertainty.png` — plotted representative Gaia EDR3 parallax-uncertainty values from ESA documentation.

The custom plots are intended to explain relationships. Where a figure is illustrative rather than a real survey measurement, that is stated in the figure caption.
