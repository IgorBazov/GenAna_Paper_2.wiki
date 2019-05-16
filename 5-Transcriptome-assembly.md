**Trinity** assembles transcript sequences from Illumina RNA-Seq data (paired and single reads).

'Trinity.fasta' output file contains transcripts grouped into clusters based on shared sequence content.
Such a transcript cluster is very loosely referred to as a 'gene'. This information is encoded in the Trinity fasta accession. An example Fasta entry for the 1st transcript is:

> >TRINITY_DN66_c0_g1_i4 len=234 path=[0:0-110 1:111-150 7:151-166 9:167-167 10:168-174 11:175-233]
CTGTCTTGTTCCTGTTTTTAATGGAAATGGTTTTAGTTTTTGCCCATTGAGTATGATGTTGGCTGTAGGTCTGTGATATTTGGCCTTTATTATGTTGAGGTATGATCCCTCCATTC                                 CCACTTTGCTGCGAGTTTTTATCAAAAATAGGTGCTGGATTTTGTTGAATGCTTTTTCTACATCTATTGATACGATCATGTGACTTTGGTCTTCCAGTTTGTTTATGTGATGTACC                                 AC

The accession encodes the Trinity 'gene' and 'isoform' information. In this example, the accession 'TRINITY_DN66_c0_g1_i4' indicates Trinity read cluster 'TRINITY_DN66_c0', gene 'g1', and isoform 'i4'.

The Path information stored in the header ("path=[0:0-110 1:111-150 7:151-166 9:167-167 10:168-174 11:175-233]") indicates the path traversed in the Trinity compacted de Bruijn graph to construct that transcript. Thus, node '0' corresponds to sequence range 0-110 of the transcript, and so on (Source: https://github.com/trinityrnaseq/trinityrnaseq/wiki).