# Day 3 – Biopython

**Programme:** 5-Day Computer-Aided Drug Design (CADD) Bootcamp  
**Training provider:** [The Insilico Lab](https://www.linkedin.com/company/the-insilico-lab/)  
**Instructor:** Ishola Abeeb Akinwumi  
**Learning environment:** Google Colab, Python and Biopython

This page records my learning notes and selected results from Day 3 of the CADD bootcamp. The practical work focused on biological sequence analysis and protein structure processing using Biopython.

The executed assignment notebook is retained separately for course assessment. It is not redistributed in this public repository.

## What I learned

The Day 3 practical covered nine areas:

1. **DNA sequence analysis:** counting nucleotide bases, generating the reverse complement, transcribing DNA to RNA and translating codons into an amino-acid sequence.
2. **FASTA records:** creating sequence records, writing and reading FASTA files, and comparing record lengths.
3. **PDB structure retrieval:** downloading PDB entry 1A8O and inspecting its title, experimental method and resolution.
4. **Structure parsing:** using Biopython's PDB parser to inspect models, chains, standard residues, water molecules and other residue types.
5. **Residue identifiers:** distinguishing PDB residue numbering from positions within the protein chain, including modified amino acids.
6. **SEQRES and observed residues:** comparing the sequence declared in the PDB record with residues represented in the atomic coordinates.
7. **Structure cleaning:** separating protein and water records while retaining modified amino acids.
8. **Residue renumbering:** renumbering a chain and preserving a mapping between original and new residue labels.
9. **Protein properties:** calculating amino-acid composition, molecular weight and isoelectric point.

## Selected results from my completed exercise

The completed notebook's validation scorecard reported **32 of 32 checks passed**.

| Analysis | Observed result |
|---|---|
| DNA sequence | 57 bases; 15 adenine (A) bases |
| Reverse complement | Generated and validated against the assignment result |
| Translation | 18 amino acids before the stop codon |
| FASTA records | 3 records; the hemoglobin record was longest at 51 residues |
| Biopython | Version 1.88 |
| PDB entry | 1A8O – HIV capsid C-terminal domain |
| Experimental method | X-ray diffraction |
| Resolution | 1.70 Å |
| Structure contents | 1 model; chain A |
| Residues identified | 66 standard residues and 4 modified MSE residues |
| Water residues | 88 |
| Residue numbering | 151–220; 70 residues in the chain |
| SEQRES sequence | 70 residues |
| Observed sequence | 70 residues |
| Protein-only output | 556 atoms; 70 residues retained |
| Water-only output | 88 atoms |
| Modified residues retained | 4 MSE residues |
| Renumbered chain | 70 residues, numbered 1–70 |
| Molecular weight | 7.98 kDa |
| Isoelectric point | 5.28 |

These values describe the specific PDB entry and the completed assignment run.

## Key takeaways

- Biopython provides practical building blocks for sequence manipulation, FASTA processing and protein-structure parsing.
- Reverse-complement operations account for strand orientation; transcription and translation represent different steps in moving from nucleotide sequence to protein sequence.
- PDB residue identifiers are not necessarily the same as sequential positions in a protein chain. Keeping a mapping is important when renumbering structures.
- Modified amino acids can be represented as HETATM records while still belonging to the protein chain. In this exercise, four selenomethionine (MSE) residues were retained; removing every HETATM record would have discarded them.
- SEQRES records and observed residues in atomic coordinates describe related but distinct information. Here, both sequence counts were 70 residues, while the peptide builder reported three continuous coordinate stretches because it did not join the MSE records to their neighbours.
- Separating water records from protein records should be done selectively so that relevant modified residues are not lost.
- Protein molecular weight and isoelectric point can be calculated from the amino-acid sequence using Biopython's protein-analysis utilities.

## Tools and concepts explored

| Area | Tools / concepts |
|---|---|
| Sequence manipulation | Biopython Seq |
| Sequence records | SeqRecord, SeqIO, FASTA |
| Structure database | RCSB Protein Data Bank (PDB) |
| Protein structure parsing | Bio.PDB, PDBParser |
| Structure writing and selection | PDBIO, Select |
| Residue identification | ATOM, HETATM, standard and modified residues |
| Protein analysis | ProteinAnalysis, molecular weight, isoelectric point |
| Execution and visualization | Python, Google Colab, Matplotlib, RDKit |

## Data and acknowledgments

The structure used in the exercise was PDB entry [1A8O](https://www.rcsb.org/structure/1A8O).

I acknowledge [The Insilico Lab](https://www.linkedin.com/company/the-insilico-lab/) and instructor Ishola Abeeb Akinwumi for the CADD bootcamp instruction and the opportunity to work through these practical sequence-analysis and protein-structure exercises.

---

Part of my [The Insilico Lab CADD Bootcamp learning repository](../../README.md).
