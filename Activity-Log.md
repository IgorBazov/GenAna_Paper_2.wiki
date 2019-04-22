**Apr 4 - 2019 / Lab 1**
Organizing folders, creating softlinks for WGS, RNA-seq, ChIP-seq data.

**Apr 5 - 2019 / Lab 2**
Reads Quality Control using _FastQC_.
Reads preprocessing for RNA-seq using _Trimmomatic_. Comparing reads quality before/after prespocessing.

**Apr 10 - 2019 / Lab 3**
DNA assembly using _SOAPdenovo_. Multiple failed attempts with Configuration file.

**Apr 12 - 2019 / Lab 4**
DNA assembly using _SOAPdenovo_. Success with -127mer and modified Configuration file (different asm_flags depending on libraries size). Next time try w/o "rd_len_cutoff = 100" and compare.

**Apr 12 - 2019 / home**
DNA assembly using _SOAPdenovo_. Modified Configuration file w/o "rd_len_cutoff = 100".

Submitted batch job 8589415.

SOAPdenovo-127mer all -s /home/igobazov/IB_paper_2/wgs_sel3/wgs_assembly_2/sdn2_script.sh -K 49 -R -o /home/igobazov/IB_paper_2/wgs_sel3/wgs_assembly_2/