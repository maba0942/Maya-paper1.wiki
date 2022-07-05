#### Welcome to Maya-paper1 wiki!
****
### **1. Genome assembly:**
The first step is to do assembly for the PacBio DNA reads throughout the Canu software. This software does quality control, correction, trimming, and de novo assembly.


```
# Loading modules
module load bioinfo-tools
module load canu

# Commands
canu -d /home/mayaba/Maya/Maya-paper1/genome_analyses/analyses/01_genome_assembly/ -p genome_assembly useGrid=false genomeSize=3m -pacbio-raw /home/mayaba/Maya/Maya-paper1/genome_analyses/data/raw_data/genomics_data/PacBio/*.fastq.gz
```
And according to the report file which we got from the result, we can see that we have 100836 reads and more details related to the length of reads we can figure out in the image below


![image](https://user-images.githubusercontent.com/98015207/168478561-598d9319-150d-43a3-941c-c9f504ec9b0b.png)
****
### **2. Assembly Evaluation:**
**Quast**
```
# Loading modules
module load bioinfo-tools
module load quast

# Commands
quast.py /home/mayaba/Maya/Maya-paper1/genome_analyses/analyses/01_genome_assembly/genome_assembly.contigs.fasta \
-r /home/mayaba/Maya/Maya-paper1/genome_analyses/data/reference_genome.fna.gz \
-o /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data
```

In order to evaluate our assembled genome, we used Quast software which run the reference genome from NCBI (which derived from the Enterococcus faecium species, however it was not the exact same strain that has been used in the paper) and the previous genome assembly.contigs.fasta file that we got from the previous step as inputs then creates as an output: statistics files about the assembled genome. These files show the quality statistics in different formats like (txt, pdf, HTML, and tex).

And as we can see in the report that we got 9 contigs in the assembly:
![image](https://user-images.githubusercontent.com/98015207/177330972-3241a7ff-4ff5-4dbe-865a-4434342b819f.png)

compared to the genome assembly output that claimed 8 contigs:
![image](https://user-images.githubusercontent.com/98015207/177331075-6f979860-4ffa-4fd2-a143-848dbb135d86.png)



  
_Here we can see in the report as a result that:_  
_•	The GC(%) (37.79%) is almost equal to Reference GC (%)(37.88%)._  
_•	The total length (roughly 3.1 mb) is almost equal to reference length (2.9 mb)._  
_•	N50=NG50 and also N50 is almost the same as the longest contig._  
_•	N75=NG75_  
_•	L75=LG75_  
_•	Largest contig (almost 2.7 mb) is not much shorter than the total genome length (almost 3.1 mb)._ 


 
![image](https://user-images.githubusercontent.com/98015207/168821712-3d2495f5-eb32-41f6-b98f-823c93313221.png)
****
### **3. Structural and functional annotation:**
In this step we are using Prockka (software) to do structural and functional annotation of the assembled genome(context) in order to figure out the functions for certain genes, finding structural elements of the genome, and using these to reach necessary conclusions about gene expression.
```
# Loading modules
module load bioinfo-tools
module load prokka

# Commands
prokka \
--outdir /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/annotation_output_data \
--force \
--prefix annotation_output_data_prokka \
--genus Enterococcus \
--species faecium \
--strain E745 \                                                                                                                                                                                                    --gram +/pos \                                                                                                                                                                                                     /home/mayaba/Maya/Maya-paper1/genome_analyses/analyses/01_genome_assembly/genome_assembly.contigs.fasta
```
The software predicts the number of contigs, bases, CDS, rRNA, tRNA, and tmRNA:

![image](https://user-images.githubusercontent.com/98015207/169266011-753ee135-fdf5-4f9f-9dc7-a242b813fe21.png)

_The output of this analysis is a collect of files with different formats like:(.faa, .ffn, .fna, .gbk, .gff ...)_  

_The GFF one will be used in further analysis like (RNA reads counts and expression) and it contains the gene predictions._  
  
_and also by using this command:_   

```
grep "hypothetical" annotation_output_data_prokka.gff | wc
```
_we can get the number of the hypothetical protein which is: `1372`_  
  
_Furthermore, we can visualize the result by using the (Artemis Comparison Tool (ACT)):_

![artemis ](https://user-images.githubusercontent.com/98015207/168815109-d345bb72-9b3d-4949-8b5f-e39267b31f03.png)

_In my assembly I found 3207 genes._

![image](https://user-images.githubusercontent.com/98015207/177332703-8d61b1dc-e543-4be1-80e5-3d3fcd064ce2.png)

_While the article 3217 genes._  
_which refers that the article could read(annotated) 10 more genes that I have._  
_And this means that the assembly has annotated well._  
_The numbers are almost the same._


****
### **4. Synteny comparison (Homology search):**
Here in this step we are using Blastn (BLAST) to align the assembled genome with the reference genome from NCBI in order to see how similar they are, and after this we can visualize the result by using (Artemis Comparison Tool (ACT)).


![act homology research](https://user-images.githubusercontent.com/98015207/168813524-afe38fae-d7a9-4ff5-92f1-438115b07ef6.png)

_(Artemis Comparison Tool (ACT)) is software that shows the different genes that exist on the genomes and marks them by red and blue color regions._  
_Red regions: refer to sequences matched in the same order._  
_Blue regions: refer to inversions between the sequences._

The sequences appear to be present in the reference genome generally, despite the fact that the genomes' ordering differs significantly in many places. The fact that the reference genome most likely comes from a different strain can be used to explain the change in order. Perhaps there was some mis-assembly as well. Which indicate that the quality of my assembly considers as a good since it had covered the most sequences.

****
### **5. Reads preprocessing (Illumina):** 

**5.1 Quality Control before trimming:**  
_Here we are doing quality control (Fast QC) before and after trimming to check the differences)._

```
#Dowloading modules
module load bioinfo-tools
module load FastQC

#FastQC for not assembled-DNA (before trimming)
fastqc /home/mayaba/Maya/Maya-paper1/genome_analyses/data/raw_data/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz /home/mayaba/Maya/Maya-paper1/genome_analyses/data/raw_data/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz --outdir=/home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/FastQC_before_trimming_output
```


_The output is (.txt) file, as well as a HTML file of the report as shown below._  
_E745-1.L500_SZAXPI015146-56_1_clean.fq.gz_  

![image](https://user-images.githubusercontent.com/98015207/168811175-38f8775a-9148-4595-94e2-98ad713b548f.png)


_E745-1.L500_SZAXPI015146-56_2_clean.fq.gz_  

![image](https://user-images.githubusercontent.com/98015207/168811289-f46e8c84-25bd-48cc-8793-3bd1c27adfdd.png)



**5.2 (Illumina) Trimmomatic:**  
_Trimmomatic is software that is used to remove low-quality bases and reads for unassembled DNA._  

```
# Loading modules
module load bioinfo-tools
module load trimmomatic

# My commands
trimmomatic PE /home/mayaba/Maya/Maya-paper1/genome_analyses/data/raw_data/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz  /home/mayaba/Maya/Maya-paper1/genome_analyses/data/raw_data/genomics_$/home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_forward_paired.fq.gz /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_forward_unpaired.fq.gz /home/$/home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_reverse_unpaired.fq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 \
TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36
```

**5.3 Quality Control after trimming:**
```
#Dowloading modules
module load bioinfo-tools
module load FastQC

#FastQC for trimmed-DNA
fastqc /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_forward_paired.fq.gz /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_forward_unpaired.fq.gz /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_reverse_paired.fq.gz /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_reverse_unpaired.fq.gz --outdir=/home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/FastQC_after_trimming_output
```
lane1_forward_paired.fq.gz
![image](https://user-images.githubusercontent.com/98015207/168811406-50e0fd36-db62-415c-9dd9-e842e41cd1d2.png)

lane1_forward_unpaired.fq.gz
![image](https://user-images.githubusercontent.com/98015207/168811532-d75e4618-3253-47c3-a7f2-9d0bb90a713a.png)

lane1_reverse_paired.fq.gz
![image](https://user-images.githubusercontent.com/98015207/168811626-5f739273-6ed3-41bd-a763-e4956dcebbfc.png)

lane1_reverse_unpaired.fq.gz
![image](https://user-images.githubusercontent.com/98015207/168811807-d0609ae1-660d-4772-937b-c90e2da6d376.png)

_As we can see here that the trimming didn't help so much in enhancing the quality of the data._  

****
### **6. RNA-Seq reads (mapping):**
_In this step we need to map RNA reads to the assembled genome using (BWA and Samtools) in order to do the expression analysis in the next step.
To carry out the expression analysis in the next step, RNA reads need to be mapped to our genome assembly first. The tools used are BWA and Samtools._  

```
#Dowloading modules
module load bioinfo-tools
module load FastQC

#FastQC for trimmed-DNA
fastqc /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_forward_paired.fq.gz /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_forward_unpaired.fq.gz /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_reverse_paired.fq.gz /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/trimming_output/lane1_reverse_unpaired.fq.gz --outdir=/home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/FastQC_after_trimming_output
```
****
### **7. Differential expression:**
_We are using Htseq to count the mapped-RNA reads for differential expression analysis._  

```
# Loading modules
module load bioinfo-tools
module load bwa
module load samtools

# My Commands
bwa index /home/mayaba/Maya/Maya-paper1/genome_analyses/analyses/01_genome_assembly/genome_assembly.contigs.fasta

bwa mem /home/mayaba/Maya/Maya-paper1/genome_analyses/analyses/01_genome_assembly/genome_assembly.contigs.fasta \
/home/mayaba/Maya/Maya-paper1/genome_analyses/data/raw_data/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797972_pass_1.fastq.gz \
/home/mayaba/Maya/Maya-paper1/genome_analyses/data/raw_data/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797972_pass_2.fastq.gz | samtools view -b | samtools sort -o /home/mayaba/Maya/Maya-paper1/genome_analyses/output_data/RNA_mapping/RNA_mapping_BH_paired_ERR1797972.bam
```
****
### **8. Visualization of the genomes (R):**
DESeq2 package in R is using for statistical analysis of the output.

```
#Downloading the packages
if (!requireNamespace("BiocManager", quietly = TRUE))
install.packages("BiocManager")
BiocManager::install("DESeq2", version = "3.14")
library("DESeq2")

# directory is where my htseq-count output files are located.
directory <- "C:/Users/mayab/Desktop/Htseq_output/"


#samplesFiles is a variable which points to my htseq-count output files
sampleFiles <- grep("RNA_mapping",list.files(directory),value=TRUE)


#and select those files which contain the string "RNA_mapping" using grep.
sampleCondition <- as.factor(c('BH','BH','BH','Serum','Serum','Serum'))
sampleTable <- data.frame(sampleName = sampleFiles,
                          fileName = sampleFiles,
                          condition = sampleCondition)
sampleTable$condition <- factor(sampleTable$condition)


# build the DESeqDataSet 
library("DESeq2")
ddsHTSeq <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable,
                                       directory = directory,
                                       design= ~ condition)
dds <- DESeq(ddsHTSeq)

#Differential expression analysis
dds <- DESeq(dds)
res <- results(dds)
res
```
The plot visualizes the genome where the blue dots indicate differences in gene expression (based on P-value (statistics value)) while the black dots refer to non-significant differences. So as a result, we can figure out from the plot that many genes were expressed differently between the two conditions (upon growth in rich medium (BHI) and in human serum) as we can see in the figure below:

```
#Exploring and exporting results
#MA-plot
plotMA(res, ylim=c(-10,10))
```

![image](https://user-images.githubusercontent.com/98015207/168657637-f6112b78-1a53-4ef9-8fc6-e937e6533e71.png)

![image](https://user-images.githubusercontent.com/98015207/169370073-dc66f4fa-1321-4ef0-b7e7-8f9ef524fb70.png)


```
#5 Top maximum value
head(res[order(-res$log2FoldChange),],5)
```
![image](https://user-images.githubusercontent.com/98015207/168660352-c6a9df9f-51f0-4cba-bdfb-9b23f8a5bec7.png)

```
#5 Top minimum value
head(res[order(decreasing=TRUE,-res$log2FoldChange),],5)
```
![image](https://user-images.githubusercontent.com/98015207/168660212-31da8b5b-65e8-4125-b528-a2e133cd8b4a.png)

And finally by comparing `annotation_output_data_prokka.ffn` with the top 5 Maximum values that we got in R table we can get the five most upregulated genes:

![image](https://user-images.githubusercontent.com/98015207/169376920-2329f789-cebd-408e-b3e3-540bea02dd53.png)





****
### **Conclusion:**

The Differential expression analyses gives us the same result as the paper-1 which is that 
the proteins expressed by the genes found in this study to be necessary for human serum growth could be candidates for the creation of novel anti-infectives for the treatment of bloodstream infections caused by multi-drug resistant E. faecium.


****

