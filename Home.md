Welcome to the Feasibility-analysis-of-RNA-sequencing-for-mutation-discovery-as-compared-to-WES wiki!

# **Introduction**

As part of my internship i undertook this project titled; "**Feasibility Analysis of RNA-Sequencing Data for Mutation Discovery Compared to Whole Exome Sequencing**"
The goal of this study was to assess whether RNA-Seq, a powerful tool for capturing gene expression data, could serve as an effective alternative or complement to Whole Exome Sequencing (WES) in discovering genetic mutations.

The study aimed to determine the feasibility of using RNA-Seq for mutation discovery, particularly in comparison to the more established WES. This involved comparing the sensitivity of both methods in detecting known mutations and evaluating their respective advantages and limitations.

While WES is widely used for identifying mutations in protein-coding regions, it may miss important variants outside these areas. RNA-Seq, which sequences the transcriptome, offers a broader view by capturing both coding and non-coding RNA. This could potentially reveal mutations that WES might overlook.

# **Methodology**
The project involved a detailed comparison between RNA-Seq and WES, focusing on their ability to detect known mutations. By analyzing the concordance between the two methods, the study sought to evaluate the potential of RNA-Seq as a comprehensive approach for mutation discovery.

## WES Data Processing

* Quality Control: Perform initial quality check using FastQC.
* Trimming: Remove adapters and low-quality bases with Trim Galore.
* Alignment: Align reads to the reference genome using BWA MEM.
* Sorting and Indexing: Sort and index the aligned reads with Samtools.
* Duplicate Marking: Identify and mark duplicate reads using Picard.
* Recalibration: Recalibrate base quality scores with GATK.
* Variant Calling: Call genetic variants using GATK Haplotype Caller.
* Variant Filtering: Filter variants based on quality criteria with GATK Variant Filtration.
* Annotation: Annotate detected variants using ANNOVAR.

## RNA-Seq Data Processing

* Quality Control: Perform initial quality check using FastQC.
* Trimming: Remove adapters and low-quality bases with Trim Galore.
* Alignment: Align reads to the reference genome using HISAT2.
* Sorting and Indexing: Sort and index the aligned reads with Samtools.
* Read Groups: Add read groups with GATK.
* Duplicate Marking: Identify and mark duplicate reads using Picard.
* Split NCigarReads: Handle split reads with non-canonical CIGAR operations using GATK.
* Recalibration: Recalibrate base quality scores with GATK.
* Variant Calling: Call genetic variants using GATK Haplotype Caller.
* Variant Filtering: Filter variants based on quality criteria with GATK Variant Filtration.
* Annotation: Annotate detected variants using ANNOVAR.

## Comparison
* Comparison between RNAseq and WES: Using bcftools isec
* Comparison between RNAseq and 1000 genomes: Using bcftools isec
* Comparison between WES and 1000 genomes: Using bcftools isec