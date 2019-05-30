**TopHat **is a fast splice junction mapper for RNA-Seq reads. It aligns RNA-Seq reads to mammalian-sized genomes using the ultra high-throughput short read aligner Bowtie, and then analyzes the mapping results to identify splice junctions between exons (_https://ccb.jhu.edu/software/tophat/index.shtml_).

Reads info:

| Run	| dev_stage |	isolate |	tissue	|
|-------|-----------|----------|---------|
|SRR1719013|	CS15|	FLMN12_13|	Embryonic Forelimbs|	
|SRR1719014|	CS15	|FLMN12_16|	Embryonic Forelimbs|	
|SRR1719015|	CS15|	FLMN12_58|	Embryonic Forelimbs|	
|SRR1719204|	CS16|	FLMN12_21|	Embryonic Forelimbs|
|SRR1719206|	CS16|	FLMN12_43|	Embryonic Forelimbs|	
|SRR1719207|	CS16|	FLMN12_49|	Embryonic Forelimbs|	
|SRR1719208|	CS17|	FLMN12_33|	Embryonic Forelimbs|	
|SRR1719209|	CS17|	FLMN12_42|	Embryonic Forelimbs|	
|SRR1719211|	CS17|	FLMN12_45|	Embryonic Forelimbs|	
|SRR1719016|	CS15|	HLMN12_13|	Embryonic Hindlimbs|	
|SRR1719017|	CS15|	HLMN12_16|	Embryonic Hindlimbs|	
|SRR1719018|	CS15|	HLMN12_58|	Embryonic Hindlimbs|	
|SRR1719212|	CS16|	HLMN12_21|	Embryonic Hindlimbs|	
|SRR1719214|	CS16|	HLMN12_43|	Embryonic Hindlimbs|	
|SRR1719242|	CS16|	HLMN12_49|	Embryonic Hindlimbs|	
|SRR1719213|	CS17|	HLMN12_33|	Embryonic Hindlimbs|	
|SRR1719241|	CS17|	HLMN12_42|	Embryonic Hindlimbs|	
|SRR1719266|	CS17|	HLMN12_45|	Embryonic Hindlimbs|	

Both paired and single reads were used.

_- What percentage of your reads map back to your contigs? Why do you think that_
_is?_

**cs15 fore**

Reads:
          Input     :   1572992
           Mapped   :    801066 (50.9% of input)
            of these:      9250 ( 1.2%) have multiple alignments (0 have >20)
50.9% overall read mapping rate.

**cs15 hind**

Reads:
          Input     :   1794183
           Mapped   :    776096 (43.3% of input)
            of these:     11677 ( 1.5%) have multiple alignments (0 have >20)
43.3% overall read mapping rate.

**cs16 fore**

Reads:
          Input     :   2208209
           Mapped   :   1203977 (54.5% of input)
            of these:     13479 ( 1.1%) have multiple alignments (0 have >20)
54.5% overall read mapping rate.

**cs16 hind**

Reads:
          Input     :   1974749
           Mapped   :    935202 (47.4% of input)
            of these:     13380 ( 1.4%) have multiple alignments (0 have >20)
47.4% overall read mapping rate.

**cs17 fore**

Reads:
          Input     :   1482840
           Mapped   :    802846 (54.1% of input)
            of these:      7884 ( 1.0%) have multiple alignments (0 have >20)
54.1% overall read mapping rate.

**cs17 hind**

Reads:
          Input     :   1352643
           Mapped   :    664096 (49.1% of input)
            of these:      9484 ( 1.4%) have multiple alignments (0 have >20)
49.1% overall read mapping rate.

Output _accepted_hits.bam_ (a list of read alignments) was used for further analysis.

///

_- What potential issues can cause mRNA reads not to map properly to gene in the_
_chromosome? Do you expect this to differ between prokaryotic and eukaryotic_
_projects?_

_- What percentage of reads map to genes?_

_- How many reads do not map to genes? What does that mean? How does that_
_relate to the type of sequencing data you are mapping?_

_- What do you interpret from your reads coverage differences across the genome?_

_- Do you see big differences between replicates?_

Unfortunately, biological replicates were pooled.