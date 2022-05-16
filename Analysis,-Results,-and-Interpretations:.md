##### Welcome to the Maya-paper1 wiki!
### **1. Genome assembly:**
The first step is to do assembly for the PacBio DNA reads throughout the Canu software. This software does quality control, correction, trimming, and de novo assembly. 
 
![image](https://user-images.githubusercontent.com/98015207/168476520-8fdfac2a-9c84-4566-8d92-b7e47f033dd3.png)

****
And according to the report file which we got from the result, we can see that we have 100836 reads and more details related to the length of reads we can figure out in the image below


![image](https://user-images.githubusercontent.com/98015207/168478561-598d9319-150d-43a3-941c-c9f504ec9b0b.png)

### **2. Assembly Evaluation:**
**Quast**

![image](https://user-images.githubusercontent.com/98015207/168479190-34c0564e-9095-4a84-9576-111894455aa7.png)

In order to evaluate our assembled genome we use Quast software which creates statistics files about the assembled genome. These files show the quality statistics in different formats like (txt, pdf, HTML, and tex). 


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
Fast QC (before and after to check the differences)

**Quality Control before trimming**
![image](https://user-images.githubusercontent.com/98015207/168660653-887110e3-4461-4f2e-9ac9-1bb6c5f63396.png)
![image](https://user-images.githubusercontent.com/98015207/168661136-c7294ee8-54ee-4df2-97ec-9ca9d4c552b9.png)
![image](https://user-images.githubusercontent.com/98015207/168661224-5f1f3967-6fa4-4816-9f7f-372e3dd94e0f.png)
![image](https://user-images.githubusercontent.com/98015207/168661313-a7028b63-c874-40cc-ac4d-b99883b19eeb.png)



**(Illumina) Trimmomatic**

**Quality Control after trimming**
![image](https://user-images.githubusercontent.com/98015207/168661407-21457a7f-37dc-40c4-b323-58cac40cee57.png)
![image](https://user-images.githubusercontent.com/98015207/168661483-4b78be06-9185-46d2-8091-960de213c924.png)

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
Htseq (software)
Input Data: Alignment result with mapped RNA
Output Data: The RNA counts
### **8. Visualization of the genomes (R)**
![image](https://user-images.githubusercontent.com/98015207/168657637-f6112b78-1a53-4ef9-8fc6-e937e6533e71.png)

![image](https://user-images.githubusercontent.com/98015207/168660352-c6a9df9f-51f0-4cba-bdfb-9b23f8a5bec7.png)

![image](https://user-images.githubusercontent.com/98015207/168660212-31da8b5b-65e8-4125-b528-a2e133cd8b4a.png)



Input Data: Differential expression table in R
Output Data: Plot in R



