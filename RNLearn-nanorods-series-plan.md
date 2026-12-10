# RNLearn series plan: Nanorods and Nanocolumns, from growth to light

*Drafted 10 December 2026. Planning file only. Nothing here is linked from the site yet.*

## Why this series, and why now

The Lab Notebook reading path (Parts 01–14) already explains light in matter, plasmonics, SERS,
SPR and vacuum deposition. What it doesn't yet cover is the **structure in the middle**: the
nanorods and nanocolumns that turn an evaporated metal film into a SERS substrate, a
graded-index coating or a chiral filter. That is your own research territory (GLAD-grown
nanosculptured thin films for SERS virus detection), so this series can be the most first-hand
one on the site.

**Audience:** the same as the reading path, from final-year undergraduates to early PhD
students in physics, chemistry, materials science or biomedical engineering.
**Voice:** "from first principles". Every equation earns its place, and every post ends on
something from the bench.
**Format:** about 3,000–5,000 words per post, 4–8 figures, one interactive widget where it
helps, cross-links to the existing parts, and a short "Further reading" list of 5–8 key papers.
**Cadence:** one post every two to three weeks, as the reading path did, so twelve posts take
roughly six months.

---

## Series arc at a glance

| # | Working title | Arc | Builds on (existing posts) |
|---|---|---|---|
| N1 | Why shape matters: rods, wires, columns and pillars | Foundations | optics-basics, spectroscopy |
| N2 | The optics of a single nanorod: two plasmons and a waveguide | Foundations | spectroscopy, optics-basics |
| N3 | Growing rods in a beaker: seeds, surfactants and templates | Fabrication | — |
| N4 | Glancing angle deposition from first principles | Fabrication | vacuum-deposition |
| N5 | Sculpting with shadows: zigzags, helices, Janus rods and seeds | Fabrication | vacuum-deposition, alignment |
| N6 | Carving rods from the top down: lithography and etching | Fabrication | microscopes |
| N7 | A forest as an optical material: effective media, birefringence and anti-reflection | Optics | optics-basics, coherence |
| N8 | Chiral films and circular Bragg filters | Optics | coherence, spectrometers |
| N9 | Plasmonic nanorods as sensors: LSPR, figure of merit and hyperbolic arrays | Sensing | spr-fundamentals, antibody-spr |
| N10 | Nanorod arrays for SERS: from Ag rods to a virus fingerprint | Sensing | spectroscopy, raman-variants, sers-label-free, sers-clinical |
| N11 | Rods that emit and absorb: nanowire lasers, nanocolumn LEDs and light trapping | Devices | cameras, spectrometers |
| N12 | Measuring a nanorod film, and what comes next | Practice and outlook | microscopes, spectrometers, software-story |

If you'd rather fold the series into the existing path, these become **Parts 15–26**.
Otherwise, keep them as a separate RNLearn track with its own "N" numbering and a landing card on `blog.html`.

---

## Post-by-post outlines

### N1 — Why shape matters: rods, wires, columns and pillars
**Hook:** Two films of the same silver, the same thickness and the same evaporator look
completely different under the SEM and give a SERS signal a million times apart. The difference
is the shape.
- Vocabulary, untangled: nanoparticle, nanorod, nanowire, nanocolumn, nanopillar, nanowhisker,
  sculptured thin film. Different communities use different names for the same object.
- Aspect ratio as the key parameter. Breaking spherical symmetry gives polarisation dependence,
  more than one resonance, and a long axis for guiding light.
- Three ways a rod talks to light: as a plasmonic antenna (metals), as a waveguide or resonator
  (dielectrics and semiconductors), and, in a dense array, as part of an effective medium.
- A map of the series: fabrication → optics → sensing → devices.

**Figures:** a "zoo" panel of SEM-style sketches; aspect-ratio axis from sphere to wire; a
three-role diagram.
**Interactive:** none. Keep the opener light.

### N2 — The optics of a single nanorod: two plasmons and a waveguide
- Quasi-static polarisability of an ellipsoid; depolarisation factors; Gans theory.
- Transverse versus longitudinal LSPR. Why the longitudinal peak red-shifts almost linearly with
  aspect ratio. Polarisation-resolved extinction.
