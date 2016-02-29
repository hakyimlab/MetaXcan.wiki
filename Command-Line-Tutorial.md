# Introduction

This tutorial covers MetaXcan command line usage, as described in the Readme.

# Prerequisites
* A Unix-like environment with bash shell
* [wget](https://www.gnu.org/software/wget/)
* [Python 2.7] (https://www.python.org/)
* [numpy](http://www.numpy.org/)
* [scipy](http://www.scipy.org/)
* MetaXcan repository cloned into a local folder

#Background

MetaXcan's command line implementation is flexible in the input format. That is, it supports input of GWAS files in different formats, with different kinds of data. MetaXcan depends on some precalculated statistics.

This page shows a sample usage and setup.

#Get Sample data

This example runs on specific example data. 
If you have not done this previously, you can download example data using a specific bash script in MEtaXcan's repository:

```bash
$ cd MetaXcan/working/software     # or wathever you downloaded MetaXcan Software
$ ./build_minimal_example_data.sh  # will download stuff
```

This will download a sample GWAS study and a set of genetic reference data for MetaXcan to run. In this case, a transcriptome model built from Depressive Genes and Network whole blood samples, and SNP covariance matrices built from Thousand Genomes samples.

Naturally, you don't need to download these files every time you run MetaXcan.

#Run MetaXcan 

If the download script didn't experience any errors, you are ready to go. Just type:

```bash
$ ./MetaXcan.py \
--weight_db_path data/DGN-WB_0.5.db \
--covariance intermediate/cov/covariance.txt.gz \
--gwas_folder data/GWAS \
--gwas_file_pattern ".*gz" \
--compressed \
--beta_column BETA \
--pvalue_column P \
--output_file results/test.csv
```

These command line options mean:

* *--weight_db_path* Path to tissue transriptome model
* *--covariance* Path to file containing covariance information. This covariance should have information related to the tissue transcriptome model.
* *--gwas_folder* Folder containing GWAS summary statistics data.
* *--gwas_file_pattern* This option allows the program to select which files from the input to use based on their name.
...This allows to ignore several support files that might be generated at your GWAS analysis, such as plink logs.
* *--beta_column* Tells the program the name of a column containing -phenotype beta data for each SNP- in the input GWAS files.
* *--pvalue_column* Tells the program the name of a column containing -PValue for each SNP- in the input GWAS files.
* *--compressed* This options tells that the input files are in gzip compressed form.
* *--output_file* Path where results will be saved to.


The previous command will run MetaXcan on the sample GWAS files (loaded from a default location), and produce a **zscores.csv** at a **results** folder (the default value for output).

## Intermediate data

MetaXcan produces a folder with intermediate, filtered, beta data each time it is run. In the example above, the information is saved to the default folder, which is `intermediate/beta`

If you run again on different data, either you must delete this beta folder, or provide a specific one, such as in `--beta_folder my/filtered/betas`

#Conclusion

The previous steps showed how to use MetaXcan's command line tool. It relied on a specific set of rerence data; however, the reference data set might be useful for application to different GWAS's concerned with blood phenotypes.

Please check the [Reference](https://github.com/hakyimlab/MetaXcan/wiki/MetaXcan%27s-Command-Line-Reference) for a thorough description of command line parameters.