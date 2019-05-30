**1 Structural annotation**

**Maker2** is structural annotation pipeline, designed for both eukaryotic and
prokaryotic genomes. 

The M. natalensis genome was annotated using the Maker2 pipeline. Repetitive regions were soft-masked using RepeatMasker. A transcriptome assembly was used to annotate genes. Ab initio gene prediction was performed by SNAP, which was trained on the earlier annotation, and AUGUSTUS, which was run using human optimization. A detailed descrpition is given in [07_maker2_pipeline.txt](https://github.com/IgorBazov/GenAna_Paper_2/blob/master/code/07_maker2_pipeline.txt).

107 protein sequences were retrieved.

**2 Functional annotation**

**EggNOGmapper** is a tool for fast functional annotation of already predicted sequences (works both for genes and proteins) using precomputed eggNOG-based orthology entries. maNOG database was used.


_- What types of features are detected by the software? Which ones are more reliable_
_a priori?_
_- How many features of each kind are detected in your contigs? Do you detect the_
_same number of features than the authors? How do they differ?_
_- Why is more difficult to do the functional annotation in eukaryotic genomes?_
_- How many genes are annotated as ‘hypothetical protein’? Why is that so? How_
_would you tackle that problem?_
_- How can you evaluate the quality of the obtained functional annotation?_
_- How comparable are the results obtained from two different structural annotation_
_softwares?_