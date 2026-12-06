---
layout: page
tags: [Jekyll, HADDOCK, Bonvin, Docking, Simulation, Molecular Dynamics, Structural Biology, Computational Biology, Modelling, Protein Structure]
modified: 
comments: false
image:
  feature: pages/banner_software.jpg
---
### Changes version December 2026
- Links added for alpha-D sugars to Ser and Thr (A1S/A1T patches) and adds the missing alpha O-glycosylation parameters
- Replaced the HLY residue, which had its hydroxyl on CE, by 5-hydroxylysine (LYZ, PDB atom names, OH on CD)
- Added missing parameters for modified amino acids
- Added support for succinylated lysine (SLL)
- Fixed the missing C2 chirality improper of sialic acid in the alpha(2,3), (2,6) and (2,8) linkage patches
- Aligned the force field parameters to haddock3
- Aligned re_dmso.inp to re_h2o.inp
- Remove the ion restraint energy from the final AIR energy
- Put the automatic ion restraints in their own NOE class (biharmonic, scale 1) instead of a duplicate dist class
- Set up runs from job_params.json files that have no temptrash_dir, e.g. examples/protein-protein
- Switched on hydrogen bond restraints automatically when an hbond file is provided 
- Added log-normal distance restraints as a new restraint class (LOGN_FILE in run.param); requires a CNS executable with the log-normal potential
- Updated the emtools python scripts


### Changes - version October 2026
- New glycan residues: 1-O-methyl-α-GlcNAc (NAA) and 1-O-methyl-α-GalNAc (NGM)
- Fixed the alpha-GalNAc (A2G) description and added a missing improper
- Linkage fixes in bondglycans.cns, ported from haddock3
- Coarse-grained DNA/RNA (Martini): Adenine SC1 now has its own bead type, which fixes the stretched SC1–SC4 bond and removes duplicate bonds
- Nucleic acids base-pair restraint detection now supports Hoogsteen pairs
- Nucleic acids chain break cutoff (dnacgbreak_cutoff) lowered from 10 to 6 Å, so a single missing nucleotide is now detected
- Nucleic acids bonded parameters are now identical to haddock3
- Fixed the alpha/beta phi/psi range check in the ssdihed restraints
- HA hydrogens are now kept so that chirality can be detected and enforced
- Dropped Python 3.9. Python 3.10 to 3.14 supported


### Changes - version July 2026
- Added support for glucosamine (GCS)
- Added support for O-glycosylated serine
- Added support for GalNAc-OMe
- Fixed issue in automatic flexibility definition (introduced in May)


### Changes - version May 2026
- Excluded water for the definition of flexible segments


### Changes - version March 2026 (haddock2.5 only)
- Added missing improper parameters for NGA glycan
- Correct bug causing automatic reduction of the cluster size for reclustering to fail
- Added support for THR glycosylation


### Changes - version August 2025 (haddock2.5 only)
- Increased some array size parameters in the provided CNS code
- Added support for pyro-glutamic acid (PCA)
- Modified analysis to write stage-specific CNS average job files
- Simplified CNS execution scripts
- Added check of coordinates for consistency with the PDB format


### Changes - version December 2024 (haddock2.5 only)
- Removed the minimisation of fully flexible regions during topology generation
- Changed nucleic acid oxygen phosphage naming to OP1/OP2 (inline with PDB naming)
- Fixed the class of hbond restraint to be hbon
- Fixed the detection of chain break for coarse-grained nucleic acids
- Updated CNS code modification instructions (cns1.3 dir)
- Added support for new glycan types (BDP, MMA, XYS, ABE)


### Changes - version March 2024
- Implemented missing glycan 1-6 linkage
- Shortened the distance cutoff for automatic detection of glycan linkages
- Added missing improper parameter for D-amino acid
- Added missing param for HYP (all atoms)
- Added missing improper for D-Ala
- Added missing impropers for D-amino acids and cis-peptide bond


### Changes - version August 2023
- Implemented missing glycan params into solvated docking generate-water.inp
- Added support for GLC-GLC alpha 1-1 linkage
- Added missing improper for NME methyl group
- Corrected read_noes.cns to take into account the lastit parameter for distance restraints
- Corrected linkage files (noter and noNter) to have an uncharged PRO when at the N-ter


### Changes - version January 2023
- Added missing SIA-NGA 2-6 glycosilic linkages
- Added support for SIA-SIA 2-8 linkages
- Implemented automatic DNA/RNA restraints definition


### changes- version August 2022
- Added support for 3-Hydroxyproline (HY3 residue)
- Added improper to tensor topology
- Extended support for 10 RDC restraint sets
- Implemented move of RDC and DANI tensors after it1 for numerical stability


### changes - version January 2022
- Minor changes in occupancy treatment for pharmacophore-based shape docking
- Added support for 2-N-acetyl-beta-D-galactopyranose (NGA)
- Added support for N-methylated Cter (NME residue)
- Various changes to support DPP membranes
- Made glycan rings rigid for torsion angle dynamics
- Corrected issue with initialisation of contact probabilities for solvated docking
- Corrected issue when using the DNA-RNA linkage file to keep the terminal 5'phosphate
- Corrected issue with BSA calculation in the presence of tensors
- Corrected issue with Rg energy in PDB output files


### Changes - version May 2021
- Fixed issue with grid package submission for model-specific ambig files
- Added carbohydrates to scoring scripts
- Fixed clustering issue in case of single model runs
- Improvements, optimizations and fixes to the internal scheduler subroutines


### Changes - version January 2021
- Added support ASN-BGC glycosilic linkage
- Fixed an issue in which clustering would fail if complexes had too many chains
- Added an extra check for solvated docking and waterdock
- Fixed a bug where simulations would fail if too many ions were restrained
- Improvements, optimizations and fixes to the internal scheduler subroutines


### Changes - version September 2020
- Added beta sialic acid (SIB), and additional linkages between glycans
- Added modified DNA baseJ (DJ)
- Corrected issue with automatic his protonation state
- Added automatic definition of restraints to maintain ions in their coordination sphere
- Modified analysis scripts to work with a single ligand molecule


### Changes - version July 2020
- Added support for glycosylated proteins
- Improved diagnostics
- Minor fixes and code cleaning
 

### Changes - version June 2020
- Adapted the CG-to-AA conversion script to allow to morph larger conformational changes
  and use secondary structure restraints
- Corrected an issue in automatic secondary structure definition leading failures for very large systems
- Exposed a new parameter in run.cns (flcut_nb) that allows to control the distance cutoff to automatically
  define semi-flexible regions

	
### Changes with respect to version 2.2
- Extension to up to 20 molecules docking
- Coarse grained docking implemented based on the Martini force field v2.2
  for both proteins and nucleic acids
- Z-restraining potential as implicit membrane restraining potential
- Cryo-EM restraints implementation
- Added option to turn off (partially) analysis (speeds up the overall running time)
  Default settings only perform clustering
- For refinement (randorien=false), missing atoms are now rebuilt in the context of the complex
- Added automatic identification of cyclic peptides
- Added automatic idenfification of D-amino acids
- Added support for C6 symmetry
- Added support for shapes
- Added option to automatically define HIS protonation states based on electrostatic energy
- Changed default dielectric treatment to distance dependent dielectric with eps=10 for it0 and 1 for it1
  (Note should not be used for nucleic acids and coarse graining)
- Turn off by default explicit solvent final refinement (only EM performed)
- Switched nucleic acid support to use 1/2 letter code for RNA/DNA
- Added option to fix molecules in their original position


* * *

<font size="-1">Please send any suggestions or enquiries to Alexandre Bonvin</font>
