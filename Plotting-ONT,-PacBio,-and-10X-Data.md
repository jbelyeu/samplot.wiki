This page documents how images are different when created from non-Illumina sequencing data, specifically long reads from Pacific Biosciences or Oxford Nanopore Technology, and linked reads from the 10X Genomics platform.

The following images have these sequencing types (in order):
* Illumina
* PacBio (phased)
* ONT (phased)
* 10X

**Deletion 1:24804397-24807302** 

* **Illumina** shows marked drop in coverage at variant bar, with a large number of discordant pairs supporting variant. In **PacBio**, **ONT**, and **10X** HP:2 shows no evidence for variant, but HP:1 shows drop in coverage and split reads. HP:0 is undefined, with reads that could not be phased. Orange reads are long reads, dotted lines indicate split. Green reads are linked, may contain splits (connected with dotted line) or discordant pairs (solid line).
![](https://github.com/jbelyeu/samplot/blob/testing/test/data/test_imgs/DEL_1_24804397_24807302.png)

* **Illumina** shows marked increase in coverage at variant bar, with a large number of discordant pairs supporting variant. In **PacBio**, **ONT**, and **10X** all three HP tracks include increases in coverage with split read and/or PE evidence. Long-reads that support a duplication call are shown in red and arc back as many times as the read includes the duplicated region. 
![](https://github.com/jbelyeu/samplot/blob/testing/test/data/test_imgs/DUP_4_99813786_99817098.png)

* **Illumina** shows marked increase in coverage at variant bar, with a large number of discordant pairs supporting variant. In **PacBio**, **ONT**, and **10X** HP:1 shows no evidence for variant, but HP:2 shows increase in coverage and split reads. 
![](https://github.com/jbelyeu/samplot/blob/testing/test/data/test_imgs/DUP_11_67974431_67975639.png)

* **Illumina** shows no change in coverage at variant bar, but with a large number of discordant pairs supporting variant. In **PacBio**, **ONT**, and **10X** HP:1 shows no evidence for variant, but HP:2 shows increase in coverage and split reads. 
![](https://github.com/jbelyeu/samplot/blob/testing/test/data/test_imgs/INV_12_12544867_12546613.png)
