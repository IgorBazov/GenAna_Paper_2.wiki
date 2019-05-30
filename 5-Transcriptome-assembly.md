**Trinity** assembles transcript sequences from Illumina RNA-Seq data (paired and single reads).

'Trinity.fasta' output file contains transcripts grouped into clusters based on shared sequence content.
Such a transcript cluster is very loosely referred to as a 'gene'. This information is encoded in the Trinity fasta accession. An example Fasta entry for the 1st transcript is:

>TRINITY_DN66_c0_g1_i4 len=234 path=[0:0-110 1:111-150 7:151-166 9:167-167 10:168-174 11:175-233]
CTGTCTTGTTCCTGTTTTTAATGGAAATGGTTTTAGTTTTTGCCCATTGAGTATGATGTTGGCTGTAGGTCTGTGATATTTGGCCTTTATTATGTTGAGGTATGATCCCTCCATTC                                 CCACTTTGCTGCGAGTTTTTATCAAAAATAGGTGCTGGATTTTGTTGAATGCTTTTTCTACATCTATTGATACGATCATGTGACTTTGGTCTTCCAGTTTGTTTATGTGATGTACC                                 AC

The accession encodes the Trinity 'gene' and 'isoform' information. In this example, the accession 'TRINITY_DN66_c0_g1_i4' indicates Trinity read cluster 'TRINITY_DN66_c0', gene 'g1', and isoform 'i4'.

The Path information stored in the header ("path=[0:0-110 1:111-150 7:151-166 9:167-167 10:168-174 11:175-233]") indicates the path traversed in the Trinity compacted de Bruijn graph to construct that transcript. Thus, node '0' corresponds to sequence range 0-110 of the transcript, and so on (Source: https://github.com/trinityrnaseq/trinityrnaseq/wiki).

_- What information can you get from the plots and reports given by the assembler (if_
_you get any)?_

_- What intermediate steps generate informative output about the assembly?_

_- How many contigs do you expect? How many do you obtain?_

12 521

_- What is the difference between a ‘contig’ and a ‘unitig’?_

A contig consists of a set of reads, a layout that includes all the reads and leaves no gaps, a multiple sequence alignment of the reads, and a consensus sequence. A unitig is a high-confidence contig. Maximal unitigs should contain either unique sequence up to repeat boundaries, with less than a read-length of repeat on each end, or nearly the full extent of a genomic repeat.

_- What is the difference between a ‘contig’ and a ‘scaffold’?_

Scaffolds consist of overlapping contigs separated by gaps of known length.

_- What are the kmers? What kmer(s) should you use? What are the problems and_
_benefits of choosing a small kmer? And a big kmer?_

_- Some assemblers can include a read-correction step before doing the assembly._
_What is this step doing?_

_- How different do different assemblers perform for the same data?_

_- Can you see any other letter appart from AGTC in your assembly? If so, what are_
_those?_