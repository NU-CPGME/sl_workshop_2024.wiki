**July / August, 2024**

**Developed by:**  
*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  

---

# Long-Read Viral alignment, variant calling, consensus generation, and typing
Using long-read nanopore sequenncing we will assemble a SARS-CoV-2 sample, generate a variant report, and a consensus. We will then check our consensus and the one generated with Illumina to asign the clade and lineage of the virus.



## Command line minimap2, samtools, and iVar analysis.

We will practice a command line assembly and analysis. We will use minimap2 (https://github.com/lh3/minimap2) that is one of the best options for long-read assemblies. Minimap2 will generate a sam file that we will process similar to yesterday's with samtools to generate a sorted and indexed bam file.


We activate the environment:

``` Shell
micromamba deactivate

micromamba activate nanopore
```

And run the pipeline

``` Shell
cd ~/sl_workshop_2024/demo_data/nanopore_reads

minimap2 \
  -ax map-ont \
  ~/sl_workshop_2024/demo_data/reference/nCoV-2019.reference.fasta \
  COV07735.nanopore.fastq.gz > COV07735.nanopore.sam

samtools view -bS -F 4 COV07735.nanopore.sam > COV07735.nanopore.bam

samtools sort -o COV07735.nanopore_sorted.bam COV07735.nanopore.bam

samtools index COV07735.nanopore_sorted.bam
```

## Trimming and variant calling (check q value!) with iVar

Activate the `alignment` environment

``` Shell
micromamba deactivate

micromamba activate alignment
```

Trim primers

``` Shell
ivar trim \
	-q 0 \
	-i COV07735.nanopore_sorted.bam \
	-b ~/sl_workshop_2024/demo_data/reference/nCoV-2019.ivar.bed \
	-p COV07735.trimmed
samtools sort -o COV07735.trimmed_sorted.bam COV07735.trimmed.bam

samtools index COV07735.trimmed_sorted.bam
```

Generate pileup file

``` Shell
samtools mpileup \
	-aa \
	-A \
	-d 0 \
	-Q 0 \
	--reference ~/sl_workshop_2024/Downloads/demo_data/reference/nCoV-2019.reference.fasta \
	COV07735.trimmed_sorted.bam \
	> COV07735.pileup.txt
```

Call variants based on pileup output

``` Shell
ivar variants \
	-p COV07735.variants \
	-t 0.03 \
	< COV07735.pileup.txt
```

## Generate a consenus sequence

``` Shell
ivar consensus \
	-m 10 \
	-q 0 \
	-t 0 \
	-p COV07735.consensus \
	< COV07735.pileup.txt
```


## Clade assignment with Nextclade

We will now use **Nextclade** to assign the clade and the quality of our consensus.

1. Go to [https://clades.nextstrain.org/](https://clades.nextstrain.org/)

    <img width="500" src="images/Nextclade_1.png">

2. Select the SARS-CoV-2 reference
  
    <img width="500" src="images/Nextclade_2.png">
  
3. Load our COV07735.consensus.fa and analyze  

    <img width="500" src="images/Nextclade_3.png">

## Exercise:

Let's discuss the results check the tree and repeat with our the SAR_CoV_2 consensus sequence from Illumina reads we generated earlier.

## Explore Nextstrain

We will check Nextrain web to see the possible analyses we can perform that will be covered tomorrow in **Phylogenetics**

* Go to [https://nextstrain.org/](https://nextstrain.org/)

---

### [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.