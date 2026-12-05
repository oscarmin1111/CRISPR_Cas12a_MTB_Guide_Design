# CRISPR-Cas12a Guide RNA Design for *Mycobacterium tuberculosis*

Computational guide RNA design for CRISPR-Cas12a detection of *M. tuberculosis*, in two
parts: a general genome-wide pipeline, and a focused design for the RPA-CRISPR-Cas12a
tuberculosis assay developed in the **Hannanta-anan laboratory**, Department of
Biomedical Engineering, KMITL.

---

## Part 1 - Genome-wide guide design

`notebooks/Cas12a_MTB_Target_Design_v4.ipynb`

Scans the whole H37Rv chromosome, predicts cutting activity with a model trained on
published experimental data, and screens every candidate for off-target risk.

![pipeline validation](results/figures/pipeline_validation.png)

**(a)** Activity model on held-out data. **(b)** The same model trained on shuffled
labels, as a negative control. **(c)** Candidates surviving each filter.

| | |
|---|---|
| TTTV PAM sites, both strands | 37,371 |
| Guides passing all filters | 12,163 |
| Activity model, held-out Spearman r | 0.65 |
| Shuffled-label control | 0.07 |
| Guides matching MTB at more than one site | 1,390 (3.7%) |

Output: `results/data/Cas12a_MTB_guides_ranked.csv`

---

## Part 2 - rpoB design for the laboratory's TB assay

`notebooks/rpoB_Cas12a_Diagnostic_Design.ipynb`

The laboratory's platforms amplify a short *rpoB* region by RPA at 39 degC, then detect
the amplicon with LbCas12a and a fluorophore-quencher reporter. That changes the design
problem in two ways:

1. **A usable guide must lie inside the RPA amplicon.** Sites elsewhere in the 4.4 Mb
   chromosome are never amplified, so the assay never sees them.
2. **The goal is species discrimination, not clean editing.** A good diagnostic guide
   detects every member of the *M. tuberculosis* complex and matches no non-tuberculous
   mycobacterium (NTM).

![rpoB guide design](results/figures/rpoB_guide_design.png)

**(a)** All TTTV sites across *rpoB*, both strands. **(b)** Guides remaining after each
criterion.

| | |
|---|---|
| TTTV guides in *rpoB*, both strands | 25 |
| Pass the hard requirements | 18 |
| **Tier 1 - meet every criterion** | **2** |
| Tier 2 - one criterion relaxed | 9 |

**Tier 1 guides**

| Guide (5'-3') | Strand | PAM start | GC | Hairpin |
|---|---|---|---|---|
| `GACGATGTCAAGGCACCCGT` | + | 760,121 | 60% | 3 bp |
| `TGAGCCACATACACACGCAC` | - | 762,416 | 55% | 2 bp |

Shortlist with tier 2 backups: `results/data/rpoB_Cas12a_diagnostic_guides.csv`

### Design criteria

**Hard requirements**

- No match within 3 mismatches at any TTTV site in *M. avium*, *M. abscessus*,
  *M. kansasii*, *M. intracellulare* or *M. smegmatis*
- A match in *M. bovis* - the assay targets the whole *M. tuberculosis* complex
- A single site in MTB, inside the *rpoB* coding sequence
- No poly-T, which terminates Pol III transcription

**Soft criteria, taken from the laboratory's own paper** (ref 2)

- GC 30-60%: above 60% hinders strand unzipping, below 20% destabilises the
  crRNA-target hybrid. Their validated guide sits at about 60%.
- gRNA hairpin at most 3 bp: longer internal hairpins impair hybridisation kinetics
- No homopolymer run of 4 or more

Cas12a cannot cut without a PAM, so only TTTV sites in each reference genome count as
possible off-targets. Mismatches are Hamming distances over the 20-nt spacer, found
through an index on the 10 PAM-proximal nucleotides, where a mismatch abolishes cleavage.

---

## Method notes

- **Both strands** are scanned. DNA is double-stranded, and a single-strand scan sees
  about half the available targets.
- **PAM is TTTV**, not TTTN. `TTTT` is a poor PAM for Cas12a.
- **Self-targeting is checked.** A guide matching MTB more than once cuts more than once.
- **The activity model is validated against a shuffled-label control.** Without that
  control, a high accuracy says nothing.

### Version history

`notebooks/Cas12a_MTB_Target_Design_v3.ipynb` is kept for reference. It contained a
circular machine-learning label: the training label was computed arithmetically from
three of the four input features, so the model re-learned a formula it had been given
and its reported accuracy measured nothing. v4 corrects this by training on measured
indel frequencies and reporting a held-out score against a shuffled-label control.
v3 also scanned one strand only, accepted `TTTT` PAMs, and screened human off-targets
against a single 1.8 kb mRNA.

