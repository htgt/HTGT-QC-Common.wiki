This software attempts to identify damage caused to a allele by a crispr or group of crisprs targeted to a specific location.
This is done by running sequencing primers across the region targeted by the crisprs and analysing the reads produced.

**Note** It works best when looking at reads from only one allele, which is the case in the majority of the analysis we do where the matching region on the other allele will have been replaced with some non genomic dna (cassette).

# Analysis Stages
The basic steps taken by the software:

1. Align reads to genome, produce SAM file.
1. Convert SAM to BAM files.
1. Filter reads.
1. Run mpileup, produce pileup and BCF files.
1. Parse pileup file, generate data to display to users.
1. Call variants, produce VCF file.
1. Filter variants in VCF to target region.
1. Process VCF file.
1. Run Ensembl Variant Effect Predictor against VCF file.

The main module that carries out these steps is [HTGT::QC::Util::CrisprDamageVEP](https://github.com/htgt/HTGT-QC-Common/blob/master/lib/HTGT/QC/Util/CrisprDamageVEP.pm).

Required the following inputs to run analysis:
* Forward and/or reverse reads, in form of [Bio::Seq](https://metacpan.org/pod/Bio::Seq) objects.
* Target Information:
    * Species ( currently Human or Mouse )
    * Target chromosome
    * Target start and end genomic coordinates.

## Align Reads
* Align each forward and/or reverse read against the target region of the reference genome using blat.
* Output is a PSLX file.
* PSLX file is converted to a SAM file containing only the highest scoring alignment for the forward and reverse read.
* User can optionally send in the SAM file as a attribute if they have already aligned reads.

NB: BWA mem was originally used for the alignment but it was unable to align over long deletions. We switched to using blat in May 2016. The module that performs the alignment is [LIMS2::Model::Util::CrisprESQC](https://github.com/htgt/LIMS2-WebApp/blob/master/lib/LIMS2/Model/Util/CrisprESQC.pm).

## Convert SAM to BAM
* Convert SAM file to sorted BAM file
    * This is the required input to mpileup
* Run `samtools sort` to sort output.
* Pipe output into `samtools view` to convert into BAM file.
    * Also filter out any secondary alignments using bit flags.


## Filter Reads
* Remove reads that do not overlap the target region.
* First index the BAM file with `samtools index`.
* Filter out alignments using `samtools view`.
* Exit if we have no reads overlapping target region.

## Run mpileup
* Run `samtools mpileup` on the sorted & filtered BAM file.
* Run twice to produce both mpileup and BCF files.

## Parse pileup
* Process the pileup file, this is done using [HTGT::QC::Util::DrawPileupAlignment](https://github.com/htgt/HTGT-QC-Common/blob/master/lib/HTGT/QC/Util/DrawPileupAlignment.pm).
* Following information is generated from this process:
    * Read alignment strings to show to user.
    * Genome start and end coordinates for reference sequence string.
    * Hash of insertion sequences keyed on insert position ( relative to ref string, not genome ).

## Call Variants
* Call variants using `bcftools call` to produce a VCF file.
    * use pval threshold of 1 `-p 1` which forces it to accept all variants ( we only have 1 or 2 reads so we need to do this )
    * use `-c` option to use original calling method

## Filter Variants
* Filter the variants in the VCF file so only variants in the target region are stored.
* Convert VCF to a BCF file using the `bcftools view` command.
* Index the BCF file using `bcftools index`
* Produce filtered VCF file with `bcftools view` command with `-r` option to specify a target region.

## Process VCF File
* We 'merge' the variants in the filtered VCF file into one giant variant...
    * This is a bodge, we only do this so we can produce reference and mutant protein sequence files from VEP.
    * It's not ideal, need to find a better way to create protein sequence files.
    * Done using [HTGT::QC::Util::MergeVariantsVCF](https://github.com/htgt/HTGT-QC-Common/blob/master/lib/HTGT/QC/Util/MergeVariantsVCF.pm).
* We also attempt to make a overall call of the variant type to aid in human analysis of results.
    * Make calls like `wild_type`, `frameshift` or `in-frame`.
* Can only do this when variant is supported by 2 reads.
* Use the MergeVariantsVCF object to get the parsed variants details from the vcf file.

## Run Ensembl VEP
* Run the Ensembl variant_effect_predictor.pl script against our filtered merged VCF file.
    * I don't like running it against the merged VCF file because we are only doing this to produce the protein sequence file.
    * Ideally we would have another method to generate sequence files and use the normal VCF file.
* Some of the options we use:
    * `--symbol`: Output gene symbol
    * `--per_gene`: Output the most severe consequence per gene
    * `--canonical`: Mark if transcript is canonical
    * `--cache` & `--dir_cache`: Point to the cached data for VEP to speed things up
* We run VEP with a custom plugin to generate the protein sequence files for the canonical transcript [HTGT::QC::VEPPlugin::MutantProteinSeqs](https://github.com/htgt/HTGT-QC-Common/blob/master/lib/HTGT/QC/VEPPlugin/MutantProteinSeqs.pm).
    * 2 files generated, one with the reference protien sequence and one with the mutated one.

# Usage
The software can be used independently of LIMS2.

## Cmd Line
* Driver script [crispr_damage_analysis.pl](https://github.com/htgt/HTGT-QC-Common/blob/master/bin/crispr_damage_analysis.pl).
* Usage instructions for script: `crispr_damage_analysis.pl --man`
* Has option to work with fasta files, SAM files or SCF files.
    * Example below is for a SAM file.

```
crispr_damage_analysis.pl --dir HUEPD0032_1_H03 --species Human --sam-file HUEPD0032_1_H03.sam --target-start 67616830 --target-end 67616901 --target-chr 16 --target-strand 1
```

## LIMS2 - Crispr ES QC
* The Crispr ES QC system in LIMS2 uses the above modules to analyse crispr damage on plates in LIMS2.
    * This is misnamed, it can be run on any plate with linked crisprs, not just ES cells, for example crispr off target analysis is done on CRISPR plates.
* The [LIMS2::Model::Util::CrisprESQC](https://github.com/htgt/LIMS2-WebApp/blob/devel/lib/LIMS2/Model/Util/CrisprESQC.pm) module gathers all the required data for each well on the plate and runs it through CrisprDamageVEP analysis.
    * The crispr(s) in each well defines the target region.
    * The sequencing project for each plate provides the reads to analyse.
* All of the reads on the sequencing project are aligned at one time to speed up the analysis.
    * The resulting SAM file is split up by wells.
* The interface to submit this type of QC job is at [http://www.sanger.ac.uk/htgt/lims2/user/crisprqc/submit_qc_run](http://www.sanger.ac.uk/htgt/lims2/user/crisprqc/submit_qc_run).

### Crispr Off Target QC
* Done via Crispr ES QC system: This system is misnamed, it can be run on any plate with linked crisprs, not just ES cells, for example this qc is done on CRISPR plates.
* You need to create a new CRISPR plate, each well will be one of the off target crisprs you want to analyse.
* The layout of this plate will depend on how the lab has layed out the sequencing plate for this analysis.
    * You need to match the crisprs in each well to this sequencing plate.
* Once you have the CRISPR plate and the sequencing plate has been analysed you can run it through the Crispr ES QC system as normal.

# Heterozygous Reads
* You may get mixed reads, with calls from both alleles, presumably with damage on one allele and wildtype sequence on the other.
* In these cases we try and deduce the sequence on the damaged allele, but it does not work well and is prone to throwing errors.
* A SCF file with known heterozygous reads must be passed to the script, e.g.:

```
crispr_damage_analysis.pl --het-scf-file Pup_#3_F1_population_10_Geno_Crbi_R1.scf --target-start 139236822 --target-end 139237728 --target-chr 1 --target-strand -1 --species Mouse
```
