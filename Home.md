## HSP90-Fagaceae: An Interactive R Shiny App for Centralizing Genomic Data of Heat Shock Protein in Fagaceae Species

Welcome to the HSP90-Fagaceae wiki! Here you will find the documentation of this Shiny app. In this section, the structure of this tool is presented, along with a brief description of each module, including examples of inputs and outputs where relevant.


## 🧩 App Modules Overview

| Modules                 |
|-------------------------|
| [Information on Fagaceae](#information) 
| [HSP90 Database](#database)    
| [HSP90 Amino Acid Sequences:](#sequence)   
| [Phylogenetic Tree](#tree) 
| [BLASTp](#blastp)   
| [Sequence Aligner](#align)    

---

## <a id="information"></a>  Information on Fagaceae
This section provides taxonomic descriptions of the main species of the Fagaceae family, accompanied by images and an interactive map that displays their natural habitat and areas where they have been introduced.

![Module 1](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/1.PNG?raw=true)

<br>

## <a id="database"></a>  HSP90 Database
Includes a table with the characterization of HSP90 proteins from the species mentioned in the previous module. This table allows users to select/deselect columns, filter by names, and download its content in a CSV file.

![Module 2](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/2.PNG?raw=true)

<br>

## <a id="sequence"></a>  HSP90 Amino Acid Sequences
A module that provides the protein sequences from Module 2, which can be downloaded in FASTA format.

![Module 3](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/3.PNG?raw=true)

<br>

## <a id="tree"></a>  Phylogenetic Tree
Contains an image of the HSP90 phylogenetic tree, which can be downloaded in Newick format.

![Module 4](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/4.PNG?raw=true)

<br>

## <a id="blastp"></a> BLASTp
Enables local protein searches by homology using NCBI's BLASTp. Results are displayed in an interactive table, where individual entries can be selected to view alignments.

![Module 5](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/5.PNG?raw=true)

<br>

## <a id="align"></a>  Sequence Aligner
Module that allows the alignment of amino acid and nucleotide sequences using three algorithms: ClustalW, ClustalOmega, and Muscle. The alignments can be downloaded in FASTA format.

![Module 6](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/6.PNG?raw=true)