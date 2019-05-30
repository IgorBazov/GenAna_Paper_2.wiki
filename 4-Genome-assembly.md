Processed reads were assembled using **S**hort **O**ligonucleotide **A**nalysis **P**ackage (**SOAPdenovo**) and a k-mer size of 49.

The assembly was improved by filling gaps using the **GapCloser** module (SOAPdenovo).

Statistics summary:

|       | N      | N50      | N90      | Size w/gaps          | Size w/o gaps        | Mean size         |   Longest_Seq       |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Scaffold  | 41 783 | 1 725 |  147            |     2 0781 976       | 9 577 622 |  497 | 90 796 |
| Contig  | 59 989| 159 | 106 | 10 419 185  | 10 419 185 | 173 | 8437 |

Number_of_contigs_in_scaffolds: **26 187**

Number_of_contigs_not_in_scaffolds(Singleton): **33 802**

Average_number_of_contigs_per_scaffold: **3.3**
   
_What do measures like N50, N90, etc. mean? How can they help you evaluate the_
_quality of your assembly?_

N50 is a sequence length of the shortest contig at 50% of the total genome length, given a set of contigs. The N90 is the length for which the collection of all contigs of that length or longer contains at least 90% of the sum of the lengths of all contigs. Both statistics defines assembly quality in terms of contiguity with higher numbers indicating lower levels of fragmentation (_https://en.wikipedia.org/wiki/N50,_L50,_and_related_statistics_).

_Which measure is the best to summarize the quality of_
_the assembly (N50, number of ORFs, completeness, total size, longest contig ...)_

N50 is often used as a standard metric to evaluate an assembly, however, N50 is not a measure of correctness. Comparing the output from different assemblers is recommended (_Dominguez Del Angel V, Hjerde E, Sterck L, et al. F1000Res. 2018;7:ELIXIR-148. Published 2018 Feb 5. doi:10.12688/f1000research.13598.1_). I guess all measures are useful for assessment in a sense, taken in account the aim of the study. For example, if the aim is to investigate protein coding genes, then the assembly with the highest percentage of complete genes could be more useful.

_How does your assembly compare with the reference assembly? What can have_
_caused the differences?_

![fqc](https://raw.githubusercontent.com/IgorBazov/GenAna_Paper_2/master/images/soap_sel3_wgs_GapCloser.png)

**Figure 3.** Scatterplot comparing the SOAPdenovo-GapCloser assembly with the reference assebmly sel3_NW_015504249.fna.

_Why do you think your assembly is better/worse than the public one?_

From this comparison it is obvious that my assembly is fragmented, has gaps and inversions. It is therefore of a worse quality and I will continue with NW_015504249 for further analyses.

