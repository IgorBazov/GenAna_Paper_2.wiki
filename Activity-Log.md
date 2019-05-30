**Apr 4 - 2019 / Lab 1**

Organizing folders, creating softlinks for WGS, RNA-seq, ChIP-seq data.

**Apr 5 - 2019 / Lab 2**

Reads Quality Control using _FastQC_.

Reads preprocessing for RNA-seq using _Trimmomatic_. Comparing reads quality before/after prespocessing.

**Apr 10 - 2019 / Lab 3**

DNA assembly using _SOAPdenovo_.

Multiple failed attempts with Configuration file.

**Apr 12 - 2019 / Lab 4**

DNA assembly using _SOAPdenovo_.

Success with -127mer and modified Configuration file (different asm_flags depending on libraries size). Next time try w/o "rd_len_cutoff = 100" and compare.

**Apr 22 - 2019 / home**

DNA assembly using _SOAPdenovo_.

Modified Configuration file w/o "rd_len_cutoff = 100".

Submitted batch job 8589627.

SOAPdenovo-127mer all -s /home/igobazov/IB_paper_2/wgs_sel3/wgs_assembly_2/sdn2_script.sh -K 49 -R -o /home/igobazov/IB_paper_2/wgs_sel3/wgs_assembly_2/

error - "no LIB in config file"

**Apr 24 - 2019 / Lab 5**

2nd try for DNA assembly using _SOAPdenovo_ w/o "rd_len_cutoff = 100".

Assembly is stored in wgs_assembly_2.
Started comparing 1st assembly against published scaff3.fasta using MUMmmer.

**Apr 25 - 2019 / Lab 6**

Compared 1st assembly against published scaff3.fasta using MUMmmer.

Error - "could not parse the file".

**May 2 - 2019 / Lab 7**

Continue with MUMmmer. Use Quast or another scaffold file for comparison.

Use MUMmer online.

A picture is produced, but need to use GapCloser first.

**May 7 - 2019 / Lab 8**

Proper organization of folders.

Started GapCloser but because it takes too long have to re-run from batch script.

**May 10 - 2019 / home**

Started GapCloser from batch script  using wgs_assembly (1st assembly).

Submitted batch job 8726069.

**May 11 - 2019 / home**

Transcriptome assembly with Trinity.

Paired reads - 
Submitted batch job 8730936.

Single reads - 
Submitted batch job 8730948.

**May 13 - 2019 / Lab 9**

Finished with GapCloser and NUCmer/MUMmer. A figure of scaffold quality is produced.

Finished Transcriptome assembly with Trinity (paired and single reads).

**May 16 - 2019 / Lab 10**

Genome annotation with Maker2 using combined files Trinity (paired and single reads).
Finished two rounds with SNAP gene predictor.

**May 17 - 2019 / Lab 11**

Finished genome annotation with Maker2 with SNAP and Augustus gene predictors.
Functional annotation with EggNOGmapper.

**May 23 - 2019 / Lab 12**

Mapping both paired and single reads using Bowtie and TopHat.
Three biological replicates pooled, tissue and developmental stages divided (6 runs total).

Counting reads using HTSeq.

**May 24 - 2019 / Lab 13**

Differential expression using DESeq2.
Making images for report.