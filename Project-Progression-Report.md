# Project Progression Report
### Introduction and Summary
In this project, the goal was to recreate the results of the article _Transcriptomic and epigenomic characterization of the developing bat wing_ (Eckalbar et al.). This was done using provided data and analysing it using bioinformatic tools. All methods and softwares were run using UPPMAX if nothing else is said. 

## Preprocessing and Raw Data Quality Control
### Data retrieval
The first thing that was done was to retrieve all data required for the analysis. The data required was stored beforehand on an external root system and would require a lot of storage if stored locally. Therefore, soft links were set up locally which made it possible to use the data without downloading it locally. There were four different scaffolds that could be chosen by the course participants: _sel1_, _sel2_, _sel3_, and _sel4_. I choose to work with _sel4_ and hence only created soft links for that data set. There were three types of data within the set which was supposed to be downloaded. Those were WGS data (whole genome sequencing), Raw RNA sequence data and pre-trimmed RNA sequence data. The soft links were set up using `ln -s`. One example from linking the wgs data is displayed below, but the other data types were downloaded in a similar way to the `../01_quality_control`-directory. 

`ln -s /proj/g2021012/2_Eckalbar_2016/sel4/wgs_data/* /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/wgs_data`

### RNA Trimming
The data used had been produced using Illumina sequencing methods. In the process, Illumina adapters are added to the sequences and these needed to be removed before progressing further. This was done using the _Trimmomatic_ software. Note that pre-trimmed data had been retrieved in the previous step, this meant that only a part of the data needed to be trimmed this time. A script was produced for the trimming which required the two modules to be loaded, `bioinfo-tools` and `trimmomatic`. The script then needed two _cores_ allocated on UPPMAX. Then the script was run, executing the following lines of code. 

`cd /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/rna_raw_trimmed_data`

`java -jar /sw/apps/bioinfo/trimmomatic/0.36/rackham/trimmomatic-0.36.jar PE /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/rna_raw/sel4_SRR1719266.1.fastq.gz /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/rna_raw/sel4_SRR1719266.2.fastq.gz sel4_SRR1719266.trimm_1P.fastq.gz sel4_SRR1719266.trimm_1U.fastq.gz sel4_SRR1719266.trimm_2P.fastq.gz sel4_SRR1719266.trimm_2U.fastq.gz ILLUMINACLIP:/sw/apps/bioinfo/trimmomatic/0.36/rackham/adapters/TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:17 MINLEN:36`

The two files `sel4_SRR1719266.1.fastq.gz` and `sel4_SRR1719266.2.fastq.gz` are both paired-end reads, which means that four output files were required to be specified. `ILLUMINACLIP` specifies what types of adapters that the software is sopposed to identify and remove while `LEADING` and `TRAINLING` specifies a threshold quality below which it cuts of bases at the start or end of a sequence respecively. `SLIDINGWINDOW` preforms a sliding window trimming which cuts when the average quality within the specified window falls below a specific threshold. `MINLEN` specifies th minimum length required for a read to be valid. The read is removed if it falls below the specified threshold.

### Quality Control
The trimmed sequences were put through a quality control using the software _FastQC_. both the WGS and the RNA files were assessed using this software. Due to the low requirement of computonal power for this control, only one _core_ was allocated for each quality control. Two modules were loaded, these were `bioinfo-tools` and `FastQC`. The quality control command was then executed by inputing the directory of the source files (WGS or RNA) and where the output files wil be placed (using the flag `-o`). An example of the command used to assess the wgs-files is seen below. 

`fastqc -o /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/wgs_data_quality_control_results /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/wgs_data/*`

This produced individual result reports for each read, which would be quite hard to analyze since for example the WGS data consists of 24 sequence files. However, by running a _MultiQC_-report a summarized report could be produced. This was done by first loading the module using `module load MultiQC` and then in the directory contating the results from _FastQC_ typing `multiqc .`. This identifies
bioinformatic reports in the directory and summarizes the result as one output file. 

#### Raw-RNA data results
<img src="https://user-images.githubusercontent.com/82031461/119259183-5d1fff80-bbcd-11eb-9198-6fa73457c9b9.png" alt="Per Base Sequence Quality" width="800" height="600">

