---
subtitle: A practical Python guide for preparing astronomical catalogue
  data
tags:
- astronomy
- data-cleaning
- Python
- pandas
- astropy
title: Scientific Data Cleaning and Validation for Astronomy
---

# Scientific Data Cleaning and Validation for Astronomy

> Scientific data cleaning is not simply making a table look tidy. It is
> the process of identifying, documenting, and handling data problems
> without destroying real scientific information.

This module covers six core topics:

1.  Missing values
2.  Duplicate records
3.  Data types and units
4.  Measurement errors and uncertainties
5.  Quality cuts
6.  Physical limits and scientific validation

Examples use `pandas`, `numpy`, and `astropy`. Unless explicitly stated
otherwise, all example data are illustrative rather than real catalogue
measurements.

## Learning outcomes

By the end, you should be able to inspect an astronomical table,
identify missing or duplicated entries, validate data types and units,
interpret uncertainties, design quality cuts, check physical
plausibility, and document a reproducible cleaning workflow.

## 1. What is scientific data cleaning?

Astronomical catalogues combine observations and measurements from
instruments, surveys, pipelines, and publications. A raw table may
contain unavailable measurements, repeated records, malformed values,
inconsistent units, uncertain measurements, pipeline flags, or
physically implausible entries.

Cleaning is the process of identifying these issues and deciding how to
handle them in a way that is appropriate for the scientific question.

### Cleaning is not simply deleting

A suspicious value should not automatically be deleted. Ask:

-   Is it genuinely invalid, or merely unusual?
-   Is it a detection, an upper limit, a lower limit, or a placeholder?
-   Is there a quality flag or note explaining it?
-   Does the scientific analysis require this measurement?
-   Can the issue be corrected using documented metadata?

A very hot star is not an error simply because it differs from the Sun.
A negative measured parallax is also not automatically corrupted: noisy
astrometric measurements can produce negative estimates.

### A practical workflow

``` mermaid
flowchart TD
    A[Raw catalogue data] --> B[Preserve untouched copy]
    B --> C[Inspect schema, units and metadata]
    C --> D[Check missing values]
    D --> E[Check duplicates and identifiers]
    E --> F[Validate data types and units]
    F --> G[Inspect uncertainties and quality flags]
    G --> H[Apply justified quality cuts]
    H --> I[Check mathematical and physical constraints]
    I --> J[Record decisions and row counts]
    J --> K[Clean dataset ready for analysis]
    K --> L[Compare results before and after cleaning]
```

The order is a guide, not a rigid rule. Some checks need to be repeated
after unit conversion, cross-matching, or joining tables.

------------------------------------------------------------------------

## 2. Missing values

A missing value means that a measurement or piece of information is
unavailable in the table. It does **not** mean that the physical
quantity is zero.

### Why values may be missing

-   The object was outside the instrument's observing coverage.
-   The source was too faint for a reliable measurement.
-   The measurement pipeline failed.
-   The quantity was not measured in that survey.
-   The value failed a quality requirement.
-   The original publication did not report it.

Catalogues may represent missing data using empty cells, `NaN`, `NULL`,
text such as `--`, or sentinel values such as `-99` or `9999`. Never
assume a particular number means "missing" without checking the
catalogue documentation.

### Missing is not zero

  ------------------------------------------------------------------------
  Quantity                                     Value Interpretation
  --------------------- ---------------------------- ---------------------
  Radial velocity                             0 km/s A reported value
                                                     consistent with the
                                                     adopted reference
                                                     frame

  Radial velocity                            Missing No value is supplied

  Parallax                                   Missing No parallax value is
                                                     available

  Parallax                                  Negative Can arise from noisy
                                                     astrometric
                                                     estimation

  Flux                                             0 Could be a
                                                     measurement, limit,
                                                     or placeholder;
                                                     inspect metadata
  ------------------------------------------------------------------------

A missing temperature is not a temperature of zero kelvin. A missing
flux is not necessarily a source with no emission.

### Inspect missingness with pandas

``` python
import pandas as pd
import numpy as np

df = pd.read_csv("stellar_catalogue.csv")

display(df.head())
print(df.isna().sum())

missing_percent = df.isna().mean() * 100
print(missing_percent.sort_values(ascending=False))
```

Visualise the percentage of missing values:

``` python
import matplotlib.pyplot as plt

missing_percent = df.isna().mean() * 100
missing_percent.sort_values().plot(kind="barh", figsize=(8, 5))

plt.xlabel("Missing values (%)")
plt.ylabel("Column")
plt.title("Missingness in the stellar catalogue")
plt.tight_layout()
plt.show()
```

### What should you do?

  -----------------------------------------------------------------------
  Strategy                When it may be          Caution
                          appropriate             
  ----------------------- ----------------------- -----------------------
  Keep as missing         Analysis can handle     Some algorithms cannot
                          missing values          

  Remove affected rows    A required variable is  Can introduce selection
                          absent                  bias

  Remove a column         Variable is irrelevant  May discard useful
                          and mostly missing      science

  Impute a value          A defensible model      Can distort
                          supports estimation     distributions and
                                                  uncertainties

  Use a limit/censoring   Catalogue reports an    Do not treat it as an
  method                  upper/lower limit       ordinary detection
  -----------------------------------------------------------------------

Replacing every missing temperature with the mean is usually not
scientifically neutral. It can create an artificial concentration around
the mean and change correlations.

Example: remove rows missing a required temperature:

``` python
temperature_sample = df.dropna(subset=["teff"])

print("Rows before:", len(df))
print("Rows after:", len(temperature_sample))
```

**Scientific habit:** Report how many rows were removed or retained
because of missing data. Missingness can be systematic: faint objects,
for example, may be more likely to lack a measurement.

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Knowledge check: A star has no radial-velocity entry.
Can you conclude its radial velocity is zero?`</strong>`{=html}
```{=html}
</summary>
```
No. You can conclude only that the catalogue does not provide a value in
that field.
```{=html}
</details>
```

------------------------------------------------------------------------

## 3. Duplicate records

A duplicate occurs when the same record, object, or measurement appears
more than once. In astronomy, duplicate detection is more complicated
than checking whether two rows are identical.

### Types of duplicates

-   **Exact duplicate rows:** Every field is identical.
-   **Duplicate object entries:** Two rows refer to the same source but
    contain different metadata or measurements.
-   **Repeated observations:** The same source was observed multiple
    times. These may be scientifically valuable, not duplicates.
-   **Cross-catalogue duplicates:** The same source appears under
    different identifiers in different catalogues.

Duplicates can artificially increase sample size, bias statistics, count
sources multiple times, or create misleading results after joining
tables.

### Find exact duplicate rows

``` python
print("Exact duplicate rows:", df.duplicated().sum())

duplicates = df[df.duplicated(keep=False)]
display(duplicates)
```

Remove exact duplicates only when there is reason to believe they are
accidental repetitions:

``` python
df_no_exact_duplicates = df.drop_duplicates()

print("Before:", len(df))
print("After:", len(df_no_exact_duplicates))
```

### Detect repeated object identifiers

If a catalogue provides a stable identifier:

``` python
# Replace main_id with the actual identifier column
repeated_ids = df[
    df.duplicated(subset=["main_id"], keep=False)
]
display(repeated_ids.sort_values("main_id"))

print("Total rows:", len(df))
print("Unique object IDs:", df["main_id"].nunique())
```

### Repeated observations are not necessarily duplicates

Suppose a star is observed on three nights:

  object_id   observation_date     flux
  ----------- ------------------ ------
  Star-A      2026-01-01           12.1
  Star-A      2026-01-02           12.8
  Star-A      2026-01-03           11.9

These rows may describe stellar variability. Deleting two would destroy
time-domain information.

An observation table may need a compound key, such as object ID,
observation date, instrument, and band:

``` python
key_columns = [
    "object_id", "observation_date", "instrument", "band"
]

repeated_observations = df[
    df.duplicated(subset=key_columns, keep=False)
]
display(repeated_observations)
```

### Cross-identification

One astronomical source can have multiple names in different catalogues.
A cross-identification table links those names to one source. Different
identifiers do not necessarily imply different objects.

When matching sources by sky position, use angular separation and a
scientifically justified matching radius. A positional match is not
proof of identity: crowded fields, proper motion, coordinate
uncertainty, and survey resolution matter.

