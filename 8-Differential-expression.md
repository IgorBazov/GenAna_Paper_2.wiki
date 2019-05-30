Gene expression levels between forelimb and hindlimb were compared to identify genes that might underlie the bat wing development.

**HTSeq** was used for counting reads by developmental stage (_https://htseq.readthedocs.io/en/release_0.11.1/_) and **DESeq2** Bioconductor package for differential expression analysis based on the negative binomial distribution (_https://bioconductor.org/packages/release/bioc/html/DESeq2.html_).

R script for DESeq2 is available [here](https://github.com/IgorBazov/GenAna_Paper_2/blob/master/code/htseqscr.R).

TopHat output is a BAM file which is a the binary version of a SAM file, a tab-delimited text file that contains sequence alignment data.

For 85% of genes expression levels above 0 were detected in tissue and dev. stages under study.

Differential expression was found for three genes exceeding p adj value < 0.05. All these genes were expressed at lower level in forelimb compared to hinflimb.

![fqc](https://raw.githubusercontent.com/IgorBazov/GenAna_Paper_2/master/images/f1_noscale.jpg)

**Figure 4.** Scatterplot of the log2 fold expression changes in the forelimb compared to hindlimb versus the mean of normalized counts. Genes with significantly different expression are highlighted red (adjusted p-value less than 0.05).

Differentially expressed genes

| Gene | log2 fold |	p adj |
|-------|-----------|----------|
|_Pitx1_|	-6.1|	0.0004|	
|augustus_gene.15.0 |	-5.5	|0.003|	
|snap_gene.13.7|	-3.3|	0.007|


![fqc](https://raw.githubusercontent.com/IgorBazov/GenAna_Paper_2/master/images/f2_hm_20_50.png)

**Figure 5**. Gene-wise and tissue/stage-wise hierarchical clustering heatmap of 30 selected genes incl. three differentially expressed genes.

The _Pitx1_ gene is most significantly downregulated in the forelimb and is replicated as compared to the original paper: 
_…the genes differentially expressed in forelimb and hindlimb involved in DNA binding and transcriptional regulation included Hoxd10, Hoxd11, Meis2, **Pitx1**, Tbx4 and Tbx5 …_ (_Eckalbar et al., Nat Genet 2016_).

This a reasonable biological finding because PITX1 protein that plays a critical role in development of the lower limbs. The PITX1 protein is found primarily in the developing legs and feet. The protein acts as a sequence-specific TF to regulate the activity of genes to direct the shape and structure of tissues in the lower limbs, including the bones, muscles, and tendons) (_https://ghr.nlm.nih.gov/gene/PITX1_).

It is however obvious from the **Figure 5** that gene expression differences are not present at CS17 stage, which is most morphologically distinct stage. The PCA analysis confirms this observation. As seen from **Figure 6** , CS17 is not different between fore- and hindlimb. This could be explained by different subset of genes used in this analysis in opposite to 3 000 genes used in the original paper (see Figure 2a).

![fqc](https://raw.githubusercontent.com/IgorBazov/GenAna_Paper_2/master/images/f_pca.png)

**Figure 6**. PCA plot using 87 expressed genes. PC1 is tissue dependent and PC2 is stage dependent. FL - forelimb, HL - hindlimb; CS15, CS16 and CS17 are developmental stages.

---------------------------------------------------------------------------------
As a conclusion, this course has given an great experience of real-life sequencing project.
However, due to unforeseen complications and time constrains, not all planned analyses were completed. Such, epigenetics part was completely missed (ChIP-seq).

Combinig biological replicates precluded the estimation of variance between biological samples.

It was difficult to explain different results obtained by PCA plot by authors of original paper.