`report/Report.pdf` is the original v3 write-up, kept for reference.
It describes the superseded method and its conclusions no longer hold.
---

## References

Primary sources - the Hannanta-anan laboratory's CRISPR diagnostic platforms:

1. **Singh I, Compiro P, Keawsapsak P, Hannanta-Anan P.** Deep learning-assisted digital
   microfluidic platform for automated CRISPR/Cas12 detection of *Mycobacterium
   tuberculosis*. *ACS Meas Sci Au* **6**, 679-689 (2026).
   doi:10.1021/acsmeasuresciau.5c00208
2. **Thepbut A, Rupprom T, Thant LT, Nyein HK, Compiro P, Kaewsapsak P,
   Hannanta-Anan P.** Integrated optothermal paperfluidic platform for single-step,
   model-driven CRISPR-Cas12a diagnostics of *M. tuberculosis*. *ACS Omega* **11**,
   31169-31181 (2026). doi:10.1021/acsomega.6c00845
3. **Rupprom T, Min O, Boworntummarat R, Tangrattanakamolkul P, Nampeng J,
   Hannanta-anan P.** Integrated PMMA-paper hybrid microfluidics for CRISPR-Cas12a
   detection of *M. tuberculosis*. *BMEiCON-2026*, IEEE (2026).
4. **Samacoits A, et al., Hannanta-Anan P.** Machine learning-driven and smartphone-based
   fluorescence detection for CRISPR diagnostic of SARS-CoV-2. *ACS Omega* **6**,
   2727-2733 (2021). doi:10.1021/acsomega.0c04929
5. **Naranitus P, Aiamsa-At P, Sukonta T, Hannanta-Anan P, Chaijarasphong T.**
   Smartphone-compatible, CRISPR-based platforms for sensitive detection of acute
   hepatopancreatic necrosis disease in shrimp. *J Fish Dis* **45**, 1805-1816 (2022).
   doi:10.1111/jfd.13702

Assay chemistry and the published guide:

6. **Compiro P, Chomta N, Nimnual J, Sunantawanit S, Payungporn S, Rotcheewaphan S,
   Kaewsapsak P.** CRISPR-Cas12a-based detection and differentiation of *Mycobacterium*
   spp. *Clin Chim Acta* **567**, 120101 (2025). doi:10.1016/j.cca.2024.120101
   (corrigendum: **574**, 120333, doi:10.1016/j.cca.2025.120333)

Activity-model training data:

7. **Kim HK, Min S, Song M, Jung S, Choi JW, Kim Y, Lee S, Yoon S, Kim HH.** Deep
   learning improves prediction of CRISPR-Cpf1 guide RNA activity. *Nat Biotechnol*
   **36**, 239-241 (2018). doi:10.1038/nbt.4061

---

## Running it

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

Required in `data/`:

- `MTB_genome.fasta` - H37Rv, NC_000962.3 (included)
- `kim2018_source_data.xlsx` - Supplementary Table 1 of ref 7. Download from the
  publisher; it is not redistributed here.

All other reference genomes download from NCBI on first run.

---

## Limitations

- **The RPA amplicon boundaries are unknown.** The supplementary tables of ref 6 were
  not available, so part 2 covers the whole *rpoB* CDS. Guides must be intersected with
  the real amplicon before ordering.
- **Ortholog mismatch in the activity model.** The assay uses **Lb**Cas12a (NEB M0653T);
  the model is trained on **As**Cas12a. Both read TTTV, so site finding is unaffected,
  but predicted activity is a weak tiebreaker only, never a selection criterion.
  Specificity is pure sequence comparison and is unaffected.
- **Cis versus trans cleavage.** Ref 7 measured editing indels; a diagnostic depends on
  reporter *trans*-cleavage. The two correlate but are not the same quantity.
- **No human nuclear genome screen.** 3.1 Gb needs a dedicated index such as
  Cas-OFFinder or Bowtie. Only the human mitochondrial genome is covered.
- **Secondary structure is approximated.** The hairpin check counts the longest perfect
  self-complementary stem in the spacer; it is not a free-energy calculation.
- **No guide separates MTB from *M. bovis***, by design: both are *M. tuberculosis*
  complex, which the assay targets.
- **Nothing here has been tested experimentally.** These are bench candidates.

---

## Author

Oakar Min - Biomedical Engineering, King Mongkut's Institute of Technology Ladkrabang