``` python
from astropy.coordinates import SkyCoord
import astropy.units as u

source_1 = SkyCoord(ra=101.287*u.deg, dec=-16.716*u.deg)
source_2 = SkyCoord(ra=101.288*u.deg, dec=-16.715*u.deg)

print(source_1.separation(source_2).to(u.arcsec))
```

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Knowledge check: A star has five rows with five
observation dates. Should four be deleted?`</strong>`{=html}
```{=html}
</summary>
```
Not automatically. These may be repeated observations that reveal
variability. First establish whether each row represents an object or an
individual measurement.
```{=html}
</details>
```

------------------------------------------------------------------------

## 4. Data types and units

A data type tells software how to interpret a value. Incorrect types can
cause calculations to fail or, more dangerously, produce misleading
results.

### Common data types

  Type          Example               Typical use
  ------------- --------------------- --------------------------------------
  Integer       `42`                  Number of observations, quality flag
  Float         `5772.0`              Temperature, parallax, flux
  String        `"HD 48915"`          Object identifier
  Boolean       `True`                Quality criterion passed
  Datetime      `2026-01-01`          Observation date
  Categorical   `"V"`, `"B"`, `"R"`   Photometric band or instrument

Inspect types:

``` python
print(df.dtypes)
print(df.info())
```

A column containing `"5772"`, `"6100"`, and `"unknown"` may be read as
text instead of numbers.

### Convert to numeric safely

``` python
original = df["teff"].copy()
converted = pd.to_numeric(original, errors="coerce")

failed_conversion = original.notna() & converted.isna()

print("Values that failed conversion:")
display(original[failed_conversion])

df["teff"] = converted
```

`errors="coerce"` turns unparseable values into `NaN`. Inspect failed
conversions so that malformed data are not silently hidden.

### Identifiers should usually remain strings

An identifier such as `"00012345"` is a label, not a number. Converting
it to an integer removes leading zeros.

``` python
df["source_id"] = df["source_id"].astype("string")
```

Do not perform arithmetic on catalogue identifiers.

### Units are part of the data

The number `100` is scientifically incomplete without a unit and
definition. It could mean 100 parsecs, 100 kelvin, 100 km/s, or 100
milliarcseconds.

  Quantity                Common units
  ----------------------- -----------------------
  Right ascension         degrees or hours
  Declination             degrees
  Parallax                milliarcseconds (mas)
  Distance                parsecs (pc)
  Proper motion           mas/year
  Radial velocity         km/s
  Effective temperature   kelvin (K)
  Flux density            Jy or mJy
  Magnitude               mag

Always read catalogue metadata. Do not infer units from numerical scale
alone.

Convert units with Astropy:

``` python
import astropy.units as u

parallax_mas = 10 * u.mas
print(parallax_mas.to(u.arcsec))

distance_pc = 10 * u.pc
print(distance_pc.to(u.lyr))
```

### Coordinate conventions

Right ascension may be expressed in degrees or hours; declination is
commonly in degrees. For example, 180 degrees of RA equals 12 hours.

``` python
from astropy.coordinates import Angle
import astropy.units as u

ra_degrees = Angle(12, unit=u.hourangle).degree
print(ra_degrees)
```

If RA is in degrees, its usual range is (0 `\leq `{=tex}RA \<
360\^`\circ`{=tex}). If it is in hours, the usual range is (0
`\leq `{=tex}RA \< 24) hours.

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Knowledge check: Why store source ID 00012345 as
text?`</strong>`{=html}
```{=html}
</summary>
```
It is an identifier, not a measurement. Treating it as an integer
removes leading zeros.
```{=html}
</details>
```

------------------------------------------------------------------------

## 5. Measurement errors and uncertainties

Astronomical measurements are not exact. A measurement should generally
be interpreted with its uncertainty, units, and measurement context.

### Measurement and uncertainty

A measurement may be written:

\[ x = x\_{`\mathrm{measured}`{=tex}} `\pm `{=tex}`\sigma`{=tex}\_x \]

For example:

\[ T\_{`\mathrm{eff}`{=tex}} = 5800 `\pm 100`{=tex} `\mathrm{K}`{=tex}
\]

Here 5800 K is the reported effective temperature and 100 K is the
quoted uncertainty under the source's convention. The uncertainty is not
necessarily the difference from the unknown true value.

### Statistical and systematic uncertainty

-   **Statistical uncertainty** is associated with random variation,
    such as photon-counting noise.
-   **Systematic uncertainty** arises from effects that shift
    measurements consistently, such as calibration offsets or imperfect
    instrument models.

Repeated observations may reduce some random uncertainty, but do not
automatically remove systematic effects.

