This script can be used for demultiplexing and PCR-duplicate-filtering of the RAD-Seq data obtained according to the protocol in Schweyen H, Rozenberg A, Leese F (2014) [Detection and removal of PCR duplicates in population genomic ddRAD studies by addition of a degenerate base region (DBR) in sequencing adapters](http://www.biolbull.org/content/227/2/146.long). *Biol Bull* **227**(2):146-160. If you use the program and/or protocol — don't forget to cite us!

Table of contents
-----------------

- [Library construct](#library-construct)
- [Detection of PCR duplicates](#detection-of-pcr-duplicates)
- [Mandatory arguments](#mandatory-arguments)
- [Optional arguments](#optional-arguments)
- [Barcode files](#barcode-files)
- [Output](#output)

Library construct
-----------------

The procedures and the idea are described in detail in [the paper](http://www.biolbull.org/content/227/2/146.long). The resulting left (first) reads are of the following general form:

    barcode-Ins-insert

where:

* `barcode` is the inline barcode;
* `Ins` are 0-3 bases added to avoid sequencer laser blinding
* `insert` is the 5' end (from the rare cutter) of the restriction fragment

The right (second) reads look like this:

    Ins-DBR-insert

* `Ins` — as above
* `DBR` is the a Degenerate Base Region (also called INTRO) used to differentiate PCR duplicates
* `insert` is the 3' end (from the frequent cutter) of the restriction fragment

If the above constructs are recognized by the script it outputs only sequences for the `insert` making them suitable for direct processing with an assembly program (e.g. [stacks](http://creskolab.uoregon.edu/stacks/)).

Each read pair has in addition an _index_ which is read as a separate index read. preprocess_ddradtags accepts input files which are already processed by Casava which normally carries out the first step of demultiplexing: separating the reads based on their index read.

Detection of PCR duplicates
---------------------------

To remove PCR duplicates the scripts defines what can be in the first approximation called "loci". The logic is: if two reads belong to the same individual, same "locus" and bear identical (or too similar) DBRs they are assumed to be likely duplicates and only one of them is retained for the output.

"Loci" are defined based on the first three blocks of **-m** bases. If we take the default of 10 bases in one block, the script will extract for each read the first, second and third block of 10 bases and compare them to already collected "loci" for this individual. Any two out of the three such blocks are required to be identical (`---++++++`, `+++------`, `+++---+++` or `+++++++++`) for that read to be assigned to a particular locus. If no matches are found, the program initiates a new one with three blocks found in the read.

With this strategy the script is able to tolerate sequencing errors between copies of the same templates. Nevertheless, this approach should not be considered as a genuine assembly. It works in a single pass and utilizes hashes, which means two things: it is very quick, but is not guarantied to bring real locus assignments in each case.

Mandatory arguments
-------------------

| Arg | Briefy        | Description                                                                                                                                                                                        | Example                                                |
|-----|---------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| **-l** | Left fq-file  | Left (first) reads for the paired-end library: it must be in fastq format and may optionally be gzipped                                                                                            | myRADlib_index10_1.fq.gz |
| **-r** | Right fq-file | Same as above, but for the second reads in pairs                                                                                                                                                   | myRADlib_index10_2.fq.gz |
| **-b** | Barcode file  | A file describing which barcodes belong to which individuals (see [below](#barcode-files))                                                                                                                            | my_barcodes.txt                                        |
| **-i** | DBR sequence  | Sequence of the Degenerate Base Region, which is used for PCR duplicate detection. The standard [IUPAC codes](http://www.bioinformatics.org/sms/iupac.html) are expected to denote variable positions | NNNNNHMMGG                                             |

Optional arguments
------------------

| Arg        | Briefly                       | Description                                                                                                                                                                                                                        | Accepted values | Default |
|------------|-------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------|----|
| **-m**     | Matching length               | Block size used when detecting reads belonging to the same locus. [See above](#detection-of-pcr-duplicates). | Integer                 | 10 |
| **-x**     | Mismatches in DBR             | Number of mismatches allowed when searching for DBR in a read                                                                                                                                                                      | Integer                 | 1  |
| **-y**     | Allowed mismatches in barcode | Number of mismatches allowed when searching for barcodes                                                                                                                                                                           | Integer                 | 1  | |                                                                                                                                                                                                                                    |                         |    |
| **-t**     | Tolerated barcode shift       | If the barcode is shifted due to a sequencing error, it will be searched for within this number of positions                                                                                                                       | Integer                 | 1  |
| **-lt**    | Left trim length              | Trim left (first) reads to this length in bp                                                                                                                                                                                       | Integer                 | 90 |
| **-rt**    | Left trim length              | Trim right (first) reads to this length in bp                                                                                                                                                                                      | Integer                 | 90 |
| **-lrest** | Left restriction site         | Check for incomplete restriction for the left restrictase                                                                                                                                                                          | [ATGC]+                 | no |
| **-rrest** | Right restriction site        | Check for incomplete restriction for the right restrictase                                                                                                                                                                         | [ATGC]+                 | no |
| **-gz**    | gzip output files             |                                                                                                                                                                                                                               | [y\|n]                       | y |

Barcode files
-------------

One barcode file corresponds to a single index (see [above](#library-construct)). It must be organized as follows:

        6
        GATCAGGAC 1 0 Spec1
        GGCTACC   1 1 Spec2
        GTTTCG    1 2 Spec6

The first line denotes the number of the bases in the barcode itself. Each one of the following rows corresponds to one individual and has the following four columns separated by whitespace characters:

* in-line P5 barcode sequence + Ins (bases added to avoid laser blinding — see [above](#library-construct));
* a flag indicating whether (1) or not (0) this individual was tagged with the DBR;
* number of P7 Ins (again, see [the scheme above](#library-construct)),
* and finally, the name of the specimen (don't use special symbols outside of the set `[a-zA-Z_0-9\-]` when naming your individuals).

Output
------

The script outputs a number of fastq files named according to the specimen names with appended suffixes (plus .gz extension if output compression was requested). For example: my_specimen.l.**wbi**.gz and my_specimen.r.**wbi**.gz

File suffixes used for read pairs without problems:

| Prefix  | Mnemonics                                | Scope             | Description                                                                                                   |
|---------|------------------------------------------|-------------------|---------------------------------------------------------------------------------------------------------------|
| **wbi** | **W**ith **b**arcode and **I**NTRO (DBR) | For each specimen | Demltiplexed reads without PCR duplicates                                                                     |
| **noi** | **No** **I**NTRO (DBR)                   | For each specimen | Demltiplexed reads, no duplicate detection was requested ([DBR-flag = 0](#barcode-files)) |

Problematic reads:

| Prefix  | Mnemonics                         | Scope                       |                                                                                                                                             |
|---------|-----------------------------------|-----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| **wob** | **W**ith**o**ut **b**arcode       | For the pair of input files | Reads without identifiable barcode (named by the names of two input files)                                                                                                         |
| **woi** | **W**ith**o**ut **I**NTRO (DBR)   | For each specimen           | Reads without identifiable DBR                                                                                                              |
| **lur** | **L**eft **u**nder-**r**estricted | For each specimen           | Reads contain cut-sites of the left restrictase (rare cutter) ([-lrest](#optional-arguments))                           |
| **rur** | **R**ight **u**nder-**r**estricted | For each specimen           | Reads contain cut-sites of the right restrictase (frequent cutter) ([-rrest](#optional-arguments))                      |
| **abb** | Too **abb**reviated               | For each specimen           | Reads shorter than the specified [-lt](#optional-arguments) or [-rt](#optional-arguments), respectively |

The script itself outputs read counts for the the above mentioned files to STDOUT, along with numbers of all reads, unique reads and "loci" (as difined by the -m parameter) per individual.

How equal the concrete DBR sequences are distributed can be controlled with the aid of the single output file suffixed **int**. It contains individual DBR sequences encountered in the library and their counts.