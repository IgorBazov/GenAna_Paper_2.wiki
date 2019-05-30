**_FastQC** analysis of WGS data._
The plot background is color-coded to identify good (green), acceptable (yellow), and bad (red) quality scores. Generally, WGS data are good, with quality scores box plots located in the green area of the plot (Phred 28-40).
Exception is sel3_SRR5819797.trim_1U has somewhat lower quality in the positions 1-3 of the read.
**Per sequence GC content:** sometimes has two additional sub-peaks.
**Kmer Content:** one or several kmers are overrepresented.

**_Trimmomatic** on RNA-seq data._
Two FASTQ files (R1-paired and R2-paired) contain one read from each pair where both have survived filtering.
Additionally, two FASTQ files (R1-unpaired and R2-unpaired) contain reads where one of the pair failed the filtering steps.
- How many reads have been discarded after trimming?

sel3_SRR1719266.1: 19828 discarded in sel3_SRR1719266.1FP and 167803 in sel3_SRR1719266.1FU. In total 178065 of 182848 (97.4%) are retained.

sel3_SRR1719266.2: 19828 discarded in sel3_SRR1719266.2FP and 180610 in sel3_SRR1719266.2FU. In total 165258 of 182848 (90.4%) are retained.

![fqc](https://raw.githubusercontent.com/IgorBazov/GenAna_Paper_2/master/images/fqc_rna_raw.png)
**Figure 1.** Per base quality graph before trimming for raw RNA-seq data (sel3_SRR1719266.2.fastq.gz)

![fqc](https://raw.githubusercontent.com/IgorBazov/GenAna_Paper_2/master/images/fqc_rna_trim.png)
**Figure 2.** Per base quality graph after trimming for RNA-seq data (sel3_SRR1719266.2FP.fastq.gz)

- How is the quality of your data after trimming?

Quite good, except for warnings from Sequence Duplication Levels, Kmer Content.
U-files look a bit worse in Per base sequence quality, Per tile sequence quality, Per base sequence content.

- What do the LEADING, TRAILING and SLIDINGWINDOW options do?

LEADING: Cut bases off the start of a read, if below a threshold quality.
TRAILING: Cut bases off the end of a read, if below a threshold quality.
SLIDINGWINDOW: Perform a sliding window trimming, cutting once the average quality within the window falls below a threshold.

Used settings, HEADCROP:15 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36



