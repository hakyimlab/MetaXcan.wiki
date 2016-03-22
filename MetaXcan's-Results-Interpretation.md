The output of metaxcan is a text file that looks like the following:

```
gene,gene_name,zscore,pvalue,pred_perf_R2,VAR_g,n,covariance_n,model_n
ENSG00000182118,FAM89A,3.33698080012,0.000846937986942,0.222578978913,0.147107349684,17,17,17
...
```

Each row will contain information for a successfully processed gene, formatted as:

* **gene**: Id, as listed in the transcriptome model; on most transcriptome models it is Ensembl Id.
* **gene_name**: Ordinary name, as listed in the transcriptome model. Usually extracted from gencode
* **zscore**: ZScore of MetaXcan's association
* **pvalue**: p-value of MetaXcan's association
* **pred_perf_R2**: Prediction performance of the transcriptome model's predicted expression on the reference transcriptome data, as listed in the transcriptome model
* **VAR_g**: Variance of the gene's predicted expression, 
calculated as *W' * G * W* 
(where *W* is the vectorof SNP weights in a gene's model,
*W'* is its transpose, and *G* is the covariance matrix)
* **n**: number of snps from the GWAs that got used
* **covariance_n**: number of SNPS in the covariance matrix
* **model_n**: number of snps in the transcriptome model