- Beyond quasi-statics: retardation, multipolar modes and the rod as a Fabry–Pérot plasmon antenna.
- Dielectric and semiconductor rods: guided and leaky modes, Mie-type resonances; why a ZnO rod
  can be a laser cavity (sets up N11).
- Near-field "lightning-rod" enhancement at the tips (sets up N10).

**Interactive:** a Gans-theory calculator. Sliders for aspect ratio and surrounding refractive
index; live extinction spectrum for Au and Ag using tabulated optical constants.
**Bench note:** a short COMSOL or FDTD walk-through of a single Ag rod, showing |E|² maps for
both polarisations.

### N3 — Growing rods in a beaker: seeds, surfactants and templates
- **Seed-mediated Au nanorods** (Nikoobakht–Murphy): seed solution, CTAB growth solution, the
  role of AgNO₃, and why the mechanism is still debated. LSPR tunability comes mostly from silver
  content. Yield, shape impurities and CTAB toxicity.
- **Hydrothermal ZnO nanorods:** why a seed layer is needed, plus pH, temperature and growth time.
- **Vapour–liquid–solid (VLS) growth:** a catalyst droplet as a one-dimensional crystal factory.
- **Template synthesis:** anodic aluminium oxide (AAO) with electrodeposition, which leads to
  the nanorod metamaterials in N9.
- Comparison table: cost, order, crystallinity, materials, scale-up.

**Figures:** a step diagram for each route; colour photo strip of Au nanorod solutions of
increasing aspect ratio.

### N4 — Glancing angle deposition from first principles *(the flagship post)*
- Recap of vacuum deposition (link to Part 10): mean free path, line-of-sight flux.
- **Ballistic shadowing:** the core idea, and why it needs α ≳ 70–80°.
- Competition between shadowing and adatom diffusion: substrate temperature, T/Tₘ and the
  structure-zone model.
- Column tilt: the empirical tangent rule and cosine rule, and where each fails.
- Porosity and density versus deposition angle. Why columns broaden and some go extinct as the
  film grows (competition).
- Rotation (φ): from slanted columns to vertical posts.
- Practical realities: quartz-crystal monitor tooling at oblique angles, rate stability, source
  type (thermal, e-beam, sputter), sample size and uniformity.

**Interactive:** a ballistic-shadowing toy model in the browser, a 2-D random-deposition
simulation. Change α and diffusion length, and watch columns emerge. Add a tilt-angle
calculator comparing the tangent and cosine rules.
**Bench note:** your own GLAD workflow: substrate mounting, angle calibration, what an SEM
cross-section tells you, and what goes wrong.

### N5 — Sculpting with shadows: zigzags, helices, Janus rods and seeds
- Substrate motion programmes: zigzag/chevron, helix (slow continuous φ), PhiSweep, and
  "serial bideposition" for birefringent films.
- **Dynamic shadowing growth:** multilayer and co-deposition rods, side-coated (Janus) rods,
  and core–shell structures.
- **Seeded or templated GLAD:** lithographic or colloidal seeds for periodic columns.
- Combining GLAD with post-processing: annealing, oxidation, dewetting, and ALD over-coating.

**Figures:** a gallery of motion programmes, each with its resulting structure.
**Interactive:** a 3-D "column sculptor" that takes a φ(t) and α(t) programme and draws the column.

### N6 — Carving rods from the top down: lithography and etching
- Electron-beam lithography (resolution against throughput), nanoimprint (master stamps),
  colloidal or nanosphere lithography (cheap, but hard to align), laser-interference lithography.
- Pattern transfer: lift-off, reactive-ion etching (Bosch, cryo), metal-assisted chemical
  etching (MACE) for Si nanowires, and FIB milling.
- When to choose top-down over bottom-up: order, defect tolerance and cost per cm².

**Figures:** a decision-tree graphic; comparison table.

### N7 — A forest as an optical material: effective media, birefringence and anti-reflection
- Effective-medium theory: Maxwell-Garnett and Bruggeman; the anisotropic Bruggeman EMA for
  slanted columns; depolarisation factors as "shape memory".
- Form birefringence and biaxial films; generalised ellipsometry as the measurement tool.
- **Graded-index anti-reflection coatings:** porous nanorod layers with n down to ~1.05
  (Xi, Schubert et al., *Nature Photonics* 2007); broadband and omnidirectional behaviour.
- GLAD Bragg reflectors, rugate filters and humidity-responsive optical sensors.

