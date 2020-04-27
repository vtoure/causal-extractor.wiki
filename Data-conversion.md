# Data conversion
We have defined recurring patterns of biological processes found in Reactome and translated them into causal interactions. 

## Transcription
Transcription is commonly represented as the event where a transcription factor TF (i.e., protein or complex) binds to the gene TG and forms a complex and this complex can stimulate or inhibit the transcription of the gene into a nucleic acid or a protein.

> Notes:  
> 1. TG stands for 'target gene'.  
> 2. The representation of a reaction where the gene is transcribed into a protein is a shortcut that does not represent the 'translation' event. 

### Transcription with a protein being the product

### Transcription with a nucleic acid being the product
The causal interaction is assessed between the complex, formed by the TF and the TG, and the nucleic acid that is transcribed by the gene.

![Transcription nucleic acid](https://github.com/vtoure/causal-extractor/blob/development/wiki/images/transcription_output_rna.svg)  
**Example of a positive regulation of the transcription.** The TF is a complex or a protein that binds to a specific TG. The binding can enables the transcription of the TG into a RNA. The resulting causal interactions is defined as: the complex TF-TG up-regulates the RNA.


## Translation