### Warning signs

Inspect measurements where:

-   The uncertainty is missing.
-   The uncertainty is negative.
-   The uncertainty is zero despite documentation saying it should be
    positive.
-   The uncertainty is extremely large compared with the measurement.
-   The measurement and uncertainty use inconsistent units.
-   The uncertainty column has been confused with the measured-value
    column.

A zero uncertainty is not automatically perfect knowledge. It may be a
placeholder, rounding artefact, or catalogue convention.

### Relative uncertainty

\[ `\text{Relative uncertainty}`{=tex} = `\frac{\sigma_x}{|x|}`{=tex} \]

\[ `\text{Percentage uncertainty}`{=tex} =
100`\frac{\sigma_x}{|x|}`{=tex}% \]

``` python
valid = (
    df["teff"].notna()
    & df["teff_error"].notna()
    & (df["teff"] != 0)
)

df.loc[valid, "relative_teff_error"] = (
    df.loc[valid, "teff_error"]
    / df.loc[valid, "teff"].abs()
)

df["relative_teff_error_percent"] = (
    100 * df["relative_teff_error"]
)
```

### Uncertainty propagation

For independent uncertainties, if (y=a+b):

\[ `\sigma`{=tex}\_y = `\sqrt{\sigma_a^2+\sigma_b^2}`{=tex} \]

For a product (y=ab), the approximate relative uncertainty is:

\[ `\left`{=tex}(`\frac{\sigma_y}{y}`{=tex}`\right`{=tex})\^2 =
`\left`{=tex}(`\frac{\sigma_a}{a}`{=tex}`\right`{=tex})\^2+
`\left`{=tex}(`\frac{\sigma_b}{b}`{=tex}`\right`{=tex})\^2 \]

These expressions assume independent errors and appropriate small-error
approximations. Correlations require additional terms.

### Example: distance from parallax

For a sufficiently reliable positive parallax:

\[ d(`\mathrm{pc}`{=tex})
`\approx `{=tex}`\frac{1}{p(\mathrm{arcsec})}`{=tex} =
`\frac{1000}{p(\mathrm{mas})}`{=tex} \]

First-order uncertainty propagation gives:

\[ `\sigma`{=tex}\_d `\approx `{=tex}`\frac{1000\,\sigma_p}{p^2}`{=tex}
\]

where (p) and (`\sigma`{=tex}\_p) are in milliarcseconds.

``` python
parallax_mas = 10.0
parallax_error_mas = 0.2

distance_pc = 1000 / parallax_mas
distance_error_pc = (
    1000 * parallax_error_mas / parallax_mas**2
)

print("Distance:", distance_pc, "pc")
print("Approximate uncertainty:", distance_error_pc, "pc")
```

**Important:** Direct inversion is not generally reliable for
low-significance or negative parallaxes. Use an appropriate
probabilistic distance inference method and account for parallax zero
points and prior assumptions.

### Combining multiple measurements

For independent measurements of the same quantity with Gaussian
uncertainties, an inverse-variance weighted mean may be appropriate:

\[ `\bar`{=tex}{x} = `\frac{\sum_i x_i/\sigma_i^2}`{=tex}
{`\sum`{=tex}\_i 1/`\sigma`{=tex}*i\^2} `\qquad`{=tex}
`\sigma`{=tex}*{`\bar`{=tex}{x}} = `\left`{=tex}(`\sum`{=tex}\_i
1/`\sigma`{=tex}\_i^2`\right`{=tex})^{-1/2} \]

Do not use this blindly. First check that measurements refer to the same
quantity, units, calibration, epoch, and band; that they are
independent; and that the source is not variable.

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Knowledge check: A temperature is 6000 K with
uncertainty 500 K. Is it necessarily a bad
measurement?`</strong>`{=html}
```{=html}
</summary>
```
No. It is relatively imprecise, but usefulness depends on the scientific
question, method, and required precision.
```{=html}
</details>
```

------------------------------------------------------------------------

## 6. Quality cuts

A quality cut is a rule used to select measurements or objects that meet
specified reliability criteria. Catalogues may contain measurements with
different confidence levels.

### Why quality cuts are used

A catalogue may include high- and low-SNR detections, blended sources,
sources near detector boundaries, saturated sources, poor astrometric or
photometric solutions, and pipeline warning flags.

### Signal-to-noise ratio