**Interactive:** a transfer-matrix calculator. Stack graded-index layers and see the reflectance
of a single quarter-wave layer against a graded profile.

### N8 — Chiral films and circular Bragg filters
- Helical GLAD films (Robbie, Brett and Lakhtakia, *Nature* 1996): optical activity from an
  inorganic film.
- The circular Bragg phenomenon: one handedness reflected, the other transmitted. Pitch sets
  the band.
- Devices: circular-polarisation filters, spectral-hole filters, mid-IR ZnSe chiral films;
  plasmonic chiral films and chiro-optical sensing.
- Link to circular dichroism spectroscopy.

**Figures:** a helix diagram with handedness, and a simulated reflectance of LCP versus RCP.

### N9 — Plasmonic nanorods as sensors: LSPR, figure of merit and hyperbolic arrays
- LSPR refractive-index sensing: sensitivity (nm/RIU), FWHM and figure of merit. Why the
  highest-aspect-ratio rods aren't the best sensors (FOM peaks near aspect ratio ~3.5–4.5).
- Bulk versus surface sensitivity; decay length; and how it compares with propagating SPR
  (link to Part 11).
- Surface functionalisation (link to Part 12, antibodies).
- **Nanorod hyperbolic metamaterials:** Au rods in AAO, ENZ behaviour, guided modes, and very
  high bulk sensitivities.
- Biomedical side-bar: Au nanorods for photothermal therapy and bio-imaging (NIR window).

### N10 — Nanorod arrays for SERS: from Ag rods to a virus fingerprint
- Why tilted Ag rods are good SERS substrates: inter-rod gaps, tip hot spots, a large surface
  area and a reproducible wafer-scale process.
- History: OAD Ag nanorods (Zhao, Dluhy, Tripp et al., ~2005–2006); enhancement factors reported
  above 10⁸; distinguishing influenza strains and rotavirus fingerprints.
- Optimisation knobs: deposition angle (~85–86°), rod length, substrate temperature, and
  polarisation and angle dependence.
- Your work: GLAD nanosculptured films, a five-virus SERS dataset and ML classification
  (*Biosens. Bioelectron.* 2025). Close the loop with Parts 09 and 13.
- Reproducibility and how to report an enhancement factor honestly.

**Bench note and Lab2Life:** a good candidate for a video companion (GLAD run → SEM → Raman map).

### N11 — Rods that emit and absorb: nanowire lasers, nanocolumn LEDs and light trapping
- **Nanowire lasers:** ZnO and GaN Fabry–Pérot cavities with facet feedback (Johnson et al.
  2001 onwards), the threshold, and the p-type ZnO problem.
- **Nanocolumn LEDs and micro-LEDs:** selective-area growth by MBE and MOVPE; core–shell
  junctions; why bottom-up avoids sidewall etch damage at micro-LED sizes.
- **Photodetectors:** hydrothermal ZnO UV sensors, and OAD/GLAD photodetectors.
- **Light trapping:** black silicon, Si nanowire arrays and radial junctions; graded-index
  suppression of reflection.

### N12 — Measuring a nanorod film, and what comes next
- A characterisation toolkit: SEM top view and cross-section (image analysis for diameter,
  tilt and density), TEM, AFM, UV-Vis-NIR extinction, ellipsometry, XRD, BET porosity.
- Simulation: COMSOL and FDTD set-up tips for periodic and random arrays.
- A reproducibility checklist for a nanorod paper.
- Outlook: wafer-scale GLAD, ML-guided inverse design, flexible substrates, and clinical
  translation.
- Optional: a small SEM-image analysis tool (an RNSpectraX-style side project) as a companion.

---

## Extras that strengthen the series
1. **Glossary page** (`learn-nanorods-glossary.html`) covering OAD, GLAD, STF, CSTF, LSPR, EMA,
   ENZ, SAG, VLS and other terms, linked from every post.
2. **Three interactive widgets** reused across posts: Gans calculator (N2), shadowing simulator
   (N4), transfer-matrix AR calculator (N7).
3. **Lab2Life companions:** audio for N4 and N7, video for N10.
4. **One downloadable cheat-sheet** (PDF) of fabrication routes against applications.
5. **SEO:** target phrases such as "glancing angle deposition explained", "gold nanorod
   plasmon aspect ratio", "nanorod SERS substrate" and "graded index antireflection coating".
   Add these to `SEO.md`.

