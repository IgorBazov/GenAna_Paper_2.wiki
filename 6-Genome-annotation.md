**1 Structural annotation**

**Maker2** is structural annotation pipeline, designed for both eukaryotic and
prokaryotic genomes. 

The _M. natalensis_ genome was annotated using the Maker2 pipeline. Repetitive regions were soft-masked using RepeatMasker. A transcriptome assembly was used to annotate genes. Ab initio gene prediction was performed by SNAP, which was trained on the earlier annotation, and AUGUSTUS, which was run using human optimization. A detailed descrpition is given in [07_maker2_pipeline.txt](https://github.com/IgorBazov/GenAna_Paper_2/blob/master/code/07_maker2_pipeline.txt).

Maker2 output (selected files):

*.gff contains all annotations and evidence alignments in GFF3 format.

*.transcripts.fasta contains the transcript sequences.

*.proteins.fasta contains the protein sequences.

107 protein sequences were retrieved.

**2 Functional annotation**

**EggNOGmapper** is a tool for fast functional annotation of already predicted sequences (works both for genes and proteins) using precomputed eggNOG-based orthology entries. Mammalian (maNOG) database was used. Annotation file is available [here](https://github.com/IgorBazov/GenAna_Paper_2/blob/master/code/NW_015504249%252E1.maker.proteins.fasta.emapper.annotations).

_- What types of features are detected by the software? Which ones are more reliable_
_a priori?_

Detected features: snap_masked-processed-mRNAs, maker-snap-gene-mRNA, maker-augustus-gene-mRNA and augustus_masked-processed-gene-mRNAs. Features detected by several gene predictors and probably processed genes should be more reliable.

_- How many features of each kind are detected in your contigs? Do you detect the_
_same number of features than the authors? How do they differ?_

Hard to say because we used only a part of scaffold. Given average gene density of 1 gene per 160 kb for human, finding 107 proteins per 3 437 111 bp, or 1 per 32 kb is 5-fold more than expected.

_- Why is more difficult to do the functional annotation in eukaryotic genomes?_

Due to more complex structure of eukaryotic genomes with exon-intron structure and alternative splicing, which contain also not only protein-coding genes, but also pseudogenes and long non-coding RNAs (lncRNAs).

_- How many genes are annotated as ‘hypothetical protein’? Why is that so? How_
_would you tackle that problem?_

55% (58 of 107) proteins are annotated as hypothetical proteins. There was not enough evidence to identify these proteins. There are several methods, incl. based protein-protein interactions, comparative genomics, on 3D structures, clustering approaches and genome context methods that could help to annotate such proteins (revieved in _Sivashankari, S., & Shanmughavel, P. (2006). Functional annotation of hypothetical proteins–A review. Bioinformation, 1(8), 335._).

_- How can you evaluate the quality of the obtained functional annotation?_

Based on E-value and number of times a gene was detected by different predictors.