_Figure 1: Shows the per base sequence quality for one of the RNA reads._

<img src="https://user-images.githubusercontent.com/82031461/119259292-d7508400-bbcd-11eb-83b1-94221baaaf37.png" witdh="800" height="600">

_Figure 2: Shows the per sequence quality scores for one of the RNA reads._

<img src="https://user-images.githubusercontent.com/82031461/119259384-5e9df780-bbce-11eb-8dfc-dbdedd031c74.png" alt="Per Base Sequence Content" width="800" height="600">

_Figure 3: Shows the per bese sequence content of one of the RNA reads._

<img src="https://user-images.githubusercontent.com/82031461/119259575-34990500-bbcf-11eb-87b6-6e4dbf08221b.png" alt="Sequence Duplication Levels" width="800" height="600">

_Figure 4: Shows the sequence duplication level for one of the RNA reads. The plot for the second RNA read looked similar._

As can be seen in the latter figures (figure 3 and 4) there were some results which the software found problematic. In figure 3 there were some deviations in the beginning of the reads. The source of this is for me unknown, however it could be due to some bias within the software. In any case it should not have caused any major problems for using the data further.In figure 4, we observe the amount of sequence that would remain if tidentified duplicated sequences in the data were to be removed. The origin of this error is unknown to me but as before this could also be the result of some bias. 

<img src="https://user-images.githubusercontent.com/82031461/119259886-96a63a00-bbd0-11eb-8a86-6961c6d82310.png" alt="Adapter Content" width="800" height="600">

_Figure 5: Shows the adapter content in the RNA read. According to the diagram it seems like the trimming sucessfully removed the adapters._

#### Conlusion regarding the quality of the RNA-data
The results from FastQC suggested that the adapters had been properly removed (figure 5) and that the quality of the reads was in general good. Therefore, the clonclusion that I reached was that the data was good enough to include in furteher studies, even though there were some tendencies of issues.

#### WGS data results
As described above, there were in total 24 sequences to be analyzed here, hence MultiQC was used to get an overview of the results. This is presented below. 
<img src="https://user-images.githubusercontent.com/82031461/119260296-88591d80-bbd2-11eb-93f1-d757c44001c7.png" width="960" height="620">

_Figure 6: Shows a summary of the per sequence GC content over all wgs sequences provided._

<img src="https://user-images.githubusercontent.com/82031461/119260792-b0e21700-bbd4-11eb-8a34-ecb991de10bb.png" width="960" height="620">

_Figure 7: Shows a summary of the FastQC reports for WGS data._ 

#### Conlusion regarding the quality of the WGS-data

The summary presented in Figure 7 shows that the data is in generall good. There are a lot of warnings regarding the GC-content and some warnings regarding Sequence duplications. Overall however, the sequences seemed good and fully functionable for further analysis 

## Genome Assembly
With the data prepared and the quality of it ensured, he next step in the procedure was to preform a genome assembly using the data provided. For this, a softwares called _SOAPdenovo_ was used.

### WGS genome assembly

Three hours were allocated for the computation and 8 _cores_ were used. the module `soapdenovo` was loaded along with `bioinfo-tools` (as per usual) and the following script command was implemented. 

`/sw/apps/bioinfo/SOAPdenovo/2.04-r240/rackham/bin/SOAPdenovo-127mer all -s config_file -K 49 -R -o graph_prefix 1>ass.log 2>ass.er`

The command requires a _configuration file_, which is inputed using the flag `-s`. The flag `-K` indicates the chice of K-mer size. The number 49 was chosen due to recommendation. `-R` makes it so the algorithm tries to resolve tiny repeats in the sequence. By default. `-o` specifies prefix of the files that will be used in the output file names. `1` and `2` specifies log files.

