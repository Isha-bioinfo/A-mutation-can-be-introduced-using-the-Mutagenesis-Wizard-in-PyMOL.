# Structural Analysis of a Protein and Its Variants using PyMOL

## Project Overview

This project demonstrates how to perform **molecular visualization and structural analysis of a protein** using PyMOL.
The aim is to analyze the **3D structure of a protein**, identify important structural regions such as **active sites, ligand binding sites, and mutations**, and compare the **wild-type protein with its variant forms**.

PyMOL is a powerful molecular visualization tool widely used in **bioinformatics, structural biology, and drug discovery**.

---

## Objectives

* Retrieve a protein structure from the **Protein Data Bank (PDB)**.
* Visualize the protein in **PyMOL**.
* Highlight **active sites and ligand binding sites**.
* Introduce a **mutation (variant)** in the structure.
* Compare **wild-type vs mutant structure**.
* Analyze possible **structural changes caused by mutation**.

---

## Tools and Databases Used

* PyMOL – Molecular visualization software
* PDB (Protein Data Bank) – Protein structure database
* UniProt – Protein sequence and functional information

---

## Workflow / Pipeline

### 1. Protein Structure Retrieval

* Search for the target protein in **UniProt**.
* Identify the corresponding **PDB structure ID**.
* Download the **.pdb structure file** from the PDB database.

Example:
Protein: Tumor Protein p53
PDB ID: 1TUP

---

### 2. Load Structure in PyMOL

Open PyMOL and load the PDB structure.

Command:

load protein_structure.pdb

This will display the **3D structure of the protein**.

---

### 3. Visualize the Protein Structure

Different visualization styles can be used.

Commands:

show cartoon
color cyan

This will display the **secondary structure (alpha helices and beta sheets)**.

---

### 4. Highlight Active Site or Ligand Binding Site

Active sites can be highlighted using selection commands.

Example:

select active_site, resi 120+121+122
show sticks, active_site
color red, active_site

This highlights the **important residues involved in protein function**.

---

### 5. Introduce Mutation (Variant Analysis)

A mutation can be introduced using the **Mutagenesis Wizard** in PyMOL.

Steps:

1. Open Wizard
2. Select Mutagenesis
3. Choose residue position
4. Change amino acid
5. Apply mutation

Example mutation:

R175H mutation in p53

---

### 6. Compare Wild-Type vs Mutant Protein

Load both structures.

Commands:

load wildtype.pdb
load mutant.pdb

Align structures:

align mutant, wildtype

This helps visualize **structural differences caused by mutation**.

---

## Results and Interpretation

* The wild-type structure shows normal folding of the protein.
* The mutation may cause **local conformational changes**.
* Structural changes can affect:

  * ligand binding
  * protein stability
  * biological activity

Such analysis is useful for understanding **disease-associated mutations**.

---

## Applications

* Drug discovery
* Mutation impact analysis
* Protein structure studies
* Cancer mutation analysis
* Structural bioinformatics

---

## Conclusion

This project demonstrates how **PyMOL can be used for structural visualization and mutation analysis of proteins**.
By comparing **wild-type and mutant structures**, researchers can understand how mutations influence protein structure and function.

---

## Author

Isha Mehta
M.Sc Biotechnology
Bioinformatics Project
