# Data conversion
We have defined recurring patterns of biological processes found in Reactome and translated them into causal interactions. 

## Transcription
Transcription is commonly represented in Reactome as the event where a transcription factor TF, which can be a single protein or a complex of biological entities, binds to the gene TG and forms a complex and this complex can stimulate or inhibit the transcription of the gene into a nucleic acid or a protein (see left side of the figures below).

In the following examples, the TF is represented as a complex.

> Notes:  
> 1. TG stands for 'target gene'.  
> 2. The representation of a reaction where the gene is transcribed into a protein is a shortcut that does not represent the 'translation' event. 

### Transcription with a protein being the product
The causal interaction is assessed between the complex formed by the TF and the TG, and the protein that is indirectly transcribed then translated. (In this type of reaction, the translation event is not explicitly shown).

![Transcription protein](https://github.com/vtoure/causal-extractor/blob/development/wiki/images/transcription_output_protein.svg)  
**Example of a positive regulation of the transcription of a protein.** The TF-TG complex up-regulates the protein. Depending on the active state of the protein, the effect is either an up-regulation of the protein's activity (1) or an up-regulation of the protein's quantity by expression (2). The biological mechanism is defined as a "transcription regulation". A protein is defined as being active when it has been found, at least once, in the whole Reactome pathway database acting as a catalyst or regulator of a reaction.

### Transcription with a nucleic acid being the product
The causal interaction is assessed between the complex formed by the TF and the TG, and the nucleic acid that is transcribed by the gene.

![Transcription nucleic acid](https://github.com/vtoure/causal-extractor/blob/development/wiki/images/transcription_output_rna.svg)  
**Example of a positive regulation of the transcription of a nucleic acid.** The complex TF-TG up-regulates the RNA.


## Translation