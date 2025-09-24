## HSP90-_Fagaceae_: An Interactive R Shiny App for Centralizing Genomic Data of Heat Shock Protein in _Fagaceae_ Species

Welcome to the HSP90-_Fagaceae_ wiki! Here you will find the documentation of this Shiny app. In this section, the structure of this tool is presented, along with a brief description of each module, including examples of inputs and outputs where relevant.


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

## <a id="information"></a>  Information on _Fagaceae_
This section provides taxonomic descriptions of key species within the Fagaceae family (e.g., _Castanea crenata_, _Castanea sativa_, _Quercus suber_), accompanied by high-quality images and an interactive map. The map displays both the natural habitats and regions where these species have been introduced. Users can explore specific species by selecting them from the dedicated selection box.

![Module 1](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/1.PNG?raw=true)

<br>

## <a id="database"></a>  HSP90 Database
This module displays a searchable and customizable table containing detailed information on HSP90 proteins from the species listed in the Fagaceae section. Users can filter the data by species, gene name, or accession number, and show or hide specific columns as needed. The table can be fully or partially downloaded in CSV format, depending on the applied filters.

![Module 2](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/2.PNG?raw=true)

<br>

## <a id="sequence"></a>  HSP90 Amino Acid Sequences
Provides downloadable protein sequences in FASTA format corresponding to the HSP90 entries in the database. This module is useful for downstream applications such as alignment or phylogenetic inference.

![Module 3](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/3.PNG?raw=true)

<br>

## <a id="tree"></a>  Phylogenetic Tree
Displays a visual representation of the phylogenetic relationship between HSP90 proteins across the _Fagaceae_ species analyzed in this study. The phylogeneticc tree can be dowloaded in Newick format, enabling further exploration with other tools. 

![Module 4](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/9.PNG?raw=true)

This module also offers an interactive HSP90 phylogeny viewer integrated with the iTOL platform. Users can zoom, explore, collapse or expand clades, search for specific identifiers, and view bootstrap support values within the app. The tree can be customized and exported as an image for further use.

![Module 4](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/10.PNG?raw=true)

<br>

## <a id="blastp"></a> BLASTp
This section allows users to perform protein similarity searches within the available proteome of the studied Fagaceae species using the NCBI BLASTp algorithm. Results are displayed in an interactive table containing details such as score, percentage identity, and E-value. Users can select individual rows to view the alignment between the query sequence and the matched (subject) sequence. Both the BLASTp results can be downloaded in CSV format, and the subject sequence of a selected hit can be exported in FASTA format.

![Module 5](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/5.PNG?raw=true)

<br>

## <a id="align"></a>  Sequence Aligner
Module that allows the alignment of amino acid and nucleotide sequences using one of three algorithms: ClustalW, ClustalOmega or Muscle. Users must specify their input sequence type and select the desired alignment algorithm. The resulting alignments are diplayed within the app and can be downloaded in FASTA format for subsequent analysis.

![Module 6](https://github.com/AGR114molecularBreeding/castanea/blob/main/HSP90/Wiki%20figures/6.PNG?raw=true)