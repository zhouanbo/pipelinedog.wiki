## Use Cases

***Case 1: bam to sam***

**Inputlist**

INPUT.list.txt:

```
/home/bam2sam/test1.bam
/home/bam2sam/test2.bam
/home/bam2sam/test3.bam
```

**Tool definition**

```json
{
	"name": "bam2sam",
	"description": "convert bam files to sam files",
	"invoke": "samtools view",
	"inputlists": [
    "INPUT.list.txt"
    ],
	"options": [
    "-h", 
    "{INPUT}", 
    "{OUTPUT}"
    ],
	"input_option": {
    "base": "-",
    "arrangement": "'l'",
    },
	"output_option": {
    "base": "1",
    "extension": "SUF'.sam'",
    "arrangement": "'l'"
    },
	"output_files": {
    "base": "1",
    "extension": "SUF'.sam'",
    "arrangement": "'a'"
    }
}
```

**Command Generated**

```bash
samtools view -h test1.bam test1.sam
samtools view -h test2.bam test2.sam
samtools view -h test3.bam test3.sam
```

**Output Inputlist**

bam2sam.list.txt:

```
/home/bam2sam/test1.sam
/home/bam2sam/test2.sam
/home/bam2sam/test3.sam
```

***Case 2: Cuffdiff***

**Flielist**

INPUT.list.txt:

```
/home/cuffquant/ControlCr.rep1.cxb
/home/cuffquant/ControlCr.rep2.cxb
/home/cuffquant/ControlCr.rep3.cxb
/home/cuffquant/Cdx2koCr.rep1.cxb
/home/cuffquant/Cdx2koCr.rep2.cxb
/home/cuffquant/BrafHetCr.rep1.cxb
/home/cuffquant/BrafHetCr.rep2.cxb
/home/cuffquant/Cdx2BrafCr.rep1.cxb
/home/cuffquant/Cdx2BrafCr.rep2.cxb
/home/cuffquant/SmadBrafCr.rep1.cxb
```

**Tool Definition**

```json
{
  "name": "Cuffdiff",
  "description": "Summerize gene expression difference",
  "invoke": "cuffdiff",
  "inputlists": [
    "INPUT.list.txt"
    ],
  "options": [
    "{OUTPUT}",
    "{LABEL}",
    "--multi-read-correct",
    "-p 16",
    "--verbose",
    "--dispersion-method bind",
    "/mnt/input/statics/mm9/mm9_genes_archive_2014.gtf",
    "{INPUT}"
    ],
  "input_option": "{/Control/L|'c'A} {/Cdx2ko/L|'c'A} {/BrafHet/L|'c'A} {/Cdx2Braf/L|'c'A} {/SmadBraf/L|'c'A}",
  "output_option": "-o /mnt/working/cuffidff",
  "label_option": "-L {1,4,6,10L|1B|'c'A}",
  "output_files": [
    "/mnt/working/cuffdiff/gene_exp.diff"
    ]
}
```
**Command Generated**

```bash
cuffdiff -o /mnt/working/cuffidff \
  -L ControlCr,Cdx2koCr,BrafHetCr,Cdx2BrafCr,SmadBrafCr \
  --multi-read-correct \
  -p 16 \
  --verbose 
  --dispersion-method bind \
  /mnt/input/statics/mm9/mm9_genes_archive_2014.gtf \
  /home/cuffquant/ControlCr.rep1.cxb,/home/cuffquant/ControlCr.rep2.cxb,/home/cuffquant/ControlCr.rep3.cxb \
  /home/cuffquant/Cdx2koCr.rep1.cxb,/home/cuffquant/Cdx2koCr.rep2.cxb \
  /home/cuffquant/BrafHetCr.rep1.cxb,/home/cuffquant/BrafHetCr.rep2.cxb \
  /home/cuffquant/Cdx2BrafCr.rep1.cxb,/home/cuffquant/Cdx2BrafCr.rep2.cxb \
  /home/cuffquant/SmadBrafCr.rep1.cxb&
```

**Output Inputlist**

cuffdiff.list.txt:

```
/mnt/working/march2016/RNA/cuffdiff/result/gene_exp.diff
```