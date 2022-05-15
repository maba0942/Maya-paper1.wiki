##### Welcome to the Maya-paper1 wiki!
### **1. Genome assembly:**
The first step is to do assembly for the PacBio DNA reads throughout the Canu software. This software does quality control, correction, trimming, and de novo assembly. 
 
![image](https://user-images.githubusercontent.com/98015207/168476520-8fdfac2a-9c84-4566-8d92-b7e47f033dd3.png)



And according to the report file which we got from the result, we can see that we have 100836 reads and more details related to the length of reads we can figure out in the image below 

![image](https://user-images.githubusercontent.com/98015207/168478676-2bf4144c-12ea-4dbe-9da5-cfbd7cdac81d.png)





### **2. Assembly Evaluation:**
Quast (software)
![image](https://user-images.githubusercontent.com/98015207/168480471-a318ae61-d615-432d-b5dc-f4dbc9b040d5.png)


Input Data: Assembled genome
Output Data: result
### **3. Structural and functional annotation:**
Prockka (software) 
Input Data: Assembled genome(context)
Output Data: Structural and functional information about the gene
### **4. Synteny comparison (Homology search):**
Blastn (BLAST)
Input Data: Assembled genome/reference genome
Output Data: How similar they are, and we can visualize (Artemis Comparison Tool (ACT))
### **5. Reads preprocessing (Illumina):** 
trimming and quality control (before and after to check the difference)
(Illumina) Trimmomatic
Fast QC (before and after to check the differences)
Input Data: 1-QC: not assembled DNA
            2-trimming: unassembled DNA
            3-QC: trimmed
Output Data: 1-HTML file with quality
             2-trimmed DNA
             3- HTML file with quality
### **6. RNA-Seq reads (mapping)**
Mapping BWA (map to the genome that we assembled) (Software)
Input Data: RNA sequence / the genome that we assembled
Output Data: Alignment result
### **7. Differential expression**
Htseq+ Deseq2(R) (software)
Input Data: Alignment result with mapped RNA
Output Data: The RNA counts
### **8. Visualization of the genomes (R)**
Input Data: Differential expression table in R
Output Data: Plot in R



