Framework for generating Primers using [Primer3](http://primer3.sourceforge.net/).

The main module is [HTGT::QC::Util::GeneratePrimersAttempts](https://github.com/htgt/HTGT-QC-Common/blob/master/lib/HTGT/QC/Util/GeneratePrimersAttempts.pm) which in turn uses [HTGT::QC::Util::GeneratePrimers](https://github.com/htgt/HTGT-QC-Common/blob/master/lib/HTGT/QC/Util/GeneratePrimers.pm).

# HTGT::QC::Util::GeneratePrimerAttempts
This is a wrapper around HTGT::QC::Util::GeneratePrimers, and the point of entry for using this sofware.
If initial generation of primers fails this module will automatically try again to generate the primers by expanding the search region.
The module is well documented so you can read through the code for more detailed explanations.

## Inputs
* You need to define a target region you want to generate primers around:
    * Species
    * Chromosome
    * Strand
    * Start / End Genomic Coordinates
* You then need to define the regions where five prime and three prime primers should be located:
    * **five_prime_region_size** Size of region we search for five prime primer.
    * **three_prime_region_size** Size of region we search for three prime primer.
    * **five_prime_region_offset** Distance from target we search for five prime primer.
    * **three_prime_region_offset** Distance from target we search for three prime primer.

### Genomic Specificity Checks
* **repeat_mask_class** by default we mask all sequence ensembl considers to be a repeat region, specify which classes of repeats to mask with this attribute.
* **no_repeat_masking** Turn off repeat masking.
* **check_genomic_specificity** Perform genomic specificity checks on primers ( default on ).

### Primer3 Parameters
* **forward_primer** only pick forward primer, otherwise we pick both foward and reverse by default.
* **primer3_task** Task Primer3 users to generate primers, default `pick_pcr_primers`.
* **excluded_regions** / **included_regions**
    * optional array of genomic coordinates for regions of interest.
    * sequence_included_region: Tells Primer3 which regions to pick primers in.
    * sequence_excluded_region: Tells Primer3 which regions to avoid picking primers in.
    * Each element of list is a hashref in the form: `{ start => 111, end => 222 }`
* **additional_primer3_params** any additional optional parameters not specified in primer3 config file
    * passed directly to Primer3 Util module
* **primer_product_size_range** set acceptable size range for product of 2 primers.
    * Set custom primer product size ranges, normally we can work it out.
    * Should be left blank unless you have strict requirements for the product size, may not work with retry attempts
* **product_size_avoid** primer product size you want to avoid
* **product_size_avoid_offset** offset around product_size_avoid ( default 30 )
    * e.g. if we specify product_size_avoid = 100 then we avoid product sizes from 70 - 130 by default
* **exclude_from_product_length** Use this attribute if you want the max product to be <n> bases shorter than this
    * By default the maximum product length is: length of target + five prime region + three prime region

### Retry Primer Generation
Options controlling how we attempt to expand search region for primers when we fail to find any initially.
* **retry_attempts** Max number of attempts we expand search region to try and find primers ( default 4 )
* **primer_search_region_expand** How many bases we expand the search region each try ( default 500 )
* **max_five_prime_region_size** / **max_three_prime_region_size** Max size of each region.

## Configuration Files
* Many of the above parameters can be set via YAML config file.
    * There files are found in: `/nfs/team87/farm3_lims2_vms/conf/primers`
    * There are 'project' specific files there e.g. crispr_sequencing_primers or design_genotyping_primers
    * There files also point to project specific Primer3 config files ( see next point )
* Primer3 Configuration Files
    * Different types of targets have different parameters used when searching for Primers ( e.g. primer size or primer melting temp ).
    * This configuration information is stored in files which are passed directly to Primer3

# HTGT::QC::Utils::GeneratePrimers
Generate the primer pairs for a specified target.

1. Run Primer3 against the target sequence with custom parameters.
1. Parse the results from Primer3
    * Parse out required data from the Bio::Tools::Primer3Redux::Primer objects.
    * Work out genomic coordinates
    * Return sequence in correct orientation
1. Optionally run BWA aln against all potential primers
    * Filter out primers that do not meet the genomic specificity criteria.
1. Return the 'best' pair of primers.

## Inputs
* Bio::Seq object with the target sequence
* Coordinates of sequence in Bio::Seq object
* Primer3 parameters
* optional genomic specificifty check options

## Generating Primers
* We use [Primer3](http://primer3.sourceforge.net/) to find primers.
* Use the [DesignCreate::Util::Primer3](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Util/Primer3.pm) module as a wrapper around Primer3.

## Genomic Specificity Checks
* Certain types of primers ( e.g. PCR primers ) need to be unique within the genome to work efficiently.
* We filter out primers which have multiple genomic hits for this reason.
* We use [BWA aln](http://bio-bwa.sourceforge.net/bwa.shtml) to carry out these checks.
* The [DesignCreate::Util::BWA](https://github.com/htgt/Design-Creation/blob/devel/lib/DesignCreate/Util/BWA.pm) module is used as a wrapper around BWA.

# Usage
* The software is mostly used via LIMS2 ( e.g. [Primer-Redesign](https://github.com/htgt/LIMS2-Utils/wiki/Primer-Redesign] ) or WGE ( e.g. [Crispr-Off-Target-Primers](https://github.com/htgt/WGE/wiki/Crispr-Off-Target-Primers) ).
* We can run in on its own through the [generate_primers_attempts.pl)](https://github.com/htgt/HTGT-QC-Common/blob/master/bin/generate_primers_attempts.pl) script.
    * This script is not used much as at all, but you canuse it to test out primer generation.
    * Read the pod for usage instruction

```
generate_primers_attempts.pl --man
```
