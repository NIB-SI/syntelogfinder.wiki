To run the pipeline these three files are required:


  * parameter file (params.json)
  * genome fasta of phased reference (chromosome names like this: >chr[]01_1, >chr[]01_2 Where the _suffix is the haplotype )
  * gff with CDS corresponding to the reference (same chromosome names!)


The parms.json should look like this

{
    "reference_fasta": "genome.fa",
    "reference_gff": "annotation.gff",
    "ploidy": 3,
    "outdir": "output_path"
}


The gff file should look like [this](https://agat.readthedocs.io/en/latest/gff_to_gtf.html#the-gff-file-to-convert) with the following features:

    gene
    mRNA
    exon
    CDS

*Note:* It is very important that the syntelogous genes on the homologous chromosomes have the correct length. It is common that the UTR annotation is not very good and therefore the same gene has different lengths on the haplotypes (which we need to correct if this is not true). Two approaches of how to overcome this:
* use the CDS as "exons" (in the gff file replace exon with CDS for protein coding genes)
* use liftoff to map the same reference annotation to your haplotypes
