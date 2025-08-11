# Neisseria gonorrhoeae AMR Analysis README 
# 🧬 Molecular Characterization of Antibiotic Resistance in *Neisseria gonorrhoeae*

## 📌 Overview
This project investigates the genetic basis of antibiotic resistance in *Neisseria gonorrhoeae* using whole genome sequencing (WGS) data. The workflow includes sequence alignment, variant calling, genome annotation, resistance gene profiling, and phylogenetic analysis.

---

## 🧰 Tools & Technologies
- **Bioinformatics Tools**: BWA, Samtools, Prokka, IQ-TREE, Roary, ABRicate, VCFtools
- **Programming**: Bash, Python, R
- **Databases**: CARD, ResFinder, VFDB
- **Environment**: Linux (Ubuntu)

---

## 📂 Data
- **Input**: Paired-end FASTQ reads of *N. gonorrhoeae* strains (downloaded from NCBI)
- **Reference Genome**: *N. gonorrhoeae* RefSeq FASTA
- **Outputs**: Annotated genomes, resistance gene profiles, phylogenetic trees

---

## ⚙️ Workflow Diagram
![Workflow](ng_workflow.png)

---

## ⚙️ Step-by-Step Workflow
1. **Quality Control** – FastQC & Trimmomatic  
2. **Genome Alignment** – BWA-MEM against reference genome  
3. **Variant Calling** – Samtools mpileup → BCFtools filtering  
4. **Genome Annotation** – Prokka  
5. **Resistance Gene Detection** – ABRicate (CARD, ResFinder)  
6. **Phylogenetic Tree Construction** – Roary core genome alignment → IQ-TREE  
7. **Visualization** – Interactive tree view & resistance heatmaps  

---

## 📊 Results
- Key AMR genes detected: **penA**, **mtrR**, **gyrA**
- Phylogenetic tree clustering of resistant strains
- Heatmap of resistance profiles

---

## 📫 Contact
**Beckley Brown**  
📧 brownbeckley94@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/beckley-brown)
