# Advanced SNPs to GWAS to candidate genes Tutorials
## Introduction

SNP Data Tools implement solutions for easy identification of candidate genes for traits of interest in cultivated rice.

A long-standing issue in rice molecular genetics/breeding is the failure of trait-linked molecular markers and genes to work across rice varieties, due to the deep population structure and genome variation between different rice varietal groups.

The set of tools, rice-specific sequences and annotation information [originally published in [Rice Galaxy](https://doi.org/10.1093/gigascience/giz156) and now updated], enables the inspection of genes/markers/QTLs across representative rice varietal groups, to aid in the design of markers and identification of alleles across rice varieties.

## Tools implemented

The SNP data tools are now accessible at [CropGalaxy](http://cropgalaxy.excellenceinbreeding.org/). _This tutorial assumes that the participant already knows how to use the GALAXY bioinformatics platform._
<br/>

There are 8 tools and 4 rice genomes (indica [IR64](https://doi.org/10.1038/s41597-020-0438-2), aus [N22](https://doi.org/10.1038/s41588-018-0040-0), tropical japonica [Azucena](https://doi.org/10.1038/s41597-020-0438-2), temperate japonica [Nipponbare](https://doi.org/10.1186/1939-8433-6-4); all with mRNA predictions but gene annotation only for Nipponbare) installed in this tool section.
<br/>

Nipponbare annotations came from the efforts of [RGAP7](http://rice.plantbiology.msu.edu/), [Mapman](https://mapman.gabipd.org/mapmanstore), [OGRO](http://qtaro.abr.affrc.go.jp/ogro/tables), and [QTARO](http://qtaro.abr.affrc.go.jp/qtab/tables).
<br/>
<br/>

<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/01_main_page.png" width="750">
<br/>
<br/>

***

## Tutorial exercises
1. **Reverse genetics**  
I’m interested in a trait and I wish to have a list of candidate genes to go after (preferably in a closely related variety).  
2. **Forward genetics**  
I have a QTL from a biparental cross, mapped using markers from the reference (Nipponbare) genome, how does the QTL *"look"* like in another genome that’s closely related to my material?  
3. **Enriched/over-represented biological theme(s)** from a selected list of genes  
I have a list of genes from a small QTL (or from a gene expression study) and I wish to know more of the biology behind this gene list.  

<br/>
<br/>

***

### 1. Reverse genetics - : from a trait to a list of candidate genes across genomes  
The objectives of this exercise are to (1) find a set of candidate genes that are associated with a particular function or trait of interest in a well-annotated reference genome (in rice, Nipponbare), and (2) find corresponding candidate genes (putative orthologues) in another rice genome that is of lower quality of annotation (in this exercise, N22) via sequence alignment.
<br/>

Let's find a list of candidate genes for the *flowering* trait in the N22 genome.  

Steps and tools to use  
<br/>

1. **Find-gene-by-terms** : directly type in the search term *flowering*, searching the **Nipponbare cDNA RGAP7 annotation**.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen01_findgenebyterms.png" width="750">
<br/>
<br/>

Inspect the output, this should be a table of genes that have the search term in their respective annotations (usually the last column of the output table).  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen01_findgenebyterms_out.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen_1-1_findgene_NB_flowering.txt)
<br/>

2. **Get-subseq** : select the output of the previous step, and the gene ID **column 6**, select **Use a built-in gene database**,then *O. sativa* Nipponbare cDNA annotation.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen02_getsubseq.png" width="750">
<br/>
<br/>

The expected output would be 23 cDNA FASTA sequences for the Nipponbare genes from step 1.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen02_getsubseq_out.png" width="400">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen_1-2_getsubseq_NB_flowering.fasta)
<br/>

3. **Find-seq** : This is essentially a sequence alignment (using the software [blat](https://genome.cshlp.org/content/12/4/656)) of the Nipponbare genes to your target genome (N22). Use a **built-in gene database**, select reference database *O. sativa* N22 mRNA as the target.  
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen03_findseq.png" width="750">
<br/>
<br/>

Expected output would be the alignment (in [PSL](https://genome.ucsc.edu/FAQ/FAQformat.html#format2) format) of the 23 genes from Nipponbare to N22 mRNA.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen03_findseq_out.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen_1-3_findseq_blat_NB-N22_flowering.txt)
<br/>

4. Post process to improve the alignment results and reduce the number of candidates from N22. This is usually done by (1) increasing the cutoff % alignment length, (2) reducing the number of mismatches allowed, and (3) reducing the number of gaps allowed in the alignment.
<br/>

**Blat-align-filter** – though optional, this increases alignment stringency. In the example below, the parameters used are at least 90% aligned length, maximum 10 mismatches, max of 3 gaps in the query or target sequences, For this step, use the output from the **Find-seq** step.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen04a_blatalnfilt.png" width="750">
<br/>
<br/>
**We need to do some table edits using Galaxy tools.**
<br/>

**Text Manipulation -> Remove beginning** (1st 5 lines), use the output of the **Blat-align-filter** if you filtered, OR the output from **Find-seq** step if you did not filter.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen04b_textman_remove.png" width="750">
<br/>
<br/>

Expected output:  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen04_output.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen_1-4_findseq_blat_NB-N22_flowering_filter_remove.txt)
<br/>

5. **Get-subseq**: As in step 2, this will extract the N22 gene (mRNA) sequences from the alignment.
Use the output from the **Text Manipulation -> Remove beginning**, use gene ID **column 14**, select **built-in gene database** *O. sativa* N22 mRNA for this.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen05_getsubseq.png" width="750">
<br/>
<br/>

Expected output: 8 mRNA sequences for N22 genes that aligns with the 23 Nipponbare candidates.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/revgen05_output.png" width="400">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/revgen_1-5_getsubseq_mRNA_N22.fasta)
<br/>
**You now have a list of N22-specific candidate orthologues for the flowering trait, and their respective sequences that could be further studied experimentally using functional genomic approaches and gene expression analyses.**
<br/>
<br/>
:information_source:**ON YOUR OWN, repeat the exercise, by changing your trait of interest to search, and using another variety genome to search for orthologues.**
<br/>
***

### 2. Forward genetics: From QTLs to candidate genes across genomes  
In this section, we will use published QTL mapping data from Yadav et al 2019, https://doi.org/10.1038/s41598-019-50880-z)  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen_yadav_page.png" width="400"><br/>
<br/>
<br/>

QTLs were identified in from a biparental cross where the donor parent is of variety group aus (Yadav et al. QTL map and table 5 below). However, the markers used were anchored to the temperate japonica Nipponbare genome. The QTL map from the publication shows the location of the regions in the Nipponbare chromosomes.
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/advanced_snp_gwas_cg_tutorial/blob/7bd97fa155e535832793d1850126c547e46534e2/41598_2019_50880_Fig3_qtlMap.png" width="750" >
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen_yadav_tab5.png" width="600" >
<br/>
<br/>
From Table 5 of the publication, there are 2 QTLS we can use for the tutorial, with nucleotide base positions anchored to the Nipponbare genome:  

    * GY_SS (grain yield under severe stress) qDTY11.2  : Chr11:25462601-26923782  
    * DTF_SS (days to flower under severe stress) qDTF2.2 : Chr2:22001414-22831782  
In the following example, **qDTF2.2** was chosen for analysis. We will "lift" the coordinates of the QTL from Nipponbare to N22 genome (LIFT-OVER) using the tool **Liftover_via_SNP**.  We are fairly confident of the liftover results due to generally good collinearity across the genomes of different rice accessions/cultivars/varieties.
<br/>
<br/>
**:information_source: YOU CAN REPEAT THE ENTIRE EXERCISE USING THE OTHER QTL, qDTY11.2**
<br/>
1. **Liftover_via_SNP**: from Nipponbare to N22 variety (aus), which more related to the donor variety than Nipponbare (temp japonica). 
Select Nipponbare as the **source genome**.  
Type in the coordinates of the QTL: **chromosome (from the source genome), left SNP position (start) and right SNP position (end) coordinates** in the tool's form EXACTLY as it appears above (especially the Chromosome name!).  
Select N22 as the **target genome**.  
Leave the other settings to default for now. **HINT**: *you can tweak these parameters if your lift-over is failing.*  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen01_liftover.png" width="750">
<br/>
<br/>

After execution, there are 2 outputs: *Liftover region in...* , and *query sequence from ...*. Examine the alignment result **Liftover region in...** and select the most realistic alignment:  
    * same chromosome and spans a comparable region size (take note of the **Q** and **T** columns of the alignment!)  
    * fairly high match  
<br/>

Pre-filtering the alignment result shows multiple hits on the probable location of the lift-over coordinates...  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen01_liftover_prefilter.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/fwgen_2-1_liftover_qdtf22_NB-N22_raw.txt)
<br/>

You need to use **Blat_alignment_filter** OR **Filter and Sort -> Filter** (target chromosome in column 14 should be **the same** as the source genome's chromosome) In this example, a  **Blat_alignment_filter** of at least 90% works best.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen01_liftover_filtaln.png" width="750">
<br/>
<br/>

Post-filtering result after 90% match filter...  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen01_blatalnfilt_postfilter.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/fwgen_2-1-1_liftover_qdtf22_NB-N22_fil90pct.txt)
<br/>

Copy the lower bound of Left (column 16) and and upper of the Right alignment (col 17, **IN LIGHT BLUE RECTANGLES**), from the filtered alignment output above (**Chr02:22947842-23769036**). This is now the lifted-over coordinates of the QTL in the target genome.  
<br/>
<br/>

:warning:  **BEWARE THAT LIFT-OVER DOESN'T WORK ALL THE TIME DUE TO SEQUENCE VARIATIONS ACROSS GENOMES, AND POSSIBLE ASSEMBLY ERRORS!**
<br/>
<br/>

2. **Get genes by region(s)/IDs** : To extract the genes in the QTL from N22 mRNA; use the lower & upper bound of the lift-over results.  
Again, in the prior example **qDTF2.2**, this is **Chr02:22947842-23769036** .  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen02_getgenesrgn.png" width="750">
<br/>
<br/>

Expected output: the list of **149 genes (mRNA)** in the liftover QTL  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen02_getgenesrgn_output.png" width="350">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/fwgen_2-2_getgenes_N22_fil90pct.txt)
<br/>

:information_source:  As an exercise, you can check qDTF2.2 in Nipponbare using **Get-genes-by-region(s)-IDs**, plugging in the original Nipponbare coordinates (Chr2:22001414-22831782), and find that there are **137 genes/167 mRNAs** in this region.  
<br/>


3. **Get-subseq** : from N22 mRNA  
Select column 5 of previous output, use N22 mRNA database  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen03_getsubseq.png" width="750">
<br/>
<br/>

EXPECTED OUTPUT. We now have the sequences of **149 genes (mRNA)** within the lifted-over QTL in N22!  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen03_getsubseq_out.png" width="350">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/fwgen_2-3_getsubseq_N22.fasta)
<br/>

:information_source: **The next steps are OPTIONAL in real-world analysis. Usually, you would annotate these sequences against NCBI databases or other sources. For this tutorial, to quickly know more about the putative functions of these N22 genes, we will use the Nipponbare annotation as information source, through a sequence alignment exercise!**  
<br/>
<br/>

4. **Find-seq**: using Nipponbare cDNA database, in order to annotate the N22 mRNA hits.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen04_findseq.png" width="750">
<br/>
<br/>

Upon inspection of the alignment output, you may find gene duplicates and genome rearrangements if you look at the chromosome location of the Nipponbare genes, which may be different from the original location in N22 genome.  
<br/>

EXPECTED OUTPUT  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen04_findseq_out.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/fwgen_2-4_findseq_N22-NB_aln.txt)
<br/>

5. **Blat_alignment_filter** (at least 90% match)  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen05_blatalnfilt.png" width="750">
<br/>
<br/>

You expect a stringent hits list of N22 mRNA and their annotation, based on existing Nipponbare genome annotation.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen05_blatalnfilt_output.png" width="750">
<br/>
<br/>

6. Post-process results: For the next steps, we need to edit the table output for the next steps using the toolset **Text Manipulation**   

**Cut** (c14)  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen06_txmancut.png" width="750">
<br/>
<br/>

**Remove beginning** (1st 5 lines)  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen06_rembegin.png" width="750">
<br/>
<br/>

EXPECTED INTERIM OUTPUT  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen06_rembegin_out.png" width="150">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/fwgen_2-5_6_findseq_N22-NB_aln_post_processed.txt)
<br/>

7. **Find-gene-by-terms**: use the output from post-processing steps 5 - 6 as input, then select **Use a list of terms/phrases from the history**. After execution,  this gives a unique list of Nipponbare-anchored genes (the associated ones with your N22 genes), and annotation  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen07_findgeneterm.png" width="750">
<br/>
<br/>

EXPECTED RESULTS: The unique gene ID list (in context of Nipponbare) below...  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/fwgen07_findgeneterm_out.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/fwgen_2-7_findgene_N22-NB_aln_post_processed.txt)
<br/>

***

### 3. Enrichment/over-representation analysis: from a list of candidate genes to biological hypotheses  
<br/>
This is the most common analysis step done after obtaining a list of candidate genes, in order to further narrow down the list of candidates for further characterization. It essentially answers the question: Is a particular gene (and its annotated function) found in my candidate gene list rare or commonly occuring in the genome? 
<br/>
1. Enrichment analysis (Nipponbare genome-based)  
Using as input a subset list of Nipponbare genes, and a ranking column (e.g. expression value, -logPvalue, your ranking), we can find biological themes that are over-represented (enriched) in this list.  
We use the QTL gene list from the previous exercise (**qDTF2.2** , 149 genes), from the previous exercise steps **2.4 - 2.7** (the optional steps).  
<br/>

Steps:  
1. Post process **Find-gene-by-terms** result from previous analysis. See previous figure...  
<br/>

a. **Text Manipulation -> Cut** (c5)  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea01_txman_cut.png" width="750">
<br/>
<br/>

b. **Text Manipulation -> Add column** (Add this value: **1**, iterate: **Yes**)  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea01_txman_addcol.png" width="750">
<br/>
<br/>

The prepared input file ready for enrichment analysis should look like this...  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_input.png" width="150">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/fwgen_3_a-b_findgene_N22-NB_aln_post_proc_fgsea2_format.txt)
<br/>

2. **fgsea 2** : find enriched processes/pathways/QTLs for the gene list using (1) GO annotation , (2) MAPMAN pathways, (3) OGRO , (4) QTARO.  
Select the processed file as input for **fgsea 2**, and for File has header?, choose **NO**, then execute.  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_menu.png" width="750">
<br/>
<br/>

:information_source:  You can save time on repeating the analyis for different annotations by just running the job again.  
<br/>
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_histpane.png"  width="250">
<br/>
<br/>

The expected outputs for this analysis are the following:  
<br/>
<br/>
GO  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_GO.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/ea_fgsea2_GO.txt)
<br/>

Mapman  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_mapman.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/ea_fgsea2_mapman.txt)
<br/>

OGRO  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_ogro.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/ea_fgsea2_OGRO.txt)
<br/>

QTARO  
<br/>
<img src="https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/blob/master/ea_fgsea_qtaro.png" width="750">
<br/>
[OUTPUT:right-click to save as or open in new tab](https://github.com/Southern-Cross-Plant-Science/BCC2020-galaxy-snp-tools-tutorial/raw/master/ea_fgsea2_QTARO.txt)
<br/>

**You now have a narrower list of candidate genes based on over-representation analysis.**
<br/>

***
:smiley:
:smiley:
