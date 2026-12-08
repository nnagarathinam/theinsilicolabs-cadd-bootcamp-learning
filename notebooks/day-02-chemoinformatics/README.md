# Day 2 – Chemoinformatics

**Programme:** 5-Day Computer-Aided Drug Design (CADD) Bootcamp  
**Training provider:** [The Insilico Lab](https://www.linkedin.com/company/the-insilico-lab/)  
**Instructor:** Ishola Abeeb Akinwumi  
**Learning environment:** Google Colab, Python and RDKit

This page records my own learning notes and selected results from Day 2 of the CADD bootcamp. It is intended as a personal learning journal and portfolio entry.

The instructor-provided assignment notebook is retained separately for course assessment and is not redistributed in this public repository while its redistribution terms remain unconfirmed.

## What I learned

The Day 2 practical work covered nine areas of introductory cheminformatics:

1. **Molecular representation:** converting SMILES into RDKit molecule objects and calculating molecular descriptors for Imatinib.
2. **SMILES data cleaning:** validating molecular strings, canonicalizing alternate representations and identifying duplicates.
3. **EGFR activity data analysis:** calculating molecular descriptors and comparing compounds using the assignment's pIC50 activity threshold.
4. **Drug-likeness filters:** comparing Lipinski's Rule of Five with Veber's rules.
5. **Molecular similarity search:** using Morgan fingerprints and Tanimoto similarity to find compounds related to Erlotinib.
6. **Fingerprint comparison:** comparing Morgan fingerprints with MACCS keys and examining differences in similarity rankings and score distributions.
7. **Substructure analysis:** using SMARTS patterns to search for chemical motifs and compare group-level potency statistics.
8. **Chemical-series analysis:** extracting Bemis–Murcko scaffolds and examining potency variation among compounds sharing a scaffold.
9. **Activity cliffs:** investigating highly similar compounds with substantially different measured potency, including the effect of stereochemistry.

## Selected results from my completed exercise

The notebook's final validation scorecard reported **26 of 26 checks passed**. The following are selected results from my completed run:

| Analysis | Observed result |
|---|---|
| EGFR dataset | 5,568 compounds processed; no SMILES parsing failures |
| SMILES cleaning example | 8 input strings; 7 parsed; 1 invalid; 4 distinct compounds after canonicalization |
| EGFR activity grouping | 2,449 active and 3,119 inactive compounds using pIC50 ≥ 7 as the assignment threshold |
| Lipinski and Veber comparison | 3,054 passed Lipinski; 5,027 passed Veber; 2,992 passed both; 479 passed neither |
| Erlotinib similarity search | Highest Morgan similarity = 1.000; six compounds appeared in both Morgan and MACCS top-ten lists |
| Quinazoline substructure search | 1,753 compounds matched the quinazoline pattern |
| Murcko scaffold analysis | 1,917 distinct ring scaffolds; largest series contained 529 compounds |
| Activity-cliff search | 8 qualifying pairs were identified in a random sample of 1,500 compounds |

These values describe this particular assignment dataset and analysis. They should not be treated as general drug-discovery rules or independent evidence of clinical efficacy.

## Tools and concepts explored

| Area | Tools / concepts |
|---|---|
| Molecular representation | SMILES, RDKit molecule objects |
| Pattern matching | SMARTS, substructure search |
| Molecular descriptors | Molecular weight, cLogP, TPSA, HBD, HBA, rotatable bonds |
| Drug-likeness | Lipinski's Rule of Five, Veber's rules |
| Fingerprints | Morgan fingerprints, MACCS keys |
| Similarity | Tanimoto similarity, nearest neighbours, Spearman correlation |
| Chemical series | Bemis–Murcko scaffolds |
| Biological activity analysis | pIC50, median comparisons, activity cliffs |
| Execution and visualization | Python, Google Colab, Matplotlib, RDKit drawings |

## Key takeaways

- A molecular representation is a model of chemical structure; different representations preserve different information.
- Similarity scores depend on the fingerprint type and should always be reported with the representation used.
- A structural fragment associated with higher median potency does not, by itself, establish causation.
- Compounds sharing a central scaffold can still have substantially different biological activity because their substituents and stereochemistry matter.
- Simple correlations between individual descriptors and pIC50 are not substitutes for validated potency-prediction models.

## Data source and acknowledgments

The EGFR compound-activity dataset used in the exercise was loaded from the [TeachOpenCADD repository](https://github.com/volkamerlab/teachopencadd).

I acknowledge [The Insilico Lab](https://www.linkedin.com/company/the-insilico-lab/) and instructor Ishola Abeeb Akinwumi for the CADD bootcamp instruction and the opportunity to work through these practical cheminformatics topics.

---

Part of my [The Insilico Lab CADD Bootcamp learning repository](../../README.md).