## Proposed schedule

| Post | Target date |
|---|---|
| N1 | 6 Jan 2027 |
| N2 | 20 Jan 2027 |
| N3 | 3 Feb 2027 |
| N4 | 24 Feb 2027 |
| N5 | 10 Mar 2027 |
| N6 | 24 Mar 2027 |
| N7 | 14 Apr 2027 |
| N8 | 28 Apr 2027 |
| N9 | 12 May 2027 |
| N10 | 2 Jun 2027 |
| N11 | 16 Jun 2027 |
| N12 | 30 Jun 2027 |

## Numbers to verify against the primary papers before publishing
These came from abstracts or second-hand citations during the literature search:
- Ag nanorod SERS enhancement factor >10⁸ (Zhao et al. 2005; Driskell et al.).
- n ≈ 1.05 for oblique-angle SiO₂ (Xi et al., *Nat. Photonics* 1, 176, 2007).
- Au nanorod sensitivity ~400–540 nm/RIU and the FOM maximum at aspect ratio 3.5–4.5.
- Au nanorod LSPR tunable from 613 to 912 nm by varying AgNO₃ alone (specific protocol).
- The deposition-angle threshold for columnar growth (~70–80°) and the 85–86° optimum for Ag
  SERS rods.

## Key sources found (starting reading list)

**GLAD / OAD fundamentals**
- Hawkeye & Brett, "Glancing angle deposition: fabrication, properties, and applications of
  micro- and nanostructured thin films", *J. Vac. Sci. Technol. A* 25, 1317 (2007); also the
  book by Hawkeye, Taschuk & Brett (Wiley, 2014).
- Oblique-angle deposition review (shadowing models): https://core.ac.uk/download/36212391.pdf
- GLAD overview (TIB): https://oa.tib.eu/renate/bitstream/123456789/10952/1/Glancing_angle_deposition.pdf
- Template-assisted GLAD, MD study: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3733689/
- He & Zhao, "Advanced multi-component nanostructures designed by dynamic shadowing growth",
  *Nanoscale* 3, 2361 (2011): https://pubs.rsc.org/en/content/articlelanding/2011/nr/c1nr10103j
- Zhao, "Dynamic shadowing growth and its energy applications", *Front. Energy Res.* (2014):
  https://www.frontiersin.org/articles/10.3389/fenrg.2014.00038/text
- Helical GLAD growth review (Nanoscale): https://pubs.rsc.org/en/content/getauthorversionpdf/C4NR00249K

**Recent GLAD reviews (2022–2025)**
- GLAD nanopillar arrays for optoelectronics (2025): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12566347/
- GLAD in gas sensing (2025): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12298536/
- OAD photodetectors (*Micromachines* 2025): https://mdpi.com/2072-666X/16/8/865
- GLAD nanostructures for biosensing: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9775079/

**Chemical and template synthesis**
- Gold nanorod synthesis (Sigma-Aldrich technical article):
  https://www.sigmaaldrich.com/technical-documents/articles/material-matters/synthesis-of-gold-nanorods.html
- Silver-assisted small Au nanorods: https://pmc.ncbi.nlm.nih.gov/articles/PMC6714599
- Au nanorod synthesis reviews: https://pmc.ncbi.nlm.nih.gov/articles/PMC7970564 ,
  https://pmc.ncbi.nlm.nih.gov/articles/PMC8028147
- ZnO nanorod growth and optoelectronics (*Front. Mater.* 2021):
  https://www.doi.org/10.3389/FMATS.2021.613825
- Hydrothermal ZnO UV sensors review: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8347016/
- ZnO photodetectors and LEDs (*Crystals*): https://www.mdpi.com/2073-4352/8/5/223
- AAO-templated Au nanorod hyperbolic metamaterials: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6566159/
- Electroplated nanorod metamaterials for biosensing: https://arxiv.org/pdf/2211.10361

**Top-down fabrication**
- Nanostructure lattice fabrication review (2024): https://www.researching.cn/ArticlePdf/m00095/2024/6/6/5.pdf
- Comparison table of patterning methods: https://pmc.ncbi.nlm.nih.gov/articles/PMC7610849/table/T1
- Ordered Si nanopillars by lithography and MACE: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3570473/

