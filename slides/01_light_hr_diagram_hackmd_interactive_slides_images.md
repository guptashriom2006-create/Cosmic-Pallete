# From Starlight to Stellar Deaths

## Light, the H–R Diagram, Spectral Classes, and Stellar Evolution

> **Presentation / interactive use:** Open the note in HackMD and switch to **Slide Mode**. Each `---` divider is a slide boundary. The `<details>` panels are clickable: open them to reveal answers after students have discussed each prompt. The images are embedded from their source sites, so an internet connection is needed for them to load.

> **Teaching rhythm:** show the visual first, ask the question, take a few responses, then reveal the explanation.

> **Big idea:** Almost everything we know about stars comes from their light. By measuring that light, estimating distance, and comparing temperature with luminosity, astronomers can work out what stars are like and how they evolve.

---

# Part I — Reading the Light of Stars

This first part is a quick foundation. The next parts use these ideas to understand the Hertzsprung–Russell (H–R) diagram and stellar evolution.

---

## 1. Light as astronomical information

![A stellar spectrum with a continuous rainbow and dark absorption lines](https://scienceatyourdoorstep.files.wordpress.com/2018/05/starspectrumandgraph.jpg)

*Stellar absorption spectrum: dark lines act as fingerprints of the atoms in a star's atmosphere. [Image source](https://scienceatyourdoorstep.com/2018/05/08/star-types-demystified/).*


Light is electromagnetic radiation made of photons. A photon carries energy and momentum from the place where it was emitted to the place where it is detected.

The energy of a photon is

$$
E = h\nu = \frac{hc}{\lambda}
$$

where $h$ is Planck's constant, $\nu$ is frequency, $c$ is the speed of light, and $\lambda$ is wavelength.

- Shorter wavelength means higher frequency and higher photon energy.
- Longer wavelength means lower frequency and lower photon energy.
- A star's light can reveal its surface temperature, chemical elements, motion, magnetic activity, and more.

A spectrum is especially useful: atoms and molecules absorb or emit light at particular wavelengths, leaving characteristic lines and bands. These patterns act like a fingerprint of the material and its physical conditions.


<details>
<summary>Quick check — What can an absorption spectrum tell us?</summary>

Its line pattern can identify atoms and ions in a star's atmosphere. Line strengths and shapes also depend on temperature, pressure, and motion.

</details>

---

## 2. The electromagnetic spectrum

![NASA diagram of the electromagnetic spectrum](https://assets.science.nasa.gov/dynamicimage/assets/science/missions/webb/outreach/migrated/2021/STScI-01F8Q8WSHCNH23PHBS6JGXN42P.png?fit=clip&h=431&w=1801)

*Image credit: NASA, ESA, CSA, and Leah Hustak (STScI). [NASA source](https://science.nasa.gov/asset/webb/the-electromagnetic-spectrum/).*


Visible light is only a small part of the electromagnetic spectrum. Astronomers observe the universe in many wavelength ranges because different physical processes are prominent at different energies.

| Region | Wavelength trend | Examples of astronomical use |
|---|---|---|
| Radio | Longest wavelengths | Pulsars, cold gas, neutral hydrogen, radio galaxies |
| Microwave | Longer than infrared | Cosmic microwave background, molecular emission |
| Infrared (IR) | Longer than visible | Cool stars, dust, star-forming regions, planet-forming disks |
| Visible | The narrow band detected by human eyes | Stars, planets, nebulae, galaxies |
| Ultraviolet (UV) | Shorter than visible | Hot stars, energetic gas, young stellar populations |
| X-rays | Very short wavelengths | Hot gas, neutron stars, black-hole accretion, supernova remnants |
| Gamma rays | Shortest wavelengths and highest photon energies | Gamma-ray bursts, radioactive decay, extreme particle acceleration |

**Important:** A telescope does not simply make an object look bigger. It collects radiation in a chosen wavelength range. A radio telescope and an X-ray telescope can reveal very different parts of the same astronomical object.


<details>
<summary>Quick check — Which has more energy per photon: ultraviolet or infrared?</summary>

Ultraviolet. It has a shorter wavelength and therefore a higher frequency, so $E=h\nu$ is larger.

</details>

---

## 3. Apparent brightness, flux, and magnitude

![Illustration of the inverse-square law: the same starlight spreads over larger spherical areas with distance](https://astrobytes-edu.github.io/astr101-sp26/assets/images/module-01/inverse-square-law-gemini.png)

*The same total light crosses larger spherical surfaces as distance increases, so the flux per unit area falls as $1/d^2$. [Image source](https://astrobytes-edu.github.io/astr101-sp26/modules/module-01/readings/lecture-02-foundations-reading.html).*


### Apparent brightness (flux)

Apparent brightness describes how much energy from a source reaches a unit area per unit time at the observer. It is commonly called the observed flux, $F$.

For a source radiating approximately equally in all directions,

$$
F = \frac{L}{4\pi d^2}
$$

where:

- $F$ = received flux (apparent brightness),
- $L$ = luminosity (total energy emitted per second),
- $d$ = distance to the source.

This is the **inverse-square law**: double the distance and the same star appears one-quarter as bright; triple the distance and it appears one-ninth as bright.

### The magnitude scale

Astronomers often describe brightness using magnitude. It is a logarithmic scale that runs in the opposite direction to everyday intuition:

- Smaller magnitude = brighter object.
- Larger magnitude = fainter object.
- A difference of 5 magnitudes corresponds to a factor of 100 in received flux.

For two stars measured in the same photometric band,

$$
m_1-m_2=-2.5\log_{10}\left(\frac{F_1}{F_2}\right)
$$

A star of magnitude 1 is 100 times brighter in flux than a star of magnitude 6, assuming both magnitudes refer to the same band and measurement system.


<details>
<summary>Quick check — A star is moved to twice its original distance. What happens to its flux, and which magnitude is numerically larger?</summary>

Its flux becomes one-quarter as large. It appears fainter, so its apparent magnitude becomes numerically larger.

</details>

---

## 4. Photometric filters: B and V bands

![Johnson UBV photometric filter transmission curves](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d6/UBV-System-de.svg/960px-UBV-System-de.svg.png)

*The B and V filters transmit different wavelength ranges; their measured magnitudes can be compared through the colour index $B-V$. [Wikimedia Commons image](https://commons.wikimedia.org/wiki/File:UBV-System-de.svg).*


A photometric filter allows only a selected range of wavelengths to reach the detector. Instead of measuring all visible light together, astronomers can measure brightness through different filters and compare the results.

The traditional Johnson photometric system includes several filters. Two especially useful ones are:

| Filter | Approximate central wavelength | Rough description |
|---|---:|---|
| **B** | 440 nm | Blue light |
| **V** | 550 nm | Visual/green-yellow part of visible light |

A filter transmits a *range* of wavelengths, not just one exact wavelength. The values above are approximate central wavelengths; real filter response curves have finite widths and shapes.

### Colour index: B − V

The colour index compares the measured magnitudes in the B and V bands:

$$
B-V = m_B-m_V
$$

- A small or negative $B-V$ generally indicates a hotter, bluer star.
- A larger positive $B-V$ generally indicates a cooler, redder star.

The colour index is a useful temperature clue, but it is not a perfect thermometer. Dust between the star and Earth can redden the observed light, and metallicity and the details of the star's atmosphere also matter.


<details>
<summary>Quick check — A star has $B=5.1$ and $V=4.7$. What is $B-V$, and what does the positive value suggest?</summary>

$B-V=0.4$. It suggests the star is redder/cooler than a star with a smaller or negative colour index, subject to reddening and calibration effects.

</details>

---

## 5. Stellar temperature

![Approximate star colours and their surface temperatures](https://labelstars.com/media/wysiwyg/Screenshot_at_May_28_14-47-02_1_.png)

*Hotter stars tend to look bluer and cooler stars redder. The colour-temperature ranges are approximate. [Image source](https://labelstars.com/en/blog/the-colors-of-stars.html).*


A star's colour is related to its surface temperature. Hotter stars emit a larger fraction of their visible light at shorter, bluer wavelengths; cooler stars emit a larger fraction at longer, redder wavelengths.

Two useful relations are:

**Wien's displacement law** — the peak wavelength of an ideal thermal spectrum moves to shorter wavelengths as temperature increases:

$$
\lambda_{\max}T \approx 2.898\times10^{-3}\;\mathrm{m\,K}
$$

**Stefan–Boltzmann law** — the energy emitted per unit surface area per second increases rapidly with temperature:

$$
F_{\mathrm{surface}}=\sigma T^4
$$

For a spherical star,

$$
L=4\pi R^2\sigma T^4
$$

where $R$ is the star's radius and $\sigma$ is the Stefan–Boltzmann constant. This last equation becomes very important when interpreting the H–R diagram.


<details>
<summary>Quick check — Which star is generally hotter: a blue star or a red star?</summary>

A blue star. Its spectrum peaks at shorter wavelengths, consistent with a higher surface temperature.

</details>

---

## 6. Parallax, parsecs, and distance

![Stellar parallax measured from two positions in Earth's orbit](https://edu.obs-mip.fr/wp-content-omp/uploads/sites/14/2021/09/parallaxe-p-1024x921.jpg)

*The nearby star shifts against distant background stars when observed from opposite sides of Earth's orbit. [Image source: Observatoire Midi-Pyrénées](https://edu.obs-mip.fr/la-parallaxe-grace-au-satellite-gaia/).*


A nearby star appears to shift slightly against much more distant background stars as Earth moves around the Sun. This apparent shift is called **stellar parallax**.

The parallax angle $p$ is measured in arcseconds. The distance is

$$
\boxed{d(\mathrm{pc})=\frac{1}{p(\mathrm{arcsec})}}
$$

A **parsec (pc)** is the distance at which a baseline of 1 astronomical unit (AU) subtends an angle of 1 arcsecond.

$$
1\;\mathrm{pc}\approx3.26\;\mathrm{light\ years}
$$

**Example:** If a star's parallax is $0.05$ arcseconds,

$$
d=\frac{1}{0.05}=20\;\mathrm{pc}\approx65.2\;\mathrm{light\ years}
$$

Remember the direction: **a larger parallax means a nearer star; a smaller parallax means a more distant star.**


<details>
<summary>Quick check — A star has a parallax of 0.2 arcseconds. Find its distance.</summary>

$d=1/0.2=5$ parsecs, or about $16.3$ light-years.

</details>

---

## 7. Apparent magnitude versus absolute magnitude

![Inverse-square law illustration showing why distance changes apparent brightness](https://astrobytes-edu.github.io/astr101-sp26/assets/images/module-01/inverse-square-law-gemini.png)

*Absolute magnitude removes the distance effect by asking how bright a star would appear at 10 parsecs. [Diagram source](https://astrobytes-edu.github.io/astr101-sp26/modules/module-01/readings/lecture-02-foundations-reading.html).*


Apparent magnitude tells us how bright a star looks from Earth. It depends on both the star's intrinsic output and its distance.

Absolute magnitude, $M$, answers a comparison question: **what apparent magnitude would the star have if it were placed at a standard distance of 10 parsecs?**

The distance-modulus relation is

$$
\boxed{m-M=5\log_{10}\left(\frac{d}{10\;\mathrm{pc}}\right)}
$$

or, when distance is inserted in parsecs,

$$
m-M=5\log_{10}(d)-5
$$

These simple forms assume that interstellar extinction (dimming by dust) is negligible or has already been corrected. If extinction in the observed band is $A$, the observed relation becomes $m-M=5\log_{10}(d/10\,\mathrm{pc})+A$.

**Do not confuse the terms:**

- **Apparent magnitude:** how bright the star looks to us.
- **Absolute magnitude:** how bright it would look at 10 pc, in a specified band.
- **Luminosity:** the star's total energy output per second, usually compared with the Sun's luminosity $L_\odot$.
- **Intrinsic brightness:** an informal phrase for the star's own output, independent of how far away it is; luminosity is the precise physical quantity.

A distant, extremely luminous star can look faint. A nearby, low-luminosity star can look bright. Distance is why apparent brightness alone cannot tell us how powerful a star really is.


<details>
<summary>Quick check — What is the apparent magnitude of a star when it is exactly 10 parsecs away, compared with its absolute magnitude?</summary>

They are equal (in the same photometric band and after extinction correction): $m=M$.

</details>
# Part II — The Hertzsprung–Russell (H–R) Diagram

---

## 8. What is the H–R diagram?

![Hertzsprung–Russell diagram showing the main sequence, giants, supergiants, and white dwarfs](https://chandra.cfa.harvard.edu/stellarev/images/eso0728c.png)

*H–R diagram: luminosity is plotted against temperature/spectral type; temperature decreases toward the right. [Image source: Chandra / Harvard](https://chandra.cfa.harvard.edu/stellarev/deeper.html).*


The **Hertzsprung–Russell diagram** is one of the most important maps in stellar astronomy. It plots stars according to two properties:

- **Horizontal axis:** surface temperature or spectral type.
- **Vertical axis:** luminosity, often expressed in units of the Sun's luminosity $L_\odot$, or absolute magnitude.

The axes have an unusual direction compared with many everyday graphs:

- Temperature **decreases from left to right**. Hot blue stars are on the left; cool red stars are on the right.
- Luminosity **increases upward**. More luminous stars are higher on the diagram.
- If the vertical axis is absolute magnitude instead of luminosity, brighter stars have *more negative* magnitudes and are still placed higher.

### A schematic H–R diagram

The diagram below is a guide to the major regions. It is not to scale.

```text
                    HIGH LUMINOSITY
                           ↑
                           │      SUPERGIANTS
                           │  (blue, white, and red)
                           │  ───────────────────────
                           │              GIANTS  ● ●
                           │                    ●
                           │
                           │  O ●
                           │      B ●
                           │          A ●       MAIN SEQUENCE
                           │              F ●
                           │                  G ●
                           │                      K ●
                           │                          M ●
                           │
                           │  WHITE DWARFS  ● ● ●
                           └─────────────────────────────→
                         HOTTER                  COOLER
                          BLUE                    RED
                     TEMPERATURE DECREASES →
```

The main sequence is the diagonal band running from the upper-left to the lower-right. Most stars spend the largest fraction of their lives in this region, steadily converting hydrogen into helium in their cores.

---

<details>
<summary>Quick check — On the usual H–R diagram, where are hot stars and where are luminous stars?</summary>

Hot stars are on the left; more luminous stars are higher up.

</details>

---

## 9. The main sequence and the OBAFGKM order

![Stellar spectra arranged by O, B, A, F, G, K, and M spectral classes](https://image1.slideserve.com/2921262/slide9-l.jpg)

*Spectral classes are ordered from hot O-type stars to cool M-type stars. The absorption-line patterns change with temperature. [Image source](https://www.slideserve.com/binh/stars).*


The sequence **O–B–A–F–G–K–M** sorts ordinary stellar spectra from hottest to coolest. It is a temperature classification, not a timeline that every star follows as it ages.

On the main sequence:

- O-type stars are generally very hot, massive, blue, and extremely luminous.
- Moving toward M, stars become cooler, smaller, less massive, and much less luminous.
- The Sun is a **G2V** star: G2 is its spectral subtype, and V means it is a main-sequence star.

### Approximate characteristics of the seven classes

The temperature ranges are approximate and vary somewhat with the reference and subtype. Main-sequence mass and luminosity also vary within each class; the table gives the broad pattern rather than a rule for every star.

| Class | Approx. surface temperature | Typical colour | Short characteristics |
|---|---:|---|---|
| **O** | Above 30,000 K | Blue | Extremely hot and luminous; high-mass stars; spectra show ionized helium and highly ionized elements; very short lives. |
| **B** | 10,000–30,000 K | Blue-white | Hot, bright stars; neutral helium and strong hydrogen features can appear; usually more massive and shorter-lived than the Sun. |
| **A** | 7,500–10,000 K | White | Hydrogen Balmer absorption lines are especially strong; examples include Sirius A and Vega. |
| **F** | 6,000–7,500 K | Yellow-white | Intermediate-temperature stars; hydrogen lines weaken while ionized calcium and metal lines become prominent. |
| **G** | 5,200–6,000 K | Yellow | Sun-like temperatures; many metal lines; the Sun is G2V. |
| **K** | 3,700–5,200 K | Orange | Cooler, often orange stars; neutral metal lines are prominent; many are long-lived. |
| **M** | Below about 3,700 K | Red | Cool stars; molecular bands such as titanium oxide (TiO) are prominent; includes numerous low-mass red dwarfs. |

**A useful reminder:** Colour descriptions are approximate. A star's actual appearance can be affected by the atmosphere, dust, the detector, and the way an image is processed.

### What do the letters mean?

The letters are historical labels, not abbreviations for elements. Early astronomers grouped stars by the appearance and strength of their spectral lines. The original letter groups were later reorganised into a temperature sequence. The modern order is:

$$
\boxed{O\;B\;A\;F\;G\;K\;M}
$$

A common mnemonic is **“Oh Be A Fine Girl/Guy, Kiss Me.”**

Each class can be divided into numbered subtypes from 0 to 9. Within a class, subtype 0 is hotter than subtype 9. For example, a G2 star is hotter than a G8 star.


<details>
<summary>Quick check — Is OBAFGKM a sequence of stellar ageing?</summary>

No. It is a spectral classification ordered mainly by temperature, from hottest O to coolest M.

</details>

---

## 10. Why does the OBAFGKM sequence exist?

![Stellar spectrum showing dark absorption lines across the visible wavelength range](https://scienceatyourdoorstep.files.wordpress.com/2018/05/starspectrumandgraph.jpg)

*The strengths of absorption lines change because temperature changes the excitation and ionisation states of atoms in stellar atmospheres. [Image source](https://scienceatyourdoorstep.com/2018/05/08/star-types-demystified/).*


The sequence exists because a star's surface temperature changes the physical state of atoms and molecules in its atmosphere. The light escaping from the star passes through this atmosphere, where atoms and molecules absorb particular wavelengths.

Temperature controls two important processes:

1. **Excitation:** how likely an electron is to occupy a higher energy level in an atom.
2. **Ionisation:** whether an atom has lost one or more electrons.

As temperature changes, the balance between neutral atoms, ions, and molecules changes. Therefore, different absorption lines and molecular bands become strong or weak.

A few memorable examples:

- **O stars:** very hot; helium is strongly ionised, so ionised-helium lines are important.
- **B stars:** neutral helium features are visible, along with hydrogen lines.
- **A stars:** hydrogen Balmer absorption lines are strongest. Hydrogen lines do not simply get stronger forever as temperature rises; at still higher temperatures much of the hydrogen is ionised, while at lower temperatures fewer atoms occupy the energy level needed to produce strong Balmer absorption.
- **F and G stars:** ionised and neutral metal lines become increasingly noticeable.
- **K and M stars:** cooler atmospheres allow many neutral atoms and molecules to survive; molecular bands, especially TiO in M stars, become prominent.

This is why a spectrum is more informative than just saying that a star “looks blue” or “looks red.” The detailed pattern of spectral lines helps astronomers estimate temperature and also learn about atmospheric pressure, composition, and motion.


<details>
<summary>Quick check — Why are different absorption lines strong in different spectral classes?</summary>

Temperature changes the excitation and ionisation balance of atoms and molecules in the stellar atmosphere, changing which spectral lines and bands are strong.

</details>

---

## 11. Why is the main sequence a diagonal band?

![H–R diagram showing the main sequence and giant branches](https://chandra.cfa.harvard.edu/stellarev/images/eso0728c.png)

*Mass controls core temperature and fusion rate, creating the main-sequence trend from hot, luminous stars to cool, faint stars. [Image source: Chandra / Harvard](https://chandra.cfa.harvard.edu/stellarev/deeper.html).*


The main sequence is not a random arrangement. It reflects how a star's **mass** controls its internal pressure, core temperature, nuclear-fusion rate, radius, surface temperature, and luminosity.

A simplified picture:

1. Gravity pulls a star's material inward.
2. The hot gas and radiation inside push outward.
3. During the main-sequence stage, hydrogen fusion supplies energy and helps maintain a balance called **hydrostatic equilibrium**.
4. A more massive main-sequence star has stronger gravity. Its core becomes hotter and denser, allowing it to fuse hydrogen much faster.
5. It therefore tends to be hotter at the surface and far more luminous than a low-mass star.

So the main sequence runs from hot, bright, high-mass stars at the upper-left to cool, faint, low-mass stars at the lower-right.

### Why are giants and white dwarfs away from the main sequence?

Recall:

$$
L=4\pi R^2\sigma T^4
$$

Luminosity depends on both surface temperature and radius. Two stars with the same temperature can have very different luminosities if their radii are different.

- **Red giants:** Their surfaces are relatively cool, but their radii are enormous. The large surface area makes their total luminosity high. They appear in the upper-right region.
- **Supergiants:** They have extremely large radii and very high luminosities. They occupy the upper part of the diagram, across a range of temperatures.
- **White dwarfs:** Their surfaces can be very hot, but they are roughly Earth-sized. Their tiny surface area makes their total luminosity low. They lie in the lower-left region.

### Spectral class is not the same as luminosity class

A star's spectral class describes its temperature-related spectrum. Its luminosity class describes its size/luminosity category, inferred partly from spectral details.

| Roman numeral | Luminosity class | General description |
|---|---|---|
| **I** | Supergiant | Extremely luminous, very large stars |
| **II** | Bright giant | Between giants and supergiants |
| **III** | Giant | Expanded stars, often red giants |
| **IV** | Subgiant | Stars beginning to leave the main sequence |
| **V** | Main-sequence dwarf | Core hydrogen-fusing stars |

Thus, **G2V** means a G2-temperature star on the main sequence. A G-type star can also be a giant or supergiant; knowing only the letter G is not enough to determine its luminosity.


<details>
<summary>Quick check — Why is a high-mass main-sequence star generally more luminous than a low-mass one?</summary>

Its stronger gravity produces a hotter, denser core and a much faster fusion rate; it is also generally hotter at the surface.

</details>
# Part III — Stellar Evolution: How Stars Live and Die

---

## 12. The central rule: mass decides a star's fate

![NASA infographic comparing the life cycles of Sun-like and massive stars](https://assets.science.nasa.gov/dynamicimage/assets/science/missions/webb/outreach/migrated/2018/STScI-01HVSD3PAQ79QDG9FMDZKVFTQ2.png?crop=faces%2Cfocalpoint&fit=crop&h=2916&w=4268)

*The broad evolutionary path depends strongly on a star's initial mass. Image credit: NASA / Night Sky Network. [NASA source](https://science.nasa.gov/asset/webb/life-cycles-of-sun-like-and-massive-stars/).*


Stars are born from clouds of gas and dust. Gravity pulls material together; the contracting centre heats up. When the core becomes hot enough, hydrogen fusion begins. The object has become a star.

For most of its life, a star is in the main-sequence stage. Gravity tries to compress it, while pressure from its hot interior supports it. Energy from nuclear fusion helps maintain this balance.

The most important factor deciding a star's later evolution is its **initial mass**. A star with more mass has a stronger gravitational pull, a hotter core, and a faster rate of fuel consumption. As a result, massive stars generally live much shorter lives than low-mass stars.

The three paths below are simplified beginner-level categories. The boundaries are approximate: metallicity, rotation, mass loss, and binary-star interactions can change the exact outcome.

| Broad category | Approximate initial mass | Typical final remnant |
|---|---:|---|
| Low mass | About 0.08–0.5 $M_\odot$ | Expected to end as a helium-rich white dwarf, after an extremely long evolution |
| Intermediate mass | About 0.5–8 $M_\odot$ | Usually a carbon–oxygen white dwarf |
| High mass | Roughly above 8 $M_\odot$ | Neutron star or black hole, often after core collapse and a supernova |

Here $M_\odot$ means one solar mass. Objects below roughly 0.08 solar masses generally cannot sustain ordinary hydrogen fusion; they are brown dwarfs, not normal stars. These three bins are a teaching choice: many textbooks group low- and intermediate-mass stars together as stars below roughly 8 solar masses, while treating the red-dwarf case separately because its lifetime is so exceptionally long.

---

<details>
<summary>Quick check — What is the biggest factor controlling a star's broad evolutionary path?</summary>

Its initial mass, although composition, rotation, mass loss, and binary interaction can modify the outcome.

</details>

---

## 13. Low-mass stars — the slow burners

![Artist's concept of a flaring red dwarf star](https://d2pn8kiwq2w21t.cloudfront.net/original_images/jpegPIA13994.jpg)

*Red dwarfs are cool, low-mass stars that use their hydrogen fuel very slowly. Image credit: NASA, ESA, and G. Bacon (STScI). [NASA source](https://science.nasa.gov/photojournal/flaring-red-dwarf-star-illustration/).*


Low-mass stars are cool, faint, and often classified as red dwarfs. They use their hydrogen fuel very slowly, so they can remain on the main sequence for extraordinarily long times—far longer than the current age of the universe in some cases.

### Their life story

1. **Birth and main sequence:** A cloud collapses into a protostar. Once hydrogen fusion begins, the star settles onto the lower part of the main sequence. Its core turns hydrogen into helium.
2. **A very long stable life:** Low-mass stars consume fuel slowly. Many red dwarfs are also strongly convective, allowing material to circulate and fresh hydrogen to reach the regions where fusion occurs.
3. **Very distant future:** After the available hydrogen is eventually exhausted, the star will no longer be able to maintain its current structure. Models predict a slow late evolution and, ultimately, a compact white-dwarf remnant.
4. **Final remnant:** The expected remnant is mainly helium-rich. It will no longer shine through ordinary core hydrogen fusion and will gradually cool.

**Important observational caveat:** The universe is about 13.8 billion years old, while the lifetimes of the smallest red dwarfs can be trillions of years. We have therefore not observed an ordinary low-mass red dwarf complete its entire life cycle. The late stages are theoretical predictions based on stellar models.

### Why does it end this way?

The star does not have enough mass to build a core hot enough to ignite progressively heavier elements as a massive star does. Once its usable hydrogen is gone, gravity causes the interior to contract. The remaining core becomes a compact remnant. Unlike a massive star, it does not build an iron core and undergo a normal core-collapse supernova.


<details>
<summary>Quick check — Have the smallest red dwarfs been observed to complete their entire evolution?</summary>

No. Their predicted lifetimes can be trillions of years, longer than the current age of the universe, so their final stages are model predictions.

</details>

---

## 14. Intermediate-mass stars — the red giant and white dwarf path

![The planetary nebula NGC 2440, formed as a dying star expelled its outer layers](https://i.natgeofe.com/n/e3bf93b9-ebb8-45e0-9963-c09cc0a4c43f/GSFC_20171208_Archive_e000210.jpg)

*A planetary nebula is expelled outer material around the exposed hot core that will remain as a white dwarf. Image: NASA/ESA Hubble. [Image context](https://www.nationalgeographic.com/science/article/what-are-stars-made-of-cecilia-payne).*


This group includes Sun-like stars and stars somewhat more massive than the Sun. A star like the Sun is expected to follow this broad path.

### Their life story

1. **Main sequence:** Hydrogen fuses into helium in the core. The star remains relatively stable for billions of years.
2. **Core hydrogen runs low:** The central region becomes rich in helium. It can no longer produce enough energy through core hydrogen fusion. The core contracts and heats up, while hydrogen fusion continues in a shell around it.
3. **Red giant:** Energy from the shell and the changing internal structure causes the outer envelope to expand greatly. The surface cools, so the star becomes redder, even though its total luminosity can rise.
4. **Helium burning:** When the core becomes hot enough, helium nuclei fuse to form carbon, and further reactions can produce oxygen. In low-mass stars, helium ignition can occur in a brief event called the **helium flash**; the star then settles into a more stable helium-burning phase.
5. **Later giant phase:** After core helium is used up, the star develops a carbon–oxygen-rich core, with helium- and hydrogen-burning shells around it. It expands again during the asymptotic giant branch (AGB) stage and can lose a large amount of its outer material through strong stellar winds and pulsations.
6. **Planetary nebula:** The expelled outer layers form a glowing shell of gas around the hot exposed core. The name is historical: a planetary nebula has nothing to do with planets; some looked planet-like through early telescopes.
7. **White dwarf:** The hot central core remains. It is roughly Earth-sized but contains a substantial fraction of the Sun's mass. It has no sustained nuclear fusion and slowly cools over billions of years.

### Why does it leave a white dwarf?

After helium burning ends, a star in this mass range generally cannot make its core hot enough to continue all the way through the later stages of fusion that occur in massive stars. Its core contracts, but it does not undergo the same iron-core collapse as a massive star.

The collapse is halted by **electron degeneracy pressure**. This is a quantum-mechanical pressure: electrons cannot all be squeezed into identical quantum states. The result is a very dense, stable white dwarf.

A typical white dwarf is mostly carbon and oxygen, although the exact composition depends on its history. It has no new nuclear fuel supply and simply radiates away its stored heat, gradually becoming dimmer and cooler.


<details>
<summary>Quick check — What happens to the outer layers of a Sun-like star near the end of its life?</summary>

It loses them through stellar winds and pulsations; the expelled gas can form a planetary nebula, while the hot core remains as a white dwarf.

</details>

---

## 15. High-mass stars — the supernova path

![Cassiopeia A, an expanding supernova remnant](https://assets.science.nasa.gov/content/dam/science/psd/solar/2023/09/c/casa_elements.jpg)

*Cassiopeia A is the debris from a massive star that exploded; the remnant shows expanding hot gas. Image credit: NASA/CXC/SAO. [NASA source](https://science.nasa.gov/resource/cassiopeia-a-supernova-remnant/).*


High-mass stars are hot, luminous, and consume their fuel rapidly. Their lives are short compared with the Sun's. Their powerful gravity allows their cores to reach much higher temperatures, so they can fuse heavier elements after hydrogen and helium are exhausted.

### Their life story

1. **Main sequence:** Hydrogen fuses into helium at a very high rate. The star is usually hot and blue, occupying the upper-left portion of the main sequence.
2. **Supergiant stage:** After core hydrogen is exhausted, the core contracts and the outer layers expand. Many high-mass stars become red supergiants, although some remain blue or evolve through other supergiant stages.
3. **Fusion of heavier elements:** The core can become hot enough to fuse helium, carbon, neon, oxygen, and silicon in successive stages. These reactions build elements of increasing atomic mass. The later stages are much faster than the earlier ones.
4. **Iron-group core:** In the most massive stars, fusion builds an iron-group core. Fusing iron into heavier elements does not release energy in the way earlier fusion stages did; it costs energy. The core can no longer gain the energy support needed to resist gravity.
5. **Core collapse:** The core collapses extremely rapidly. At these enormous densities, electrons are captured by protons, producing neutrons and neutrinos. The core becomes overwhelmingly neutron-rich.
6. **Supernova:** The collapse produces a compact central object. A shock wave, together with energy carried by an enormous burst of neutrinos, helps eject the star's outer layers into space. This is a core-collapse supernova. The expelled matter enriches surrounding space with elements that can become part of later stars and planets.
7. **Compact remnant:** What remains at the centre becomes a neutron star or, if the core is too massive to be supported, a black hole.

### Why does the star collapse instead of simply fading away?

During most of its life, the star is supported by pressure from its hot interior. Nuclear fusion supplies the energy that keeps the core hot. Once the core can no longer produce energy through useful fusion reactions, gravity wins and the core contracts.

The iron core is especially important: combining iron nuclei into heavier nuclei does not provide a net energy source. In addition, at extreme density, electrons are forced into protons, reducing the electron pressure that had helped resist collapse. The core therefore falls inward very quickly.

The details of the explosion are complex, but the beginner-level picture is: **the core collapses, the central material becomes extremely dense, and shock energy plus neutrino interactions help blow the outer star apart.**


<details>
<summary>Quick check — Why is building an iron-group core a problem for a massive star?</summary>

Fusion of iron-group nuclei does not provide net energy. The core loses its effective fusion energy source and can collapse under gravity.

</details>

---

## 16. The three main stellar remnants

![NASA infographic showing stellar life-cycle endpoints including white dwarfs, neutron stars, and black holes](https://assets.science.nasa.gov/dynamicimage/assets/science/missions/webb/outreach/migrated/2018/STScI-01HVSD3PAQ79QDG9FMDZKVFTQ2.png?crop=faces%2Cfocalpoint&fit=crop&h=2916&w=4268)

*This overview connects the final remnant to the star's broad evolutionary path. Image credit: NASA / Night Sky Network. [NASA source](https://science.nasa.gov/asset/webb/life-cycles-of-sun-like-and-massive-stars/).*


---

### A. White dwarf

![A white dwarf at the centre of a planetary nebula](https://i.natgeofe.com/n/e3bf93b9-ebb8-45e0-9963-c09cc0a4c43f/GSFC_20171208_Archive_e000210.jpg)

*The compact, hot central core is the white dwarf remnant. Image: NASA/ESA Hubble.*


- **Typical origin:** Low- and intermediate-mass stars, after their outer layers are expelled.
- **Size:** Roughly comparable to Earth, despite containing a large fraction of a star's original mass.
- **Composition:** Commonly carbon and oxygen for Sun-like progenitors; other compositions are possible.
- **Support:** Electron degeneracy pressure.
- **Energy source:** No sustained core fusion; it shines by releasing stored heat and gradually cools.

A white dwarf is not a miniature normal star. It is a dense stellar core supported mainly by quantum physics rather than ongoing nuclear fusion.

---

### B. Neutron star

![Artist's impression of a neutron star with magnetic field lines and pulsar beams](https://svs.gsfc.nasa.gov/vis/a020000/a020100/a020136/Pulsar030000027_print.jpg)

*NASA Goddard visualization of a pulsar: a neutron star with magnetic field lines and beams of high-energy radiation. Credit: NASA Goddard.*


- **Typical origin:** The collapsed core of a massive star after a core-collapse supernova.
- **Size:** Only about 10–20 km in radius, approximately the scale of a city.
- **Composition:** Matter is compressed to densities comparable to those inside atomic nuclei; it is extremely neutron-rich.
- **Support:** Neutron degeneracy pressure and the behaviour of matter under the strong nuclear interaction.

A neutron star is produced when the collapsing core becomes so dense that neutron-rich matter can resist further compression—provided the core is not too massive.

---

### C. Black hole

![Artist's concept of a black hole surrounded by a glowing accretion disk](https://assets.science.nasa.gov/dynamicimage/assets/science/psd/photojournal/pia/pia23/pia23864/figures/PIA23864_fig2.jpg)

*NASA/JPL-Caltech illustration of a black hole and its hot accretion disk. The dark central region is not a photograph of the event horizon. [NASA image context](https://science.nasa.gov/photojournal/black-hole-coronas-disappearing-act-illustration/).*


- **Typical origin:** Collapse of a sufficiently massive stellar core; some may form with a weak or faint visible supernova.
- **Key feature:** An event horizon, a boundary beyond which light cannot escape to distant observers.
- **Support:** There is no known pressure that can stop the collapse once the core is too massive to remain a neutron star.

A black hole is not simply a very dense ordinary star. It is a region where gravity has become so strong that an event horizon forms.

### What decides neutron star versus black hole?

It is mainly the **mass of the collapsing core that remains**, not just the star's initial mass. If the remnant core can be supported as a neutron star, a neutron star forms. If it is too massive for neutron-star support, it collapses further and forms a black hole.

The exact initial-mass boundary is not a single universal number. Mass lost through stellar winds, rotation, chemical composition, and interactions with a companion star can all change the outcome.

---

## 17. Stellar evolution at a glance

![NASA infographic of stellar life cycles for Sun-like and massive stars](https://assets.science.nasa.gov/dynamicimage/assets/science/missions/webb/outreach/migrated/2018/STScI-01HVSD3PAQ79QDG9FMDZKVFTQ2.png?crop=faces%2Cfocalpoint&fit=crop&h=2916&w=4268)

*Use this as the visual map for the two broad evolutionary pathways. Image credit: NASA / Night Sky Network. [NASA source](https://science.nasa.gov/asset/webb/life-cycles-of-sun-like-and-massive-stars/).*


```mermaid
flowchart TD
    A[Cloud of gas and dust] --> B[Protostar]
    B --> C[Main-sequence star: hydrogen fusion]
    C --> D{Initial stellar mass}
    D -->|Low mass| E[Very long-lived red dwarf]
    E --> F[Very distant future: hydrogen exhausted]
    F --> G[Expected helium-rich white dwarf]
    D -->|Intermediate mass| H[Red giant]
    H --> I[Helium fusion: carbon and oxygen formed]
    I --> J[AGB star: outer layers lost]
    J --> K[Planetary nebula]
    K --> L[Carbon-oxygen white dwarf]
    D -->|High mass| M[Supergiant and heavier-element fusion]
    M --> N[Iron-group core and core collapse]
    N --> O[Core-collapse supernova / ejected envelope]
    O --> P{Mass of remaining core}
    P -->|Can be supported| Q[Neutron star]
    P -->|Too massive| R[Black hole]
```

**Do not read this as one identical track for every star.** It is a simplified map of the broad outcomes. Binary interactions and other physics can create additional pathways.


<details>
<summary>Quick check — Which broad path normally leaves a white dwarf, and which can leave a neutron star or black hole?</summary>

Low/intermediate-mass stars normally leave white dwarfs. Sufficiently massive stars can undergo core collapse and leave neutron stars or black holes.

</details>

---

## 18. How the H–R diagram connects to stellar evolution

![Hertzsprung–Russell diagram with the main sequence, giant branch, supergiants, and white dwarfs](https://chandra.cfa.harvard.edu/stellarev/images/eso0728c.png)

*An H–R diagram can show where stars sit at different stages of their lives. [Image source: Chandra / Harvard](https://chandra.cfa.harvard.edu/stellarev/deeper.html).*


The H–R diagram is not only a classification chart. It also helps us understand how stars change over time.

- A star spends most of its life on the **main sequence**.
- When core hydrogen becomes depleted, the star's internal structure changes and it begins to move away from its original main-sequence position.
- Sun-like and intermediate-mass stars move into the **giant** regions, then expose their hot cores and eventually become white dwarfs.
- Massive stars can become **supergiants** and end in core collapse; their compact remnants are neutron stars or black holes.
- White dwarfs occupy the hot-but-dim lower-left part of the diagram because they are hot but very small.

The HR diagram therefore links a star's observed temperature and luminosity to its physical size and evolutionary stage.


<details>
<summary>Quick check — Why can a star move to the upper-right of the H–R diagram as it becomes a red giant?</summary>

Its surface cools, but its radius expands enormously; the larger emitting area can make its total luminosity increase.

</details>
# Part IV — Quick Revision and Check Your Understanding

---

## 19. Essential formulas

![Inverse-square law diagram showing how received light falls with distance](https://astrobytes-edu.github.io/astr101-sp26/assets/images/module-01/inverse-square-law-gemini.png)

*This diagram visualises the geometry behind $F=L/(4\pi d^2)$. [Image source](https://astrobytes-edu.github.io/astr101-sp26/modules/module-01/readings/lecture-02-foundations-reading.html).*


| Idea | Formula |
|---|---|
| Photon energy | $E=h\nu=hc/\lambda$ |
| Wave relation | $c=\lambda\nu$ |
| Flux from luminosity | $F=L/(4\pi d^2)$ |
| Magnitude difference | $m_1-m_2=-2.5\log_{10}(F_1/F_2)$ |
| B–V colour index | $B-V=m_B-m_V$ |
| Parallax distance | $d(\mathrm{pc})=1/p(\mathrm{arcsec})$ |
| Parsecs to light-years | $1\;\mathrm{pc}\approx3.26\;\mathrm{ly}$ |
| Distance modulus | $m-M=5\log_{10}(d/10\;\mathrm{pc})$ |
| Stefan–Boltzmann law | $L=4\pi R^2\sigma T^4$ |
| Wien's law | $\lambda_{\max}T\approx2.898\times10^{-3}\;\mathrm{m\,K}$ |

---

<details>
<summary>Quick check — A parallax is 0.1 arcseconds. What is the distance in parsecs?</summary>

$d=1/0.1=10$ parsecs.

</details>

---

## 20. Questions to test your understanding

![NASA illustration of Sun-like and massive stellar life-cycle pathways](https://assets.science.nasa.gov/dynamicimage/assets/science/missions/webb/outreach/migrated/2018/STScI-01HVSD3PAQ79QDG9FMDZKVFTQ2.png?crop=faces%2Cfocalpoint&fit=crop&h=2916&w=4268)

*Use the life-cycle illustration to explain the different outcomes for stars of different initial masses. Image credit: NASA / Night Sky Network.*


1. Why can a star look faint even if it is intrinsically very luminous?
2. Which is hotter: a star with $B-V=-0.1$ or one with $B-V=+1.2$?
3. A star has a parallax of 0.2 arcseconds. What is its distance in parsecs and light-years?
4. Why does temperature decrease from left to right on the usual H–R diagram?
5. Why can a red giant be more luminous than a hot white dwarf?
6. Why are hydrogen Balmer absorption lines strongest in A-type stars rather than in the hottest O-type stars?
7. Is OBAFGKM a sequence of stellar ageing? Explain.
8. Why do low-mass stars live much longer than high-mass stars?
9. Why does a Sun-like star become a white dwarf instead of exploding as a core-collapse supernova?
10. Why does an iron-rich core in a massive star become unstable?
11. What physical effect supports a white dwarf? What supports a neutron star?
12. Is a star's initial mass alone enough to predict with certainty whether it will leave a neutron star or black hole?

---

<details>
<summary>Reveal a concise answer key for the 12 conceptual questions</summary>

1. A distant star can look faint because flux decreases as $1/d^2$, even when its luminosity is high.
2. The star with $B-V=-0.1$ is generally hotter/bluer.
3. $d=1/0.2=5$ pc, which is about $16.3$ light-years.
4. The horizontal axis is conventionally arranged with high temperature on the left and low temperature on the right.
5. A red giant has a very large radius, so its large emitting surface can give it high total luminosity despite a cooler surface.
6. In O stars much of the hydrogen is ionised; A-star temperatures produce especially favourable conditions for strong Balmer absorption.
7. No. OBAFGKM is a temperature/spectral classification, not an age sequence.
8. Low-mass stars use their fuel much more slowly; high-mass stars have hotter cores and consume fuel faster.
9. A Sun-like star cannot normally build an iron core. It loses its outer layers and leaves a carbon–oxygen white dwarf supported by electron degeneracy pressure.
10. Iron-group fusion does not release energy; when the core can no longer be supported, gravity drives collapse.
11. White dwarfs are supported mainly by electron degeneracy pressure. Neutron stars are supported by neutron degeneracy pressure and the behaviour of ultra-dense nuclear matter.
12. No. The remaining core mass, mass loss, composition, rotation, and binary interaction affect whether the remnant is a neutron star or black hole.

</details>
## 21. One-minute summary

![H–R diagram connecting spectral class, temperature, and stellar luminosity](https://chandra.cfa.harvard.edu/stellarev/images/eso0728c.png)

*The H–R diagram brings together the central ideas of temperature, luminosity, stellar size, and evolution. [Image source: Chandra / Harvard](https://chandra.cfa.harvard.edu/stellarev/deeper.html).*


- **Light is information:** wavelength and spectral lines reveal the conditions in stars.
- **Photometry measures brightness:** apparent brightness depends on luminosity and distance.
- **Parallax measures distance:** $d(\mathrm{pc})=1/p(\mathrm{arcsec})$.
- **B and V filters measure colour:** the $B-V$ index helps estimate temperature.
- **The H–R diagram maps stars:** luminosity versus surface temperature.
- **OBAFGKM is a temperature sequence:** O is hottest; M is coolest.
- **Mass controls stellar evolution:** low/intermediate-mass stars generally leave white dwarfs; sufficiently massive stars can leave neutron stars or black holes.

---


---

# Further Reading and Sources

The following sources were used to check the main concepts and are useful for deeper reading:

1. OpenStax, *Astronomy 2e*, [17.1 The Brightness of Stars](https://openstax.org/books/astronomy-2e/pages/17-1-the-brightness-of-stars) — luminosity, apparent brightness, and the magnitude scale.
2. OpenStax, *Astronomy 2e*, [17.3 The Spectra of Stars (and Brown Dwarfs)](https://openstax.org/books/astronomy-2e/pages/17-3-the-spectra-of-stars-and-brown-dwarfs) — spectral lines, temperature, and OBAFGKM classification.
3. OpenStax, *Astronomy 2e*, [18.4 The H–R Diagram](https://openstax.org/books/astronomy-2e/pages/18-4-the-h-r-diagram) — the main sequence and the relation between mass, temperature, and luminosity.
4. OpenStax, *Astronomy 2e*, [19.2 Surveying the Stars](https://openstax.org/books/astronomy-2e/pages/19-2-surveying-the-stars) — parallax and parsecs.
5. OpenStax, *Astronomy 2e*, [23.1 The Death of Low-Mass Stars](https://openstax.org/books/astronomy-2e/pages/23-1-the-death-of-low-mass-stars) — red giants, planetary nebulae, and white dwarfs.
6. OpenStax, *Astronomy 2e*, [23.2 Evolution of Massive Stars: An Explosive Finish](https://openstax.org/books/astronomy-2e/pages/23-2-evolution-of-massive-stars-an-explosive-finish) — core collapse, neutron stars, and black holes.
7. NASA Science, [Stars](https://science.nasa.gov/universe/stars/) — a general overview of stellar life cycles.
8. NASA Science, [Star Lifecycle](https://science.nasa.gov/mission/webb/star-lifecycle/) — stellar birth, hydrostatic equilibrium, supernovae, neutron stars, and black holes.
9. University of Tokyo / Institute of Astronomy, [Photometric systems and Johnson filters](https://www.ioa.s.u-tokyo.ac.jp/kibans/anir/limmag/limmag/units.pdf) — approximate central wavelengths of the U, B, and V bands.

> **Note on approximations:** Temperature ranges, mass boundaries, and evolutionary pathways in this guide are intentionally rounded for an introductory lesson. Real stellar evolution depends on initial composition, rotation, mass loss, and whether the star interacts with a companion.


---

## Interactive resources to open during the presentation

- [NASA: Explore the Electromagnetic Spectrum](https://science.nasa.gov/learn/heat/resource/nasa-space-place-explore-the-electromagnetic-spectrum/) — an interactive activity introducing the different wavelength bands.
- [NASA: The Electromagnetic Spectrum learning resources](https://science.nasa.gov/ems/) — short explanations and visualisations for each region.
- [Chandra: Stellar Evolution](https://chandra.cfa.harvard.edu/stellarev/deeper.html) — explore how mass and position on the H–R diagram relate to stellar lifetimes.

> **Live discussion prompt:** Ask students to choose one star and narrate what astronomers could infer from its spectrum, colour, parallax, apparent brightness, and H–R diagram position.

