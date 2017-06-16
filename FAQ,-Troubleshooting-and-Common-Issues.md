# Transcriptome Model Issues

Transcriptome models (a.k.a as 'weight DB files' in this project) play a key role in MetaXcan's calculations. Special care must be taken when selecting one to run MetaXcan.

The choice of Transcriptome Model imposes restrictions on the selection of Covariance File Matrices. When running, MetaXcan assumes that any given Covariance Matrix File was generated according to the Transcriptome Model being provided. That is, if you use a 'Brain' transcriptome model, you are using a 'Brain_European' or 'Brain_African' covariance matrix, but not a 'Liver_European' covariance. This is so because different models might group snps differently, so it would make no sense to try to match snp weights on unmatching matrices.

## Covariance Matrix Issues

When calculating ZScores, you might get an error as in:

### Uncontiguos SNP Entries

```
Snp Covariance Entries for genes must be contiguous but [MY_GENE] was found in two different places in the file.
```

MetaXcan covariance files are assumed to contain all SNP entries for a given gene in a contiguous matter, as in:
```
gene_1 snp_1 ...
gene_1 snp_2 ...
gene_1 snp_3 ...
gene_2 snp_4 ...
gene_2 snp_5 ...
...
```
If this is not the case, then there might have been an error when generating the covariance file. 

For example, snps for a given gene might have been present in different chromosome's files (for example, because of snp naming mismatch) when building the covariance. You can manually remove the sparse entries, but you might prefer to figure out why SNPs from different chromosomes are grouped in the hypothetical Transcriptome Model of this example. MetaXcan currently assumes that 'cis' snps are relevant. 'Trans' locality is something we haven't finished analising just yet.

### SNP entries in a Covariance File that are not present in the Transcriptome Model

Transcriptome Models are taken to be the defining authority when grouping SNPS for a given Gene. All sort of errors will occur if a Covariance Matrix contains SNPS not present in the Weights for a gene's transcriptome model. So, if you are building custom Covariance Matrices, check that all SNP covariance entries for a gene have an SNP entry in the model.

The converse is not necessary: that is, not all Transcriptome Model SNPS must be present in the covariance matrices. It is allowed for snp data to be missing from the covariance matrix (for example, if you wanted to remove rare variants).

#General Issues

### I get "SyntaxError: invalid syntax" when running MetaXcan

Metaxcan works over Python 2.7. If you run with Pyhon3, you are going to get syntax errors.

### Results look really weird!

All MetaXcan scripts assume that if an output exists, then it should log the finding and skip that calculation, so as to not overwrite previous results accidentally. So, if you run MetaXcan's scripts several times, you will have to either provide different paths for output arguments, or manually delete previous results, or pass the "--overwrite" option.

### I get the following warning: `DtypeWarning: Columns () have mixed types. Specify dtype option on import or set low_memory=False.`

This happens when pandas, a dependency library, is parsing a data set (such as a GWAS) that contains a mix of heterogeneous values such as strings and numbers. An example of this is a column that contains mostly numeric values, but also some missing values coded as `.` or `NA`. It could also be caused by ill-formatted  GWAS files. Another typical case is when a column with the chromosomes contains numbers `{1,22}` and the letters `{X,Y}`.

Please check if this is the case, and if not, let us know and we'll look into it.