\[ `\mathrm{SNR}`{=tex} = `\frac{F}{\sigma_F}`{=tex} \]

where (F) is measured signal or flux and (`\sigma`{=tex}\_F) is its
uncertainty. A larger SNR generally indicates a more precise detection
under the relevant noise model.

``` python
valid_error = (
    df["flux"].notna()
    & df["flux_error"].notna()
    & (df["flux_error"] > 0)
)

df.loc[valid_error, "snr"] = (
    df.loc[valid_error, "flux"]
    / df.loc[valid_error, "flux_error"]
)
```

### Example quality cuts

A hypothetical analysis might require:

-   A valid object identifier.
-   A non-missing temperature.
-   A positive temperature uncertainty.
-   Relative temperature uncertainty below 10%.
-   SNR above 5.
-   A catalogue quality flag indicating an acceptable solution.

These are illustrative thresholds, not universal astronomical standards.

``` python
quality_mask = (
    df["main_id"].notna()
    & df["teff"].notna()
    & df["teff_error"].notna()
    & (df["teff_error"] > 0)
    & (df["relative_teff_error"] < 0.10)
    & (df["snr"] > 5)
)

clean_df = df.loc[quality_mask].copy()

print("Before:", len(df))
print("After:", len(clean_df))
print("Removed:", len(df) - len(clean_df))
```

Only include the SNR condition if flux is required and its definition is
understood.

### Quality flags

Surveys may provide Boolean flags, integer bitmasks, or categorical
labels. A flag of zero may mean "no warning bits set" in one catalogue
but something different in another. Consult survey documentation,
especially for bitmasks.

### Cuts depend on the science question

  -----------------------------------------------------------------------
  Scientific task                     Possible quality considerations
  ----------------------------------- -----------------------------------
  Colour--magnitude diagram           Reliable magnitudes, colours,
                                      distances, extinction treatment

  Proper-motion study                 Astrometric solution quality and
                                      proper-motion uncertainty

  Variable-star analysis              Repeated observations, time
                                      sampling, photometric precision

  Temperature distribution            Reliable temperature estimates and
                                      uncertainties

  Source detection study              Detection significance and
                                      completeness
  -----------------------------------------------------------------------

Strict cuts can remove useful objects and bias a sample. Loose cuts can
admit unreliable measurements. Justify thresholds in relation to the
scientific objective.

### Measure the effect of cuts

``` python
before = len(df)
after = len(clean_df)

retained_fraction = after / before if before else np.nan

print(f"Rows before: {before}")
print(f"Rows after: {after}")
print(f"Retained: {retained_fraction:.1%}")
```

Compare distributions:

``` python
plt.figure(figsize=(8, 5))

plt.hist(df["teff"].dropna(), bins=30, alpha=0.5, label="Before cuts")
plt.hist(clean_df["teff"].dropna(), bins=30, alpha=0.5, label="After cuts")

plt.xlabel("Effective temperature (K)")
plt.ylabel("Number of objects")
plt.title("Effect of quality cuts")
plt.legend()
plt.tight_layout()
plt.show()
```

If the distribution changes substantially, investigate whether this is
expected or an unintended selection effect.

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Knowledge check: Does a higher SNR threshold always
produce a better sample?`</strong>`{=html}
```{=html}
</summary>
```
No. It selects more precise detections but may remove faint objects and
bias the sample toward brighter sources.
```{=html}
</details>
```

------------------------------------------------------------------------

## 7. Physical limits and scientific validation

Physical validation checks whether values are mathematically,
geometrically, or physically plausible. It is essential, but must be
applied with care.

### Three kinds of limits

1.  **Mathematical or definitional constraints:** Built into a
    quantity's definition. Example: declination is between -90° and
    +90°.
2.  **Physical constraints:** Imposed by physical definitions or models.
    Example: a physical stellar radius is positive.
3.  **Catalogue or instrument constraints:** Arise from a particular
    survey or pipeline. Example: a documented saturation range or
    recommended quality flag.

A survey's practical limit is not necessarily a universal law of nature.