**Optics of nanocolumnar films**
- Xi, Schubert et al., graded-index low-n coatings, *Nat. Photonics* 1, 176 (2007):
  https://www.doi.org/10.1038/NPHOTON.2007.26 ; SPIE news: https://amp.spie.org/news/0754-thin-film-coatings-that-reflect-virtually-no-light
- Anisotropic Bruggeman EMA for slanted columnar films: https://ar5iv.arxiv.org/html/1307.5091
- Characterising highly anisotropic 3-D nanostructured surfaces: https://ar5iv.arxiv.org/html/1308.2942
- Scaling rules from optical anisotropy (Kilic et al.): https://ar5iv.labs.arxiv.org/html/2312.00779
- Generalised ellipsometry of slanted Cr columns (*Opt. Lett.* 2009): https://opg.optica.org/abstract.cfm?URI=ol-34-7-992
- Schmidt PhD thesis (UNL 2010): https://core.ac.uk/download/17240658.pdf
- Robbie, Brett & Lakhtakia, chiral films, *Nature* 384, 616 (1996): https://www.nature.com/articles/384616a0.pdf
- Lakhtakia, sculptured thin films review: https://ar5iv.labs.arxiv.org/html/cond-mat/0112070
- Circular polarisation filters from CSTFs (*Opt. Eng.* 2000):
  https://ebooks.spiedigitallibrary.org/journals/optical-engineering/volume-39/issue-07/0000/Circular-polarization-filters-made-of-chiral-sculptured-thin-films/10.1117/1.602570.full
- Mid-IR chiral STFs: https://arxiv.org/pdf/1806.00986

**Plasmonic sensing and SERS**
- Au nanorod RI sensitivity and FOM: https://pmc.ncbi.nlm.nih.gov/articles/PMC6210301 ,
  https://www.mdpi.com/1424-8220/18/10/3458 , https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11027724/
- Nonlinear theory and FOM of Au nanorods (*J. Nanophotonics* 2011):
  https://spiedigitallibrary.org/journals/journal-of-nanophotonics/volume-5/issue-1/051506/Nonlinear-optical-theory-and-figure-of-merit-of-surface-plasmon/10.1117/1.3543815.short
- Au nanorod optics review (*RSC Adv.* 2023): https://pubs.rsc.org/en/content/articlehtml/2023/ra/d3ra05487j
- Au nanorods in photothermal therapy: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8100678/
- Ag nanorod arrays distinguish virus strains (SPIE): https://amp.spie.org/news/0438-silver-nanorod-arrays-can-distinguish-virus-strains
- Rotavirus SERS fingerprints on Ag nanorods: https://pmc.ncbi.nlm.nih.gov/articles/PMC2856680
- Ag nanorods by oblique thermal evaporation versus substrate temperature: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4464578/
- Anisotropic SERS of Ag nanorods against ellipsometry: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5487367/
- AgNR SERS review (*Nanoscale Res. Lett.* 2015): https://link.springer.com/10.1186/s11671-015-0962-8
- Negri PhD thesis (UGA 2012): https://getd.libs.uga.edu/pdfs/negri_pierre_201212_phd.pdf

**Emitters, detectors and light trapping**
- Couteau et al., nanowire lasers review (*Nanophotonics* 2015):
  https://web.spms.ntu.edu.sg/~oson/publications/papers/Nanophotonics%204,%2090%20%282015%29.pdf
- Nanowire waveguides and lasers (*Front. Chem.* 2021): https://www.frontiersin.org/articles/10.3389/fchem.2020.613504
- Optically pumped nanowire lasers (*Adv. Opt. Photon.*): https://dx.doi.org/10.1364/AOP.5.000216
- MBE selective-area growth of III-N nanocolumns: https://core.ac.uk/download/148673895.pdf
- Bertness (NIST), catalyst-free GaN nanowires: https://www.ctcms.nist.gov/%7Edavydov/11Bertness_GaN%20growth_IEEE.pdf
- Bottom-up micro-LEDs (Lund): https://lup.lub.lu.se/record/1d2a3573-70ca-4d58-aac4-bd7590641e2d
- Black silicon review (*Energy Environ. Sci.* 2014): https://www.doi.org/10.1039/C4EE01152J
- Photon management in Si PV: https://arxiv.org/pdf/2308.02759
- Light-trapping limits in Si nanowire arrays: https://arxiv.org/pdf/1605.04813
