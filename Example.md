```shell
# Design primers with default json output
qPrimer design --seq_file test_cds.fa

# Design primers with json and csv output
qPrimer design --seq_file test_cds.fa --csv

# Design primers with multiple CPUs
qPrimer design --seq_file test_cds.fa --processes 4

# Design primers with specific parameters, like primer length, Tm, GC content, etc.
qPrimer design --seq_file test_cds.fa --ini_file test.ini

# Check primers specificity
qPrimer check \
--primers qPrimer.json \
--database test.fa

# Annotate primers with gene information and SNP information
qPrimer annotate \
--primers qPrimer.json \
--gtf_file genes.gtf \
--snp_file test_snps.bed

# Visualize primers results with a html page
# --visualize requires the output from --design, --check, and --annotate
qPrimer visualize \
--primers qPrimer.json \
--seq_file test_cds.fa \
--genes_num 10
```

![qPrimer_report-1](https://cdn.jsdelivr.net/gh/swu1019lab/md_img/qPrimer_report-1.jpeg)
![qPrimer_report-2](https://cdn.jsdelivr.net/gh/swu1019lab/md_img/qPrimer_report-2.jpeg)
![qPrimer_report-3](https://cdn.jsdelivr.net/gh/swu1019lab/md_img/qPrimer_report-3.jpeg)