### Examples

  --------------------------------------------------------------------------------------
  Quantity                Basic check                            Caution
  ----------------------- -------------------------------------- -----------------------
  Right ascension         Usually (0 `\leq `{=tex}RA \<          Some formats use hours
                          360\^`\circ`{=tex})                    

  Declination             (-90\^`\circ `{=tex}`\leq `{=tex}Dec   Confirm coordinate
                          `\leq 90`{=tex}\^`\circ`{=tex})        convention

  Effective temperature   Positive for ordinary stellar          Confirm field
                          temperature estimates                  definition

  Stellar radius          Positive                               Could be a limit or
                                                                 model-derived quantity

  Parallax                Do not impose a universal              Negative measured
                          positive-only cut                      values can arise from
                                                                 noise

  Uncertainty             Usually non-negative                   Zero may be a
                                                                 placeholder

  Flux                    Interpret using measurement definition Background-subtracted
                                                                 estimates can be
                                                                 negative

  Magnitude               No universal positive-only rule        Magnitudes can be
                                                                 negative
  --------------------------------------------------------------------------------------

### Validate coordinates

``` python
valid_ra = df["ra"].between(0, 360, inclusive="left")
valid_dec = df["dec"].between(-90, 90)

invalid_coordinates = df[~(valid_ra & valid_dec)]
display(invalid_coordinates)
```

This assumes RA is expressed in degrees.

### Validate uncertainties

``` python
invalid_error = (
    df["teff_error"].notna()
    & (df["teff_error"] < 0)
)

zero_error = (
    df["teff_error"].notna()
    & (df["teff_error"] == 0)
)

display(df[invalid_error])
display(df[zero_error])
```

Do not automatically delete zero-uncertainty rows until you understand
the source convention.

### Flag suspicious values instead of deleting immediately

``` python
df["suspicious_teff"] = (
    df["teff"].notna()
    & ((df["teff"] <= 0) | (df["teff"] > 100_000))
)

display(df.loc[df["suspicious_teff"], ["main_id", "teff"]])
```

The upper threshold is illustrative, not universal. Some astrophysical
objects can have extremely high temperatures. Choose review ranges based
on the population and field definition.

### Outliers are not automatically errors

An outlier may be a data-entry mistake, a contaminated measurement, a
rare genuine object, a different physical population, or a real
transient/variable source. Use plots, metadata, uncertainties, and
domain knowledge before removing it.

> **Principle: Flag first, investigate second, remove only when
> justified.**

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Knowledge check: Why should negative parallax not
always be removed?`</strong>`{=html}
```{=html}
</summary>
```
Measured parallaxes are noisy estimates. A negative estimate can occur
even though the true distance is positive. Removing all negative
estimates can bias a sample.
```{=html}
</details>
```

------------------------------------------------------------------------

## 8. A reproducible cleaning pipeline

The following is a teaching template. Column names are illustrative and
must be adapted to the real catalogue schema.

### Assumed input columns

  Column         Meaning                         Example type
  -------------- ------------------------------- --------------
  `main_id`      Object identifier               String
  `ra`, `dec`    Coordinates in degrees          Float
  `teff`         Effective temperature in K      Float
  `teff_error`   Temperature uncertainty in K    Float
  `flux`         Flux in a documented unit       Float
  `flux_error`   Flux uncertainty in same unit   Float

### End-to-end example

``` python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Load and preserve the raw data
raw_df = pd.read_csv("stellar_catalogue.csv")
df = raw_df.copy()

print("Initial shape:", df.shape)
print(df.info())

# Keep identifiers as strings
df["main_id"] = df["main_id"].astype("string")

# Convert expected numerical columns
numeric_columns = [
    "ra", "dec", "teff", "teff_error",
    "flux", "flux_error"
]

for col in numeric_columns:
    df[col] = pd.to_numeric(df[col], errors="coerce")

# Inspect missingness
print(df.isna().sum())

# Inspect exact duplicates, then remove accidental exact copies
print("Exact duplicates:", df.duplicated().sum())
df = df.drop_duplicates().copy()

# Coordinate validation (RA assumed in degrees)
df["valid_coordinates"] = (
    df["ra"].between(0, 360, inclusive="left")
    & df["dec"].between(-90, 90)
)

# Uncertainty validation
df["valid_teff_error"] = (
    df["teff_error"].notna()
    & (df["teff_error"] > 0)
)

df["valid_flux_error"] = (
    df["flux_error"].notna()
    & (df["flux_error"] > 0)
)

# Relative temperature uncertainty
df["relative_teff_error"] = np.where(
    df["teff"].notna() & (df["teff"] != 0),
    df["teff_error"] / df["teff"].abs(),
    np.nan
)

# SNR where the flux uncertainty is valid
df["snr"] = np.where(
    df["valid_flux_error"],
    df["flux"] / df["flux_error"],
    np.nan
)

# Flag suspicious temperatures for review
df["suspicious_teff"] = (
    df["teff"].notna() & (df["teff"] <= 0)
)

# Example analysis-specific criteria
quality_mask = (
    df["main_id"].notna()
    & df["valid_coordinates"]
    & df["teff"].notna()
    & df["valid_teff_error"]
    & (df["relative_teff_error"] < 0.10)
)

clean_df = df.loc[quality_mask].copy()

print("Rows after exact duplicate removal:", len(df))
print("Rows retained:", len(clean_df))
print("Rows excluded by criteria:", len(df) - len(clean_df))

clean_df.to_csv("stellar_catalogue_clean.csv", index=False)

review_df = df.loc[
    ~quality_mask | df["suspicious_teff"]
].copy()

review_df.to_csv("stellar_catalogue_review.csv", index=False)
```

This template deliberately does not impose an SNR cut. Add one only if
flux is relevant to the analysis. It also flags suspicious temperatures
rather than silently deleting them.

### Cleaning audit

``` python
audit = pd.DataFrame({
    "stage": [
        "Initial data",
        "After exact duplicate removal",
        "After quality criteria"
    ],
    "rows": [
        len(raw_df),
        len(df),
        len(clean_df)
    ]
})

display(audit)
```

For a rigorous audit, calculate the number rejected by each individual
criterion and note that criteria may overlap.

------------------------------------------------------------------------

## 9. Document every decision

A scientific result is only as trustworthy as the process used to
produce it. Record:

-   Original catalogue name and release/version.
-   Retrieval date and query.
-   Original column names, definitions, and units.
-   Missing-value conventions.
-   Duplicate-detection key.
-   Unit conversions.
-   Quality flags and documented meanings.
-   Every quality cut and its scientific justification.
-   Number of rows before and after each step.
-   Assumptions and limitations.

### Example cleaning log

  ------------------------------------------------------------------------
  Step             Rule             Reason                   Rows affected
  ---------------- ---------------- ---------------- ---------------------
  1                Remove exact     Prevent repeated             Calculate
                   duplicate rows   identical        
                                    records          

  2                Require a        Preserve                     Calculate
                   non-missing      traceability     
                   object ID                         

  3                Require valid    Catch malformed              Calculate
                   coordinate       coordinates      
                   ranges                            

  4                Require positive Exclude invalid              Calculate
                   temperature      uncertainty      
                   uncertainty      entries for this 
                                    analysis         

  5                Require relative Select                       Calculate
                   temperature      measurements     
                   uncertainty      precise enough   
                   below 10%        for this         
                                    analysis         
  ------------------------------------------------------------------------

Do not guess the number of affected rows; calculate it from the actual
dataset.

### Suggested project structure

``` text
astronomy-data-project/
├── data/
│   ├── raw/
│   │   └── stellar_catalogue.csv
│   └── processed/
│       ├── stellar_catalogue_clean.csv
│       └── stellar_catalogue_review.csv
├── notebooks/
│   └── data_cleaning.ipynb
├── figures/
│   ├── missing_values.png
│   └── before_after_cuts.png
└── reports/
    └── cleaning_log.md
```

Keep raw data unchanged and save processed data separately.

------------------------------------------------------------------------

## 10. Practical exercise: clean a small stellar catalogue

The following dataset is synthetic. It deliberately contains
missing/malformed values, an exact duplicate, and suspicious coordinates
and measurements.

### Create the practice dataset

``` python
import pandas as pd
import numpy as np

practice_data = {
    "main_id": [
        "Star-A", "Star-B", "Star-C", "Star-C",
        "Star-D", "Star-E", "Star-F", "Star-G"
    ],
    "ra": [101.2, 205.4, 150.0, 150.0, 380.0, 20.5, 44.1, 70.2],
    "dec": [-16.7, 22.1, 10.0, 10.0, 12.0, 95.0, -30.2, 5.1],
    "teff": ["5800", "6200", "4500", "4500", "7000", "5100", "unknown", "-100"],
    "teff_error": [80, 120, 50, 50, 0, 90, 100, 20],
    "flux": [12.0, 8.5, 15.2, 15.2, 4.2, 7.1, 5.0, 3.2],
    "flux_error": [1.0, 0.5, 0.8, 0.8, 0.4, 0.2, 0.5, 0.4]
}

practice_df = pd.DataFrame(practice_data)
display(practice_df)
```