### Quality Control
With the geonome assembly preformed it was time to assess the quality of it. For this, an online version of the software QUAST (Quality Assessment Tool for Genome Assemblies) was used, available at [http://cab.cc.spbu.ru/quast](http://cab.cc.spbu.ru/quast). This was possible due to relatively small size of the assembly (less than 100 Mb), the alternative would have been to use the QUAST software available in UPPMAX. The assembly was downloaded from UPPMAX and uploaded to the QUAST stoftware. This resulted in an html-file with statistics presented in figure 8. 

<img src="https://user-images.githubusercontent.com/82031461/119299693-b9cbfa80-bc5f-11eb-9c33-4d80960d3d25.png" alt="Genome Quality Control" width="800" height="600">

_Figure 8: Shows a summary from the QUAST quality control of the genome assembly. Worth noticing is that all statistics are based on contigs of size >= 500 bp, unless otherwise noted (e.g., "# contigs (>= 0 bp)" and "Total length (>= 0 bp)" include all contigs)._ 

The right column in figure 8 called _graph_prefix.scafSeq_broken_ was created in the process by the software. was not used for further analysis but seems to be a division category broken down based of the number of Ns in the sequence. The plot presents that the largest contig consists of 15 897 bp and that the total length of the assembly is 22 151 752 bp and 57 071 499 bp if considering contigs smaller than 500 bp. The N50 value 1189 states that contigs above this lentgh can be used to assemble 50 % of the entire assembly. The major takeaway from this is hence that there are a lot of smaller contigs and preferably the value would have been bigger. This results does affect the reliability of the assembly.

## Genome Alignment
In this part of the project, the previosly trimmed RNA sequences were aligned to the assembled genome. This was in order to create two types of files called **SAM** (Sequence Alignment Map) and **BAM** (compressed binary version of SAM) respective.

### Alignment
A software called STAR was used for the alignment. Two _cores_ were allocated for two hours each on UPPMAX and the modules `bioinfo-tools` along with `gcc star` were loaded. 

#### Genome Index
The first step was to create a genome index which would support aligning the RNA-data. Due to the results of the genome assembly being unreliable, a reference genome was used in this step. The following command was executed. 

`STAR --runThreadN 2 --runMode genomeGenerate --genomeDir /home/wieu5176/genome_analysis/genome-analysis-project/03_alignment/genome_index --genomeFastaFiles /home/wieu5176/genome_analysis/genome-analysis-project/03_alignment/sel4_NW_015503979.fna --genomeChrBinNbits 11 --genomeSAindexNbases 13`

`--runThreadN` specifies how many _cores_ to use, `--runMode` specifies what mode of STAR is to be run (here `genomeGenerate`), `--genomeDir` specifies in what directory the index files will be created, `--genomeFastaFiles` specifies in what directory the genome can be found. Finally, `--genomeChrBinNbits`and `--genomeSAindexNbases` are used to adjust runtime.

#### SAM files
In order to create SAM files, the following script was executed. 

`for i in /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/provided_trimmed_rna_data/1P_files/*`
`do`
`file=$i`
`fileSuffix=${file%%.trim*}`
`filePrefix2=${fileSuffix#*1P_files/}`
`echo filePrefix2`
`STAR --genomeDir /home/wieu5176/genome_analysis/genome-analysis-project/03_alignment/genome_index --runThreadN 2 --readFilesCommand gunzip -c --readFilesIn /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/provided_trimmed_rna_data/1P_files/$filePrefix2.trim_1P.fastq.gz /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/provided_trimmed_rna_data/2P_files/$filePrefix2.trim_2P.fastq.gz --outFileNamePrefix /home/wieu5176/genome_analysis/genome-analysis-project/03_alignment/star_alignment_outfile$filePrefix2`
`done`

The script implements a loop wich reads through the file pairs. The 1P and 2P files are kept in separate directories and a part of the file names in the 1P directory is used to identify the corresponing file in the 2P directory using the shared pattern in naming. `gunzip -c` is used to unzip the files before use. `--readFilesIn` is used to specify where the infiles are located and `--outFileNamePrefix` specifies the SAM format.


#### BAM files
The script used to create BAM files is quite similar to that of creating SAM files presented above with the only difference being a flag `--outSAMtype BAM SortedByCoordinate` which specifies that the output format is supposed to be BAM with RNA sorted by coordinates. The following script was executed. 

`for i in /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/provided_trimmed_rna_data/1P_files/*`
`do`
`file=$i`
`fileSuffix=${file%%.trim*}`
`filePrefix2=${fileSuffix#*1P_files/}`
`echo filePrefix2`
`STAR --genomeDir /home/wieu5176/genome_analysis/genome-analysis-project/03_alignment/genome_index --runThreadN 2 --readFilesCommand gunzip -c --readFilesIn /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/provided_trimmed_rna_data/1P_files/$filePrefix2.trim_1P.fastq.gz /home/wieu5176/genome_analysis/genome-analysis-project/01_quality_control/provided_trimmed_rna_data/2P_files/$filePrefix2.trim_2P.fastq.gz --outFileNamePrefix /home/wieu5176/genome_analysis/genome-analysis-project/03_alignment/star_alignment_outfile$filePrefix2 --outSAMtype BAM` `SortedByCoordinate`
`done`

## Genome Annotation
This part of the project was quite uniqe in that way that I was never able to complete this step on my own. This was due to extensive problems running the software _Braker_ which was supposed to be used for the annotation. Instead, a reference annotation was obtained in order to complete the project. I will in this part present the different measures used trying to get the software to run (other than minor tweaks to the code that did not lead to any progress). 

One of the first things tried was to retrieve a new key. In order to run Braker a module named _GeneMark_ needs to be loaded. GeneMark will only run if there is a valid key file in the home directory while running. One measure was hence to try and download a new a key in hope of it being valid and the previoslu obtained key to be out dated. However, although it could have been the cas it did not seem to be and the new key (downloaded form [http://exon.gatech.edu](http://exon.gatech.edu/GeneMark/license_download.cgi)) did not do any major changes to the script outcome. 

Another measure was to change the format of the BAM files. At first, the bamfiles was unsorted which after consulting with the teaching assistants seemed to be a problem. Hence, as described under **Genome Alignment**, the BAM format was specified as `BAM SortedByCoordinate`. However, this did not change the outcome either. The flag remained however as this seemed like a better way to produce the BAM-files and thus this step is implemented and presented under **Genome Alignment**. 

At this point, the quality of the assembly (presented above under **Genome Assembly**) was questioned. The reason was the number of small contigs which could have caused problem for the annotation. For this reason a reference genome came to be used instead of the produced assembly. This is refered to in the **Genome Alignment** part above since reference genomes came to be used instead while creating the genome index. 

As a last measure I will discuss here, different versions of GeneMark were ran since many of the problems identified seemed to be connected to GeneMark. This did also turn out unsuccessful however and the idea was hence abandoned. 

After extensive trials reaching over a couple of weeks (about 24 hours of scheduled session time) the decision to skip this part and move on with a reference genome was reached along with the teaching assistants. 

## Functional Annotation
With most of the data prepared, the next step was a functional annotation. Since the Genome Annotation did not function properly the first step was to retrieve the annotated file from the provided file library. This was done using the following command. 
Retrieving the reference Gff file and preparing it for the expression analysis was done using the following commands:

`cp /proj/g2021012/2_Eckalbar_2016/additional_data/GCF_001595765.1_Mnat.v1_genomic.gff.gz .` (While standing in the correct directory)

After unzipping of the retrieved file (using `gunzip -f`) the `grep` command was used to extract only the relevant information for scaffold 4 picked initially at the start of the project (sel4). 

`grep NW_015503979 GCF_001595765.1_Mnat.v1_genomic.gff > extracted_4.gff `

The functional annotation was preformed using a program called _eggNOG-Mapper_. However, this software does not accept the gff-format which made an intermediate software for format transformation necessary as it reads fasta formats, and the required fasta for this analysis is a protein sequence. A software called _GFFreads_ was used. for this purpose. For this software, 2 _cores_ were allocated for 2 hours each. The two modules `bioinfo-tools` and `cufflinks` were loaded and the following script was executed. 

`gffread -w gffread_output_transcripts.fa -g /home/wieu5176/genome_analysis/genome-analysis-project/\`
`06_functional_annotation/sel4_NW_015503979.fna /home/wieu5176/genome_analysis/genome-analysis-project/\`
`06_functional_annotation/extracted_4.gff`

The -w flag specifies the what transcriptfile will be outputted, -g specifies what assembled genome will be used (`sel4_NW_015503979.fna`)and what feature file the sequences are based on (`extracted_4.gff`). 

Since the output was a transcript file and not yet a protein sequence, an online software called [EMBOSS transeq](https://www.ebi.ac.uk/Tools/st/emboss_transeq/) was used. This tool had a couple of settings where the options "_6 (All six frames)_" and "_Standard Code_" were choosen. This outputted a protein fasta sequence which could be analyzed using eggNOG-mapper. 

Just like EMBOSS transeq, [eggNOG-mapper](http://eggnog-mapper.embl.de/) was available and run online. Here, the newly obltained protein fasta file was imputted and since the taxonomic scope did not include the organism, the option of _Eukaryota - 2759_ was choosen in its place. The analysis then proceeded and an xlsx-file was outputted. This file contained a lot of information such as a protein name and description, GO terms and KEGG pathways. An extract from the file can be seen in figure 9 below. In total, 184 entries were found. 

<img src="https://user-images.githubusercontent.com/82031461/119344519-0f23fe00-bc98-11eb-8a05-035e67db36a5.png" alt="Genome Quality Control" width="800" height="438">

_Figure 9: Shows an extract of the resulting xlsx-file outputted from eggNOG-mapper._
 
## Gene Expression Analysis
### HTSeq
For the final step of this project, and expression analysis was preformed where the results would show if the genes are expressed differently btween different samples. To start, a software called _HTSeq_ was used. This software counts how many reads that corresponds to each gene. The reads used in this step of the analysis were chosen by looking at the samples from the paper, with [data available at NCBI](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP051253&o=acc_s%3Aa). A total of four different samples were used and put through the HTSeq software. These were: 
* `SRR1719014` (Forelimb)
* `SRR1719015` (Forelimb)
* `SRR1719016` (Hindlimb)
* `SRR1719017` (Hindlimb)

All of these samples were from the same developmental stage (CS15). Note that there were two samples for forelimb and hindlimb respective. This was in order to be able to identify differences in expression between the different limb types. 

HTSeq using was run by first loading the two modules `bioinfo-tools` and `htseq`. Two _cores_ were allocated for two hours each and the following script was executed. 

`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene /home/wieu5176/genome_analysis/genome-analysis-project/03_alignment/star_alignment_outfilesel4_SRR1719014Aligned.out.sam /home/wieu5176/genome_analysis/genome-analysis-project/06_functional_annotation/extracted_4.gff > htseq_outfile_forelimbs_SRR1719014`
`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene /home/wieu5176/genome_analysis/genome-analysis-project/03_alignment/star_alignment_outfilesel4_SRR1719015Aligned.out.sam /home/wieu5176/genome_analysis/genome-analysis-project/06_functional_annotation/extracted_4.gff > htseq_outfile_forelimbs_SRR1719015`
`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene /home/wieu5176/genome_analysis/genome-analysis-project/03_alignment/star_alignment_outfilesel4_SRR1719016Aligned.out.sam /home/wieu5176/genome_analysis/genome-analysis-project/06_functional_annotation/extracted_4.gff > htseq_outfile_hindlimbs_SRR1719016`
`/sw/bioinfo/htseq/0.12.4/snowy/bin/htseq-count --idattr=gene /home/wieu5176/genome_analysis/genome-analysis-project/03_alignment/star_alignment_outfilesel4_SRR1719017Aligned.out.sam /home/wieu5176/genome_analysis/genome-analysis-project/06_functional_annotation/extracted_4.gff > htseq_outfile_hindlimbs_SRR1719017`

`--idattr` speifies what is supposed to be counted as a feature, in this case genes. The SAM-files created above during the alignment were used and matched against the annotated genome. The script created four output files (one for each sample) whcih were then downloaded for further analysis in _R_. 

### Analysis in R
For the final part of the analysis, R was used and more specifically _R-studios_ in order to visualize the results. 
Two packages were downloaded for this R-script. These were `pheatmap` and `DESeq2` where the first allows use of heatmaps in R and the second contains the software to be used for the differential expression analysis. 

First, the link to the directory containing the input data was specified. 
`HTSeqDirectory <- "C:/Users/willi/Documents/UU/Genomanalys/Project/htseq_output_files/"`

Then a list was set up using the files in the directory `HTSeqFiles <- list.files(HTSeqDirectory)`, and lables given to each of the four files depending on the origin of the data (either "Hindlimb" or "Forelimb"). The script will differentiate the data using this line. `conditions <- c("Forelimb", "Forelimb", "Hindlimb", "Hindlimb")`.

Then a table is created and prepared for data processing. able for the data processing and specifies the factor to be based on `condition`.\
`sampleTable <- data.frame(sampleName = HTSeqFiles, fileName = HTSeqFiles, condition = conditions)`
`sampleTable$conditions <- factor(sampleTable$condition)`

Then the data structure is created for the analysis.\
`ddsHTSeq <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable, directory = HTSeqDirectory, design = ~ condition)`

`dds <- DESeq(ddsHTSeq)` executes the differential analysis.\
`res <- results(dds)` stores the results in a viewable table containing all observed genes which can be observed using `res`.

One of the table columns retrieved from the expression analysis is the p-value. In order to only identify statistically significant results the following line of code was implemented: `res_sign_pval <- subset(res,pvalue<0.05)` which removes all genes with a p-value greater than 0.05 (5%). 

`dds_log <- rlog(dds)` preforms a regularization of the dds-data obtained which will make the results more easily distinguishable in a heatmap. \
`pheatmap(assay(dds_log[res_sign_pval@rownames], scale = 'row'))` Presents a heatmap only containing the statistically significant matches in a regularized colorscheme. This resulted in a total of 12 genes which can be seen in figure 10 below

<img src="https://user-images.githubusercontent.com/82031461/119360347-cd508300-bcaa-11eb-8557-b88f9b8ba494.png" alt="HTSeq Heatmap" width="574" height="471">

_Figure 10: Shows a heatmap of the results of significant genes found._

### Principal Component Analysis (PCA)

For further analysis of the results and to isualize the if there was a difference in gene expression between the forelimb and backlimb samples, a PCA was preformed. The following lines of code were added in order to visualize the PCA.

`vsd <- varianceStabilizingTransformation(dds, blind=FALSE)` Changes the dds results into PCA data.\
`plotPCA(vsd)` Plots the result. The resulting PCA can be seen in figure 11 below. 

<img src="https://user-images.githubusercontent.com/82031461/119362792-5f598b00-bcad-11eb-9d69-ba8ddecb1d30.png" alt="PCA" width="558" height="359">

_Figure 11: Shows a PCA of the outcome of the fore samples._

### Biological Interpretation of the Results
12 out of 101 genes were found in this data set to be of statistical signingicance. I will not discuss whether or not that is a good result as it exceeds my knowledge. However, the paper were able to identify more genes than so. The reasons for this could vary. One reasion is most likely that this project only has operated on a part of the data used in the report, which could cause some differences in the results. We have most likely not either gone through the exact same steps computing the results and may have interpreted results differently, even though I have tried to adjust the procedure according to the given instructions in the paper. 

Looking closer at the heatmap (figure 10) we see that there is one gene in particular which stands out. That is the _TBX4-gene_ which seems to be downregulated in the forelimbs while up-regulated in the hindlimb. This gene seems to be coding the _T-box transcription factor TBX4 protein_, and according to its [UniProt entry (in human)](https://www.uniprot.org/uniprot/P57082), it is a transcription factor which plays an essential role during development of hindlimbs, which supports the findings. Other than this there were no proteins that stood out as different in regulation between the fore- and hindlimbs. 

Another interesting finding is the three "LOC-genes" that are found in the espression analysis. These are not found in the spreadsheet resulting after the functional annotation, which is worth noticing. The naming suggests that these genes have uncertain functionalities or unknown orthologs as those names are usually produced by combining "LOC" with the geneID (according to [NCBI](https://www.ncbi.nlm.nih.gov/books/NBK3840/)). 

The PCA (figure 11) shows a clear disinction between the fore- and hindlimbs, which would suggest that they are different in expression. However, the amount of data (which could be considered low) and lack of further analysis leaves this result for discussion as these results could be coincidental. 

## Project Summary
In hindsight, I think big parts of the project went well. The results were at least a bit satisfying seeing that there were overlaps between my results and those presented in the paper. There were no shortage of troubleshooting and errors along the way, some more dignified than other. It would have been nice if I was able to get the Braker software to work so that I would not have needed the complementary files provided in the course. However, I am happy that I got to the end of the project and I am thankful to both teaching assistants and students for all the help and support along the way.  