---
title: "Astronomical Data Science — From SIMBAD to ADQL"
tags: astronomy, astrophysics, data-science, python, simbad, adql, tap, astropy
---

# 🌌 Astronomical Data Science
## From datasets and catalogues to SIMBAD, TAP/ADQL, and real stellar data

> **Project module:** Astronomy Club — beginner-friendly, hands-on introduction  
> **Level:** Beginner → intermediate  
> **Tools:** Google Colab, Python, Astroquery, Astropy, Pandas, NumPy, Matplotlib  
> **Outcome:** Build and analyse a small catalogue of real stars using astronomical databases.

---

## Table of contents

1. [Learning goals](#learning-goals)
2. [The astronomical data ecosystem](#1-the-astronomical-data-ecosystem)
3. [Reading a data table](#2-reading-a-data-table)
4. [Missing values and data quality](#3-missing-values-and-data-quality)
5. [Object identifiers and cross-identification](#4-object-identifiers-and-cross-identification)
6. [Measurement uncertainties](#5-measurement-uncertainties)
7. [Relational tables and joins](#6-relational-tables-and-joins)
8. [Meet SIMBAD](#7-meet-simbad)
9. [TAP and ADQL](#8-tap-and-adql)
10. [Practical: connect from Python](#9-practical-connect-to-simbad-from-python)
11. [Practical: retrieve stellar data](#10-practical-retrieve-real-stellar-data)
12. [Clean, combine, and analyse the data](#11-clean-combine-and-analyse)
13. [Mini-project](#12-mini-project-build-a-five-star-catalogue)
14. [Troubleshooting](#13-troubleshooting)
15. [Knowledge check](#14-knowledge-check)
16. [Further resources](#15-further-resources)

---

# Learning goals

By the end of this module, you should be able to:

- Distinguish a **dataset**, an astronomical **catalogue**, and a **database**.
- Read rows, columns, variables, units, and data types.
- Recognise missing values and avoid treating them as zero.
- Explain astronomical object identifiers and catalogue cross-matching.
- Interpret measurement uncertainties and propagate simple errors.
- Understand how relational tables are linked using keys.
- Describe what SIMBAD contains—and what it does not contain.
- Explain the difference between TAP and ADQL.
- Write basic queries using `SELECT`, `FROM`, `WHERE`, `TOP`, and `JOIN`.
- Retrieve real stellar information using Python and Astroquery.
- Calculate distances and colour indices, and create simple plots.

> **The central idea:** A professional astronomy workflow does not stop at downloading numbers. We must know what each number means, where it came from, which object it belongs to, what its uncertainty is, and whether it is suitable for the scientific question.

---

# 1. The astronomical data ecosystem

## 1.1 What is a dataset?

A **dataset** is an organised collection of data related to a subject, experiment, survey, or research question.

For example, imagine recording the properties of five stars:

| Star | Effective temperature (K) | Distance (pc) | Apparent V magnitude |
|---|---:|---:|---:|
| Sirius | 9,940 | 2.64 | -1.46 |
| Vega | 9,600 | 7.68 | 0.03 |
| Arcturus | 4,300 | 11.26 | -0.05 |
| Aldebaran | 3,900 | 20.43 | 0.85 |
| Fomalhaut | 8,590 | 7.70 | 1.16 |

This is a small **illustrative dataset**. Values in a real project must be retrieved from a named source, with the catalogue release, units, and uncertainties recorded. Different sources may report different values.

A dataset may contain:

- Stellar positions: right ascension and declination.
- Astrometry: parallax and proper motion.
- Photometry: magnitudes and fluxes in different filters.
- Spectroscopy: spectral classifications, line measurements, radial velocities.
- Physical properties: temperature, mass, radius, luminosity.
- Time-series data: brightness as a function of time.
- Quality flags and measurement uncertainties.

A dataset is usually assembled to answer a particular question. It rarely contains every known property of every object.

## 1.2 What is an astronomical catalogue?

An **astronomical catalogue** is a systematically compiled list of astronomical objects and associated information.

Examples:

| Catalogue | Main purpose |
|---|---|
| Messier Catalogue | Famous nebulae, clusters, and galaxies |
| Hipparcos Catalogue | Stellar astrometry and photometry |
| Gaia catalogues | Astrometry, photometry, and related stellar information |
| Henry Draper Catalogue | Stellar spectral classifications |
| New General Catalogue (NGC) | Deep-sky objects |

A catalogue is often associated with a particular survey, instrument, observing programme, or scientific purpose.

Examples of catalogue specialisations:

- **Astrometric catalogue:** positions, parallaxes, proper motions.
- **Photometric catalogue:** brightness measurements in specified filters.
- **Spectroscopic catalogue:** spectra and quantities derived from them.
- **Variable-star catalogue:** variability classifications and light-curve information.

## 1.3 What is a database?

A **database** is an organised system for storing, managing, relating, and retrieving data.

A database may contain many tables and records. It may also provide query services so that users can request only the information they need.

A useful analogy:

| Everyday example | Astronomy equivalent |
|---|---|
| Marks from one examination | Dataset |
| Official list of students | Catalogue |
| University information system | Database |

**SIMBAD** is an astronomical object database. **Gaia DR3** is a major survey data release/catalogue accessible through archive services. They serve related but different purposes.

## 1.4 Data workflow

```mermaid
flowchart TD
    A["Astronomical observations"] --> B["Data reduction and calibration"]
    B --> C["Measurements and uncertainties"]
    C --> D["Catalogue or survey data release"]
    D --> E["Database / archive"]
    E --> F["Query the required records"]
    F --> G["Clean and validate data"]
    G --> H["Scientific analysis"]
    H --> I["Plots, interpretation, conclusions"]
```

> **Think about it:** A telescope does not directly produce a clean table of stellar temperatures. Observations are calibrated and processed; measurements are estimated; uncertainties and quality information are assessed; and the resulting products may be published in catalogues or archives.

---

# 2. Reading a data table

## 2.1 Rows and columns

A table contains rows and columns, but the meaning of a row depends on the table.

- A row in an object table may represent one astronomical object.
- A row in an observation table may represent one observation.
- A row in a measurement table may represent one reported measurement.

Example:

| Object | Observation date | V magnitude |
|---|---|---:|
| Star A | 2025-01-01 | 10.21 |
| Star A | 2025-01-05 | 10.25 |
| Star A | 2025-01-10 | 10.19 |

There are three rows, but only one star. Each row represents a different observation.

## 2.2 Variables

A **variable** is a property represented by a column.

Examples:

| Variable | Meaning | Typical unit |
|---|---|---|
| `ra` | Right ascension | degrees or hour angle |
| `dec` | Declination | degrees |
| `parallax` | Trigonometric parallax | mas |
| `pmra` | Proper motion in RA convention | mas/yr |
| `pmdec` | Proper motion in declination | mas/yr |
| `phot_g_mean_mag` | Gaia G-band mean magnitude | mag |
| `teff` | Effective temperature | K |
| `radial_velocity` | Line-of-sight velocity | km/s |

A column name alone is not enough. Always check its **description, unit, reference frame, and definition**.

## 2.3 Data types

| Type | Meaning | Example |
|---|---|---|
| Integer | Whole number | Number of observations |
| Float | Decimal number | Temperature = 9940.0 |
| String | Text | `"Sirius"` |
| Boolean | True/false | Quality flag |
| Date/time | Timestamp | Observation epoch |
| Array | Multiple values | Spectrum samples |

### Python example: create a small table

```python
import pandas as pd

data = {
    "star": ["Sirius", "Vega", "Arcturus"],
    "temperature_K": [9940.0, 9600.0, 4300.0],
    "parallax_mas": [379.2, 130.2, 88.8],
    "n_observations": [12, 18, 9]
}

df = pd.DataFrame(data)

display(df)
print(df.dtypes)
```

Expected data types will be similar to:

```text
star               object
temperature_K     float64
parallax_mas      float64
n_observations      int64
```

The exact integer type can depend on the platform and the presence of missing values.

### Interactive code exercise

1. Add a column called `spectral_type`.
2. Add a column called `is_binary`.
3. Inspect `df.dtypes`.
4. Which columns are numerical? Which are categorical?

```python
# YOUR TURN: modify the DataFrame

df["spectral_type"] = ["A1V", "A0V", "K1.5III"]
df["is_binary"] = [True, False, False]

display(df)
print(df.dtypes)
```

---

# 3. Missing values and data quality

## 3.1 What is a missing value?

A missing value means that a particular measurement or piece of information is unavailable in the table.

Common representations include:

- `NaN`
- `None`
- `NULL`
- Empty cells
- Masked values
- Special sentinel values such as `-999` in some datasets

Example:

| Star | Temperature (K) | Parallax (mas) | Mass (solar masses) |
|---|---:|---:|---:|
| Sirius | 9940 | 379.2 | 2.06 |
| Vega | 9600 | 130.2 | NaN |
| Arcturus | 4300 | 88.8 | 1.08 |
| Aldebaran | NaN | 48.9 | 1.16 |

## 3.2 Why can astronomical data be missing?

1. **Instrument sensitivity:** the instrument may not be sensitive enough.
2. **Survey design:** the survey may not have measured that property.
3. **Insufficient observations:** a reliable estimate may not be possible.
4. **Quality rejection:** a measurement may fail quality checks.
5. **Literature coverage:** no published measurement may be available in that source.
6. **Processing limitations:** the pipeline may not have produced a value.

## 3.3 Missing does not mean zero

This distinction is essential.

- Unknown temperature is not 0 K.
- Missing parallax is not 0 mas.
- Missing magnitude is not zero magnitude.
- A missing measurement is not evidence that the physical quantity does not exist.

## 3.4 Inspect missing values in Python

```python
import numpy as np
import pandas as pd

data = {
    "star": ["Sirius", "Vega", "Arcturus", "Aldebaran"],
    "temperature_K": [9940, 9600, 4300, np.nan],
    "parallax_mas": [379.2, 130.2, 88.8, 48.9],
    "mass_solar": [2.06, np.nan, 1.08, 1.16]
}

df = pd.DataFrame(data)

print(df.isna())
print("\nMissing values per column:")
print(df.isna().sum())
```

Remove incomplete rows only when it is scientifically appropriate:

```python
complete_rows = df.dropna()
```

Fill missing values only when there is a justified statistical or scientific reason:

```python
df["temperature_K_filled"] = df["temperature_K"].fillna(
    df["temperature_K"].median()
)
```

> **Astronomy caution:** Median imputation is useful for demonstrating a software operation, but it is not automatically appropriate for scientific analysis. It can distort distributions and correlations. Preserve the original data and document any imputation.

### Interactive exercise

```python
# 1. Count missing values.
print(df.isna().sum())

# 2. Select rows where temperature is known.
known_temperature = df[df["temperature_K"].notna()]
display(known_temperature)

# 3. YOUR TURN:
# Find all rows where mass_solar is missing.
```

---

# 4. Object identifiers and cross-identification

## 4.1 Why do stars have multiple names?

The same astronomical object may appear in several catalogues, each with its own naming convention.

For example, Sirius is also known as:

- Alpha Canis Majoris
- HD 48915
- HIP 32349
- HR 2491

Different catalogues were created by different observing programmes, so the same object can have multiple identifiers.

Other common identifier families:

| Prefix | Catalogue |
|---|---|
| HD | Henry Draper Catalogue |
| HIP | Hipparcos Catalogue |
| HR | Harvard Revised / Bright Star Catalogue |
| BD | Bonner Durchmusterung |
| Gaia DR3 source_id | Gaia Data Release 3 |
| M | Messier Catalogue |
| NGC | New General Catalogue |

## 4.2 Object identifier versus measurement identifier

An **object identifier** identifies the celestial source.

A **measurement or record identifier** may identify one particular observation or database row.

One star can have:

- One main object record in a database.
- Many alternative catalogue identifiers.
- Multiple photometric measurements.
- Multiple parallax measurements.
- Many associated publications.

## 4.3 Cross-identification

Cross-identification is the process of determining which records in different catalogues refer to the same physical object.

```mermaid
flowchart TD
    A["Sirius"] --> B["SIMBAD object record"]
    B --> C["HD 48915"]
    B --> D["HIP 32349"]
    B --> E["HR 2491"]
    D --> F["Hipparcos catalogue record"]
    C --> G["Henry Draper catalogue record"]
    F --> H["Compare measurements and references"]
    G --> H
```

A name is convenient for humans, but database joins should generally use the database's intended object-reference keys or a carefully validated cross-match—not an approximate text match on names.

### Exercise

Find three identifiers for Vega and three for Arcturus using SIMBAD. Record the identifier and the catalogue family it belongs to.

---

# 5. Measurement uncertainties

## 5.1 A measurement is not perfectly exact

Suppose a parallax is reported as:

\[
\varpi = 100 \pm 2\ \mathrm{mas}
\]

The measured value is 100 milliarcseconds and the reported uncertainty is 2 milliarcseconds.

An uncertainty describes the estimated precision of a measurement under the assumptions of the measurement model. It is not a guarantee that the true value lies within the quoted interval.

## 5.2 Types of uncertainty

### Statistical uncertainty

Often associated with random variation:

- Photon-counting noise.
- Detector noise.
- Background fluctuations.
- Random measurement variation.

### Systematic uncertainty

Associated with biases or calibration limitations:

- Instrument calibration.
- Astrometric reference-frame errors.
- Atmospheric effects.
- Incorrect background subtraction.
- Model assumptions.

Repeated observations can reduce some random uncertainties, but systematic errors do not necessarily disappear by averaging.

## 5.3 Absolute, relative, and percentage uncertainty

For:

\[
x = 100 \pm 2
\]

Absolute uncertainty:

\[
\sigma_x = 2
\]

Relative uncertainty:

\[
\frac{\sigma_x}{x} = \frac{2}{100} = 0.02
\]

Percentage uncertainty:

\[
\frac{\sigma_x}{x}\times100 = 2\%
\]

## 5.4 Propagating parallax uncertainty into distance

For a sufficiently precise parallax:

\[
d(\mathrm{pc}) = \frac{1000}{\varpi(\mathrm{mas})}
\]

Using first-order uncertainty propagation:

\[
\sigma_d \approx
\left|\frac{\partial d}{\partial\varpi}\right|\sigma_\varpi
\]

Since:

\[
d = 1000\varpi^{-1}
\]

then:

\[
\boxed{\sigma_d \approx \frac{1000\sigma_\varpi}{\varpi^2}}
\]

Example:

\[
\varpi = 100 \pm 2\ \mathrm{mas}
\]

\[
d = \frac{1000}{100}=10\ \mathrm{pc}
\]

\[
\sigma_d = \frac{1000(2)}{100^2}=0.2\ \mathrm{pc}
\]

Therefore:

\[
\boxed{d \approx 10.0 \pm 0.2\ \mathrm{pc}}
\]

This is a small-error approximation. When parallax uncertainty is large, the inverse transformation becomes asymmetric and a more careful distance inference is needed. In addition, Gaia parallax zero-point and other systematics may matter.

### Python exercise

```python
parallax_mas = 100.0
parallax_error_mas = 2.0

distance_pc = 1000 / parallax_mas
distance_error_pc = (
    1000 * parallax_error_mas / parallax_mas**2
)

print(f"Distance = {distance_pc:.2f} pc")
print(f"Approx. uncertainty = {distance_error_pc:.2f} pc")
```

## 5.5 Why preserve the source reference?

Two measurements can disagree because they came from different instruments, data releases, methods, or calibration systems.

Do not blindly average them. First inspect:

- Catalogue and data release.
- Publication or bibliographic reference.
- Measurement uncertainty.
- Quality flags.
- Possible systematic errors.
- Whether the measurements are independent.

A scientifically useful data table should retain the measurement, uncertainty, unit, source, and relevant quality information.

---

# 6. Relational tables and joins

## 6.1 Why split information into tables?

Imagine storing for every star:

- Its identity and coordinates.
- Every alternative identifier.
- Every photometric measurement.
- Every parallax measurement.
- Every paper reference.

A single giant table would repeat information and make updates difficult.

Relational databases split information into related tables.

## 6.2 A simplified example

### Table A — `basic`

| oid | main_id | ra | dec |
|---:|---|---:|---:|
| 101 | Sirius | 101.287 | -16.716 |
| 102 | Vega | 279.235 | 38.784 |
| 103 | Arcturus | 213.915 | 19.182 |

### Table B — `ident`

| oidref | id |
|---:|---|
| 101 | HD 48915 |
| 101 | HIP 32349 |
| 102 | HD 172167 |
| 102 | HIP 91262 |

### Table C — `photometry`

| oidref | filter | magnitude |
|---:|---|---:|
| 101 | B | illustrative |
| 101 | V | illustrative |
| 102 | B | illustrative |
| 102 | V | illustrative |

The same object can occur in multiple rows in `ident` and `photometry`.

## 6.3 Primary keys and foreign keys

- **Primary key:** uniquely identifies a record in a table.
- **Foreign key:** references a record in another table.

In the simplified example:

- `basic.oid` is the object table's primary key.
- `ident.oidref` refers to `basic.oid`.
- `photometry.oidref` refers to `basic.oid`.

```mermaid
erDiagram
    BASIC ||--o{ IDENT : "oid = oidref"
    BASIC ||--o{ PHOTOMETRY : "oid = oidref"
    BASIC ||--o{ PARALLAX : "oid = oidref"
    BASIC {
        int oid PK
        string main_id
        float ra
        float dec
    }
    IDENT {
        int oidref FK
        string id
    }
    PHOTOMETRY {
        int oidref FK
        string filter
        float magnitude
        float magnitude_error
    }
    PARALLAX {
        int oidref FK
        float parallax
        float parallax_error
    }
```

This is a conceptual schema. Actual SIMBAD table and column names must be checked against the live service.

## 6.4 JOIN

A `JOIN` combines records from related tables.

Conceptual example:

```sql
SELECT
    basic.main_id,
    basic.ra,
    basic.dec,
    ident.id
FROM basic
JOIN ident
    ON basic.oid = ident.oidref
```

The condition:

```sql
ON basic.oid = ident.oidref
```

tells the database how records are related.

## 6.5 Common join types

| Join | What it returns |
|---|---|
| `INNER JOIN` | Only records with a match in both tables |
| `LEFT JOIN` | Every left-table record, plus matching right-table information |
| `RIGHT JOIN` | Every right-table record, plus matching left-table information |
| `FULL OUTER JOIN` | All records from both sides, matched where possible |

A `LEFT JOIN` is useful when we want to retain all objects even if some optional information is missing.

### Python equivalent

```python
objects = pd.DataFrame({
    "oid": [101, 102, 103],
    "star": ["Sirius", "Vega", "Arcturus"]
})

identifiers = pd.DataFrame({
    "oidref": [101, 101, 102],
    "identifier": ["HD 48915", "HIP 32349", "HD 172167"]
})

joined = objects.merge(
    identifiers,
    left_on="oid",
    right_on="oidref",
    how="left"
)

display(joined)
```

**Notice:** Sirius appears twice because it has two identifiers. A join can increase the number of rows. That is expected in a one-to-many relationship.

---

# 7. Meet SIMBAD

## 7.1 What is SIMBAD?

**SIMBAD** is an astronomical object database maintained by the Centre de Données astronomiques de Strasbourg (CDS).

The name historically expands to *Set of Identifications, Measurements, and Bibliography for Astronomical Data*.

Official site: <https://simbad.cds.unistra.fr/>

SIMBAD helps astronomers identify objects and discover associated information from catalogues and scientific literature.

It is not a telescope, an observing instrument, or a complete archive of raw observations.

## 7.2 What can we find in SIMBAD?

| Category | Examples |
|---|---|
| Identification | Common names and catalogue identifiers |
| Position | Right ascension and declination |
| Object type | Star, galaxy, nebula, cluster |
| Spectral information | Spectral classifications |
| Photometry | Measurements in different filters |
| Astrometry | Parallax and proper motion measurements |
| Velocities | Radial-velocity information |
| Bibliography | Papers associated with an object |

For raw images, spectra, or detailed time-series observations, use the relevant observatory or survey archive.

## 7.3 SIMBAD's relational structure

SIMBAD exposes multiple tables. Some familiar table names include:

| Table | General purpose |
|---|---|
| `basic` | Main object records and basic information |
| `ident` | Alternative identifiers |
| `alltypes` | Object-type information |
| `flux` | Photometric measurements |
| `allfluxes` | Consolidated photometric information |
| `mesplx` | Parallax measurements |
| `mespm` | Proper-motion measurements |
| `mesfe_h` | Metallicity-related measurements |
| `mesvar` | Variability-related information |
| `mesrot` | Rotational measurements |
| `mesvelocities` | Velocity measurements |

**Important:** The live schema is authoritative. Table names, column names, data types, and service availability can change. Inspect the schema before constructing queries.

## 7.4 A useful mental model

```mermaid
flowchart TD
    A["Object: Sirius"] --> B["basic: main record"]
    B --> C["ident: alternative names"]
    B --> D["flux: photometry"]
    B --> E["mesplx: parallax measurements"]
    B --> F["mespm: proper motions"]
    B --> G["bibliography and references"]
    C --> H["Cross-identification"]
    D --> I["Colour and brightness analysis"]
    E --> J["Distance estimation"]
    F --> K["Motion through the sky"]
```

---

# 8. TAP and ADQL

## 8.1 What is TAP?

**TAP** means **Table Access Protocol**. It is an IVOA standard for accessing tabular data from remote astronomical services.

Instead of downloading an entire database, a user sends a query and retrieves the required records.

## 8.2 What is ADQL?

**ADQL** means **Astronomical Data Query Language**.

It is based on SQL and is designed for querying astronomical data services. It also includes astronomy-oriented capabilities, including spatial functions in supported services.

Remember:

- **TAP** is the protocol used to access the service.
- **ADQL** is the query language used to describe the requested data.

## 8.3 TAP workflow

```mermaid
sequenceDiagram
    participant P as Python notebook
    participant T as TAP service
    participant D as Astronomical database
    P->>T: Submit ADQL query
    T->>D: Execute query
    D-->>T: Matching records
    T-->>P: Table result
    P->>P: Validate, clean, analyse, plot
```

## 8.4 The basic query structure

```sql
SELECT column_name
FROM table_name
WHERE condition
```

Think of it as:

- `SELECT`: What information do I want?
- `FROM`: Which table contains it?
- `WHERE`: Which records do I want?

## 8.5 SELECT — choose columns

```sql
SELECT main_id, ra, dec
FROM basic
```

This asks for the object identifier and coordinates.

The wildcard `*` means all columns:

```sql
SELECT *
FROM basic
```

Use `*` sparingly. Large astronomical tables may contain many columns and return much more data than needed.

## 8.6 FROM — choose a table

```sql
SELECT main_id, ra, dec
FROM basic
```

The table is `basic`.

For photometry, inspect the `flux` table. For parallax, inspect `mesplx`.

## 8.7 WHERE — filter records

```sql
SELECT main_id, ra, dec
FROM basic
WHERE main_id = 'Sirius'
```

Other examples:

```sql
SELECT main_id, ra, dec
FROM basic
WHERE ra > 100
```

```sql
SELECT main_id, ra, dec
FROM basic
WHERE ra > 100 AND dec > 0
```

```sql
SELECT main_id, ra, dec
FROM basic
WHERE main_id IN ('Sirius', 'Vega', 'Arcturus')
```

Useful operators:

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `!=` | Not equal |
| `>` / `<` | Greater / less |
| `>=` / `<=` | Greater/less than or equal |
| `AND` | Both conditions |
| `OR` | Either condition |
| `IN` | One of a list of values |
| `LIKE` | Pattern matching |
| `IS NULL` | Value is missing |

## 8.8 TOP — limit returned rows

```sql
SELECT TOP 5 main_id, ra, dec
FROM basic
```

This returns at most five rows.

`TOP` is useful for testing a query and inspecting a table. Without `ORDER BY`, the particular five rows are not guaranteed to be in a meaningful order.

```sql
SELECT TOP 10 main_id, ra, dec
FROM basic
ORDER BY ra
```

ADQL commonly uses `TOP`; do not assume that SQL's `LIMIT` syntax is supported.

## 8.9 JOIN — combine tables

Conceptual example:

```sql
SELECT TOP 20
    basic.main_id,
    basic.ra,
    basic.dec,
    ident.id
FROM basic
JOIN ident
    ON basic.oid = ident.oidref
```

This combines the main object record with its alternative identifiers.

### Query anatomy

```mermaid
flowchart LR
    A["SELECT<br/>columns to return"] --> B["FROM<br/>starting table"]
    B --> C["JOIN<br/>related table"]
    C --> D["ON<br/>matching keys"]
    D --> E["WHERE<br/>filter records"]
    E --> F["ORDER BY / TOP<br/>organise and limit"]
    F --> G["Result table"]
```

## 8.10 A note about ADQL and spatial queries

Astronomy frequently requires queries based on sky position.

ADQL services may support functions such as:

- `POINT`
- `CIRCLE`
- `BOX`
- `CONTAINS`
- `DISTANCE`

For example, a cone search conceptually asks for sources within a specified angular radius of a sky coordinate. The exact syntax and supported functions depend on the TAP service.

Do not confuse angular distance on the celestial sphere with ordinary Euclidean distance in a flat two-dimensional coordinate grid.

---

# 9. Practical: connect to SIMBAD from Python

We will use Google Colab so that students do not need to configure a local Python installation.

## 9.1 Install packages

```python
!pip -q install astroquery astropy pandas numpy matplotlib
```

## 9.2 Import libraries

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

from astroquery.simbad import Simbad
from astropy.table import Table
import astropy.units as u
```

## 9.3 Configure SIMBAD

The default SIMBAD service may not always be reachable from every network or at every time. First try the official service:

```python
simbad = Simbad()
```

If the official endpoint is unavailable, an alternative mirror may be used if it is operational:

```python
simbad = Simbad()
simbad.server = "simbad.cfa.harvard.edu"
```

A further alternative is the IDIA mirror:

```text
https://simbad.idia.ac.za/simbad/sim-tap/
```

Mirror availability, freshness, and supported functionality can differ. Record which endpoint you used and, for a reproducible project, record the retrieval date.

## 9.4 Inspect available tables

```python
tables = simbad.list_tables()
print(tables)
```

Look for tables such as `basic`, `ident`, `flux`, and `mesplx`.

## 9.5 Inspect columns before querying

```python
basic_columns = simbad.list_columns("basic")
print(basic_columns)

flux_columns = simbad.list_columns("flux")
print(flux_columns)

parallax_columns = simbad.list_columns("mesplx")
print(parallax_columns)
```

> **Best practice:** Do not guess column names. Inspect the live schema and use the exact column names and descriptions returned by the service.

## 9.6 First query: retrieve Sirius

```python
query = """
SELECT
    main_id,
    ra,
    dec,
    otype
FROM basic
WHERE main_id = 'Sirius'
"""

result = simbad.query_tap(query)
display(result)
```

The result should contain the main identifier, coordinates, and object type if the service and query are successful.

## 9.7 Retrieve several named stars

Our sample:

- Sirius
- Vega
- Arcturus
- Aldebaran
- Fomalhaut

```python
query = """
SELECT
    main_id,
    ra,
    dec,
    otype
FROM basic
WHERE main_id IN (
    'Sirius',
    'Vega',
    'Arcturus',
    'Aldebaran',
    'Fomalhaut'
)
"""

stars = simbad.query_tap(query)
display(stars)
```

The service may resolve names and return records according to its current object identifiers. Check that all intended targets appear.

## 9.8 Convert the result to Pandas

```python
stars_df = stars.to_pandas()
display(stars_df)
```

Inspect:

```python
print(stars_df.info())
print(stars_df.isna().sum())
```

## 9.9 Understand the coordinates

SIMBAD's `ra` and `dec` columns are generally expressed in degrees.

Right ascension can be expressed in hours:

\[
RA_{\rm hours} = \frac{RA_{\rm degrees}}{15}
\]

For a value of approximately \(101.287^\circ\):

\[
RA_{\rm hours} \approx 6.7525\ \mathrm{hours}
\]

This is approximately \(6^h45^m9^s\).

Use Astropy for robust coordinate conversion:

```python
from astropy.coordinates import Angle

ra_degrees = 101.287
ra_angle = Angle(ra_degrees, unit=u.deg)

print(ra_angle.to_string(unit=u.hourangle, sep=":"))
```

---

# 10. Practical: retrieve real stellar data

## 10.1 Retrieve alternative identifiers

First inspect the `ident` table:

```python
print(simbad.list_columns("ident"))
```

Then, if the live schema confirms the expected fields and key relationship, query:

```sql
SELECT TOP 50
    basic.main_id,
    ident.id
FROM basic
JOIN ident
    ON basic.oid = ident.oidref
WHERE basic.main_id IN (
    'Sirius',
    'Vega',
    'Arcturus',
    'Aldebaran',
    'Fomalhaut'
)
```

Python:

```python
identifier_query = """
SELECT TOP 50
    basic.main_id,
    ident.id
FROM basic
JOIN ident
    ON basic.oid = ident.oidref
WHERE basic.main_id IN (
    'Sirius',
    'Vega',
    'Arcturus',
    'Aldebaran',
    'Fomalhaut'
)
"""

identifiers = simbad.query_tap(identifier_query)
display(identifiers)
```

If the query fails, inspect the live schema and service's table relationships rather than assuming that the example's field names remain unchanged.

## 10.2 Photometry: brightness in different filters

Photometry measures the brightness of an astronomical object.

Common filters include:

| Filter | Approximate central wavelength | Region |
|---|---:|---|
| U | 365 nm | Ultraviolet |
| B | 445 nm | Blue |
| V | 551 nm | Visual |
| R | 658 nm | Red |
| I | 806 nm | Near infrared |

These are approximate values for commonly used optical filters. Actual filter transmission curves differ between systems and instruments.

### Why are B and V useful?

The colour index is:

\[
\boxed{B-V = m_B-m_V}
\]

A more negative or smaller B−V generally corresponds to a hotter star, while a larger positive value generally corresponds to a cooler star. The relationship depends on stellar properties, extinction, and photometric system.

### Inspect the `flux` schema

```python
flux_columns = simbad.list_columns("flux")
print(flux_columns)
```

Identify the actual columns corresponding to:

- Object reference.
- Filter.
- Measured value.
- Measurement uncertainty.
- Unit or measurement convention.
- Bibliographic reference.

**Do not assume every value in a column called `flux` is automatically a magnitude.** Inspect the metadata and the SIMBAD documentation for the field's meaning and units.

### Example query pattern

If the live schema confirms `oidref`, `filter`, `flux`, and `flux_err`:

```sql
SELECT TOP 100
    basic.main_id,
    flux.filter,
    flux.flux,
    flux.flux_err
FROM basic
JOIN flux
    ON basic.oid = flux.oidref
WHERE basic.main_id = 'Sirius'
AND flux.filter IN ('B', 'V')
```

Run from Python:

```python
photometry_query = """
SELECT TOP 100
    basic.main_id,
    flux.filter,
    flux.flux,
    flux.flux_err
FROM basic
JOIN flux
    ON basic.oid = flux.oidref
WHERE basic.main_id = 'Sirius'
AND flux.filter IN ('B', 'V')
"""

photometry = simbad.query_tap(photometry_query)
display(photometry)
```

If the field names differ, adapt the query to the schema returned by `list_columns`.

### Important scientific checks

Before calculating B−V:

1. Confirm the values are magnitudes, not physical fluxes.
2. Confirm the photometric filters and systems are compatible.
3. Check for duplicate measurements.
4. Check uncertainties.
5. Check source references.
6. Do not combine unrelated measurements without documenting the choice.

## 10.3 Parallax: estimating stellar distance

Parallax is the apparent angular displacement of a nearby star relative to distant background objects as the Earth moves around the Sun.

For a sufficiently precise parallax:

\[
d(\mathrm{pc}) = \frac{1}{\varpi(\mathrm{arcsec})}
\]

or:

\[
\boxed{d(\mathrm{pc}) = \frac{1000}{\varpi(\mathrm{mas})}}
\]

Inspect the table:

```python
parallax_columns = simbad.list_columns("mesplx")
print(parallax_columns)
```

Look for the parallax value, uncertainty, object reference, and publication reference.

If the live schema confirms `oidref`, `plx_value`, `plx_err`, and `bibcode`, a query pattern is:

```sql
SELECT TOP 100
    basic.main_id,
    mesplx.plx_value,
    mesplx.plx_err,
    mesplx.bibcode
FROM basic
JOIN mesplx
    ON basic.oid = mesplx.oidref
WHERE basic.main_id = 'Sirius'
```

Python:

```python
parallax_query = """
SELECT TOP 100
    basic.main_id,
    mesplx.plx_value,
    mesplx.plx_err,
    mesplx.bibcode
FROM basic
JOIN mesplx
    ON basic.oid = mesplx.oidref
WHERE basic.main_id = 'Sirius'
"""

parallax_result = simbad.query_tap(parallax_query)
display(parallax_result)
```

Again, verify the actual field names before execution.

## 10.4 Why can a star have several parallaxes?

A star may have multiple reported parallaxes because it was measured by:

- Different astrometric missions.
- Different instruments.
- Different data releases.
- Different analyses of the same observations.
- Different research teams using different methods.

Do not automatically average every available value. Investigate source, uncertainty, systematic effects, and independence first.

---

# 11. Clean, combine, and analyse

## 11.1 Convert returned tables to Pandas

```python
basic_df = stars.to_pandas()

print(basic_df.head())
print(basic_df.info())
```

Convert the other query results too:

```python
identifiers_df = identifiers.to_pandas()
photometry_df = photometry.to_pandas()
parallax_df = parallax_result.to_pandas()
```

## 11.2 Check missing values

```python
print("Basic table:")
print(basic_df.isna().sum())

print("Photometry table:")
print(photometry_df.isna().sum())

print("Parallax table:")
print(parallax_df.isna().sum())
```

## 11.3 Inspect duplicate records

```python
print(photometry_df.duplicated().sum())
print(parallax_df.duplicated().sum())
```

A repeated object is not necessarily a duplicate measurement. The same star can legitimately have multiple measurements from different sources.

## 11.4 Reshape photometry

If the returned photometry table has one row per filter and the values are verified to be magnitudes in a compatible system, it can be reshaped:

```python
photometry_wide = photometry_df.pivot_table(
    index="main_id",
    columns="filter",
    values="flux",
    aggfunc="first"
).reset_index()

display(photometry_wide)
```

`aggfunc="first"` is only a demonstration. It silently chooses one value when multiple records exist. In real work, inspect duplicates and choose a documented selection rule.

Calculate colour only if the B and V columns are valid, comparable magnitudes:

```python
photometry_wide["B_minus_V"] = (
    photometry_wide["B"] - photometry_wide["V"]
)
```

## 11.5 Calculate distance from parallax

For a simple demonstration with high-quality, positive parallaxes:

```python
parallax_df = parallax_df.copy()

parallax_df["distance_pc"] = (
    1000 / parallax_df["plx_value"]
)

parallax_df["distance_error_pc_approx"] = (
    1000 * parallax_df["plx_err"]
    / parallax_df["plx_value"]**2
)

display(parallax_df)
```

Before using this calculation, check:

- Parallax is positive.
- Units are milliarcseconds.
- Uncertainty is available.
- Fractional uncertainty is sufficiently small.
- The measurement is appropriate for the target.
- Any relevant zero-point or systematic correction is considered.

## 11.6 Combine tables carefully

A common beginner mistake is merging multiple-measurement tables directly into the object table. This can create many rows per star.

First decide whether the analysis needs:
- All measurements, with their references; or
- One selected measurement per star.

For a demonstration only, if `parallax_one_per_star` has already been constructed using a justified selection rule:

```python
final_df = basic_df.merge(
    parallax_one_per_star,
    on="main_id",
    how="left"
)

display(final_df)
```

The `how="left"` choice retains every object from the basic table even if no parallax record is available.

## 11.7 Visualise the results

### Plot parallax measurements

```python
plt.figure(figsize=(9, 5))
plt.scatter(
    parallax_df["main_id"],
    parallax_df["plx_value"]
)
plt.xlabel("Star")
plt.ylabel("Parallax (mas)")
plt.title("Retrieved stellar parallax measurements")
plt.xticks(rotation=30)
plt.grid(alpha=0.3)
plt.tight_layout()
plt.show()
```

### Plot B−V colour

```python
plt.figure(figsize=(8, 5))
plt.bar(
    photometry_wide["main_id"],
    photometry_wide["B_minus_V"]
)
plt.xlabel("Star")
plt.ylabel("B − V (mag)")
plt.title("Stellar colour indices")
plt.xticks(rotation=30)
plt.grid(axis="y", alpha=0.3)
plt.tight_layout()
plt.show()
```

### Absolute magnitude

For a star with apparent V magnitude \(m_V\), distance \(d\) in parsecs, and negligible or corrected extinction:

\[
M_V = m_V - 5\log_{10}(d) + 5
\]

If extinction \(A_V\) is known:

\[
M_V = m_V - 5\log_{10}(d) + 5 - A_V
\]

The resulting absolute magnitude can be plotted against B−V to make a colour–magnitude diagram.

```python
# Example only: assumes the DataFrame contains valid columns
# V_mag, distance_pc, and B_minus_V.

analysis_df = final_df.dropna(
    subset=["V_mag", "distance_pc", "B_minus_V"]
).copy()

analysis_df["M_V"] = (
    analysis_df["V_mag"]
    - 5 * np.log10(analysis_df["distance_pc"])
    + 5
)

plt.figure(figsize=(8, 6))
plt.scatter(
    analysis_df["B_minus_V"],
    analysis_df["M_V"]
)
plt.xlabel("B − V (mag)")
plt.ylabel("Absolute V magnitude")
plt.title("Colour–magnitude diagram")
plt.gca().invert_yaxis()
plt.grid(alpha=0.3)
plt.tight_layout()
plt.show()
```

The column names in this final example are placeholders. Rename or construct your columns to match the verified query results. A five-star sample is a teaching demonstration, not a statistically representative Hertzsprung–Russell diagram.

---

# 12. Mini-project: build a five-star catalogue

## Project title

**Exploring Five Bright Stars Through Astronomical Databases**

### Objective

Build a small, documented catalogue using real information retrieved from SIMBAD.

### Target objects

| Star | Approximate spectral type | Interesting feature |
|---|---|---|
| Sirius | A1V | Bright binary system |
| Vega | A0V | Rapidly rotating star |
| Arcturus | K1.5III | Orange giant |
| Aldebaran | K5III | Red giant |
| Fomalhaut | A3V | Debris disk |

These spectral types are reference-level descriptions. Check the object record and reliable literature for the adopted classification.

## Task 1 — Explore the database

- Connect to SIMBAD.
- List available tables.
- Inspect `basic`, `ident`, `flux`, and `mesplx`.
- Identify object-reference fields and measurement fields.

## Task 2 — Retrieve information

For all five stars, retrieve:

- Main identifier.
- Right ascension.
- Declination.
- Object type.
- Alternative identifiers.
- B and V photometry, where available.
- Parallax and uncertainty, where available.
- Publication or catalogue references.

## Task 3 — Clean and validate

- Identify missing values.
- Check for repeated measurements.
- Confirm units.
- Check photometric system and filter.
- Inspect quality information.
- Preserve provenance.

## Task 4 — Calculate astronomical properties

- Distance from suitable parallaxes.
- Approximate distance uncertainty.
- B−V colour index.
- Absolute magnitude, if suitable measurements and extinction information are available.

## Task 5 — Visualise

Create:

1. A parallax comparison plot.
2. A distance comparison plot.
3. A B−V colour comparison.
4. A colour–magnitude diagram, if the data support it.

## Task 6 — Interpret

Answer:

1. Which of the five stars is closest?
2. Which has the largest measured parallax?
3. Which has the bluest colour index?
4. Which stars are giants?
5. Why might two catalogues report different values?
6. Which measurements have the smallest relative uncertainty?
7. What information was missing, and how did you handle it?

## Suggested final deliverables

Each group submits:

- One Jupyter/Colab notebook.
- One cleaned CSV file.
- Three or four labelled plots.
- A short report (1–2 pages).
- A short explanation of data sources, assumptions, and limitations.

---

# 13. Troubleshooting

## 13.1 SIMBAD connection errors

Possible causes:

- Temporary service outage.
- Network restrictions.
- Mirror downtime.
- Endpoint changes.
- Request timeout.

What to do:

1. Try the official SIMBAD endpoint.
2. If unavailable, try a documented mirror.
3. Check whether the service is reachable in a browser.
4. Retry later if the service is temporarily down.
5. Record which endpoint was used.

## 13.2 `list_tables()` or `list_columns()` fails

Possible causes:

- TAP service unavailable.
- Incorrect endpoint.
- Network timeout.
- Service-side error.

Do not assume that the database has no tables. First establish whether the TAP service is reachable.

## 13.3 Query fails because a column does not exist

This usually means the query uses a guessed or outdated column name.

Solution:

```python
print(simbad.list_columns("basic"))
print(simbad.list_columns("flux"))
print(simbad.list_columns("mesplx"))
```

Then update the ADQL query to use the exact schema.

## 13.4 Query returns no rows

Check:

- Is the object name spelled correctly?
- Does the main identifier match the database record?
- Is the object in the selected table?
- Is the `WHERE` condition too restrictive?
- Are string values quoted correctly?

Try a simpler query first:

```sql
SELECT TOP 10 main_id
FROM basic
```

## 13.5 JOIN produces more rows than expected

This can happen because one object has multiple identifiers or measurements.

That is not necessarily an error. Inspect the relationship and decide whether you want all records or one selected record per object.

## 13.6 A measurement has an unexpected value

Check:

- Unit.
- Filter.
- Measurement type.
- Reference.
- Data release.
- Quality flags.
- Whether the number is a magnitude, flux, or transformed quantity.

---

# 14. Knowledge check

Try these questions before looking at the answers.

<details>
<summary><strong>Q1. What is the difference between a dataset and a database?</strong></summary>

A dataset is a collection of data. A database is an organised system that stores, manages, relates, and provides access to data. A database may contain many datasets and tables.
</details>

<details>
<summary><strong>Q2. Does one row always represent one star?</strong></summary>

No. A row may represent an object, an observation, or an individual measurement. The table's documentation determines what one row means.
</details>

<details>
<summary><strong>Q3. Why should a missing parallax not be replaced with zero?</strong></summary>

Zero is a numerical value with physical and mathematical meaning. A missing value means no usable value is supplied. Confusing the two can create invalid distance calculations.
</details>

<details>
<summary><strong>Q4. What is the difference between an object identifier and a measurement identifier?</strong></summary>

An object identifier identifies a celestial source. A measurement or row identifier identifies a particular record or observation associated with that source.
</details>

<details>
<summary><strong>Q5. What is the difference between TAP and ADQL?</strong></summary>

TAP is the protocol used to access a remote tabular service. ADQL is the query language used to request data from that service.
</details>

<details>
<summary><strong>Q6. What does JOIN do?</strong></summary>

JOIN combines records from related tables using a matching condition, commonly an object reference key.
</details>

<details>
<summary><strong>Q7. Why should we retrieve uncertainty along with parallax?</strong></summary>

The uncertainty indicates the precision of the measurement and is needed to assess reliability and estimate the uncertainty in derived distance.
</details>

<details>
<summary><strong>Q8. Does SIMBAD provide every raw telescope image?</strong></summary>

No. SIMBAD is an object-identification and literature database. Raw images and detailed observational products are generally obtained from the relevant observatory or survey archive.
</details>

## Query-writing challenge

Write an ADQL query that:

1. Selects `main_id`, `ra`, and `dec`.
2. Retrieves objects from `basic`.
3. Keeps objects with `ra` greater than 100 degrees.
4. Keeps objects with `dec` greater than 0 degrees.
5. Returns at most 20 rows.

<details>
<summary><strong>Show one possible answer</strong></summary>

```sql
SELECT TOP 20
    main_id,
    ra,
    dec
FROM basic
WHERE ra > 100
AND dec > 0
```
</details>

---

# 15. Further resources

| Resource | Use |
|---|---|
| [SIMBAD](https://simbad.cds.unistra.fr/) | Astronomical object database |
| [SIMBAD Harvard mirror](https://simbad.cfa.harvard.edu/simbad/) | Alternative SIMBAD access |
| [SIMBAD IDIA mirror](https://simbad.idia.ac.za/) | Alternative mirror |
| [Astroquery SIMBAD documentation](https://astroquery.readthedocs.io/en/stable/simbad/simbad.html) | Python interface and TAP queries |
| [IVOA ADQL specification](https://www.ivoa.net/documents/ADQL/) | ADQL reference |
| [ESA Gaia](https://www.cosmos.esa.int/web/gaia) | Gaia mission and data releases |
| [Gaia Archive](https://gea.esac.esa.int/archive/) | Query Gaia catalogue data |
| [VizieR](https://vizier.cds.unistra.fr/) | Discover and retrieve astronomical catalogues |
| [Astropy documentation](https://docs.astropy.org/) | Units, coordinates, tables, and astronomy tools |

---

# Final takeaway

The goal of this module is not merely to teach Python syntax or database commands.

It is to teach a scientific workflow:

```mermaid
flowchart TD
    A["Ask an astronomical question"] --> B["Identify the required quantities"]
    B --> C["Find a suitable catalogue or database"]
    C --> D["Inspect schema, units, and provenance"]
    D --> E["Write TAP / ADQL query"]
    E --> F["Retrieve real measurements"]
    F --> G["Check identifiers, missing values, uncertainties"]
    G --> H["Clean and combine records"]
    H --> I["Calculate physical quantities"]
    I --> J["Visualise and interpret"]
    J --> K["Document assumptions and conclusions"]
```

> **The mindset to develop:** Do not just download astronomical data. Ask where it came from, what each column means, which object it describes, how uncertain it is, and whether it is suitable for the scientific question.

This is the foundation for the next stages of astronomical data science: Gaia catalogue analysis, FITS files, photometric time series, light-curve analysis, stellar classification, and machine learning.