### Tasks

1.  Find all missing values.
2.  Identify exact duplicate rows.
3.  Convert `teff` to numeric.
4.  Identify entries that failed conversion.
5.  Check RA and Dec ranges.
6.  Find zero or negative uncertainty values.
7.  Calculate SNR.
8.  Create a quality mask and justify every criterion.
9.  Compare row counts before and after cleaning.
10. Write a short cleaning log.

### Hints

``` python
# Missing values
practice_df.isna().sum()

# Exact duplicates
practice_df[practice_df.duplicated(keep=False)]

# Numeric conversion
practice_df["teff_numeric"] = pd.to_numeric(
    practice_df["teff"], errors="coerce"
)

# Coordinate validation
valid_coordinates = (
    practice_df["ra"].between(0, 360, inclusive="left")
    & practice_df["dec"].between(-90, 90)
)

# Signal-to-noise ratio
practice_df["snr"] = (
    practice_df["flux"] / practice_df["flux_error"]
)
```

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}Suggested interpretation --- open after attempting the
exercise`</strong>`{=html}
```{=html}
</summary>
```
-   `Star-C` appears twice as an exact repeated row.
-   `Star-D` has an RA value outside the usual degree range.
-   `Star-E` has a declination outside the valid sky-coordinate range.
-   `Star-F` has a temperature stored as text that cannot be converted
    to a number.
-   `Star-G` has a negative temperature entry that should be flagged and
    investigated.
-   `Star-D` has a zero temperature uncertainty; its meaning should be
    checked rather than silently accepted.

This is a deliberately simple practice dataset. Real catalogues require
metadata and documentation to interpret unusual values.
```{=html}
</details>
```

------------------------------------------------------------------------

## 11. Final checklist

-   [ ] Preserve an untouched copy of the raw data.
-   [ ] Understand what each row represents.
-   [ ] Check missing values and catalogue conventions.
-   [ ] Distinguish missing values from zeros and upper/lower limits.
-   [ ] Check exact duplicates and repeated object identifiers.
-   [ ] Distinguish repeated observations from accidental duplicates.
-   [ ] Store identifiers as identifiers, not numerical measurements.
-   [ ] Validate data types, units, and coordinate conventions.
-   [ ] Inspect measurement uncertainties.
-   [ ] Understand catalogue quality flags.
-   [ ] Justify quality cuts using the scientific question.
-   [ ] Distinguish impossible values from unusual but plausible values.
-   [ ] Check how cleaning changes the sample.
-   [ ] Record every decision and the number of affected rows.

## 12. Key takeaways

1.  **Missing does not mean zero.** Understand the catalogue's
    missing-value convention.
2.  **A repeated object is not necessarily a duplicate measurement.**
    Repeated observations may reveal variability.
3.  **Data types and units matter.** A number without a unit or
    definition is incomplete.
4.  **Uncertainty is part of the measurement.** Catalogue values are not
    equally precise.
5.  **Quality cuts are scientific decisions.** They affect sample
    selection and can introduce bias.
6.  **Physical validation requires domain knowledge.** Unusual values
    are not automatically errors.
7.  **Flag, investigate, document.** Do not silently delete data because
    it looks strange.
8.  **Keep the workflow reproducible.** Preserve raw data and save
    cleaned outputs separately.

> The goal of scientific data cleaning is not to produce the
> neatest-looking dataset. It is to produce a dataset whose limitations,
> selection criteria, and scientific meaning are understood.

## References and further reading

-   [pandas: Working with missing
    data](https://pandas.pydata.org/docs/user_guide/missing_data.html)
-   [pandas: Duplicate labels and duplicate
    data](https://pandas.pydata.org/docs/user_guide/duplicates.html)
-   [Astropy documentation](https://docs.astropy.org/)
-   [Astropy Units](https://docs.astropy.org/en/stable/units/)
-   [Astropy
    Coordinates](https://docs.astropy.org/en/stable/coordinates/)
-   [SIMBAD astronomical
    database](https://simbad.cds.unistra.fr/simbad/)
-   [Gaia Archive](https://gea.esac.esa.int/archive/)
-   [IVOA standards](https://www.ivoa.net/documents/)
