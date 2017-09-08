# Command Line Tools

This repository contains several scripts for running MetaXcan's computations, and bulding support data. Most scripts are meant to be run from the command line, and expect command line arguments to control them.

The actual **MetaXcan** computation depends on several support statistics. If you are using precomputed statistics from Im's lab (such as the ones from the [tutorial](https://github.com/hakyimlab/MetaXcan/wiki/Command-Line-Tutorial)), you will only need to use **MetaXcan.py** or the underlying implementations **M03_betas.py** and **M04_zscores.csv**. If you have access to individual's dosage data in the supported formats, you can build support statistics more appropriate for your application.

| **script** | **functionality** |
| --- | --- |
| **M00_prerequisites.py** | Filter down individual dosage data, and convert to supported 'PrediXcan' format. |
| **M01_covariances_correlations.py** | Build SNP (related by transcriptome model) data covariance matrices. Correlation matrices optional. |
| **M02_variances.py** | Build SNP dosage variance. Optional, and unused by current MetaXcan pipeline |
| **M03_betas.py** | Take GWAS summary statistics in different formats, filter them to match precomputed statistics, and output GWAS' betas in a specific format supported by MetaXcan |
| **M04_zscores.py** | Compute MetaXcan from betas (and support statistics) |
| **Metaxcan.py**| Convenience wrapper for **M03_betas.py** and **M04_zscores.py** |
| **MetaMany.py**| Convenience wrapper for **M03_betas.py** and **M04_zscores.py**, that runs MetaXcan on a GWAS using different models and covariances sequentially. |

There are some other undocumented scripts, but their implementation is too volatile and should be considered private. Feel free to use them anyways if they turn out to be helpful.

Also, you might notice that most scripts support undocumented options. Same caveats apply.

## M00_prequisites.py

This tool filters dosage data according to population and snp criteria, so that posterior steps run on less data, thus faster. They can read/write to/from files in two formats:

- [IMPUTE2](https://mathgen.stats.ox.ac.uk/impute/1000GP%20Phase%203%20haplotypes%206%20October%202014.html)
- *PrediXcan* format, see below

*PrediXcan* format is preferred by most tools in this repository, although some support *IMPUTE*.

Suppported arguments are:

| **Argument** | **Description** | **Example Value** <br> **[default]**|
| --- | --- | --- |
| `--verbosity` | Controls logging verbosity. The lower value, the more logging you will get. In general, `5` is logging at individual SNP data level, and `10` is usually critical/status logic information. | `5`  |
| `--dosage_folder` | Folder where sample data is to be read from. | `data/dosage` |
| `--snp_list` | GZipped text file containing whitelisted SNP's rsids, one per row. Every SNP not in this file will be excluded. | `data/whitelist.gz`  |
| `--output_folder` | Folder were filtered data will be output | `samples` |
|`--file_pattern` | Optional. Regular expression to identify dosage files in input folder, separating **chromosome** number in file name. Only used when (**IMPUTE** input format, **PrediXcan** output format). | `1000GP_Phase3_(.*)` |
| `--population_group_filters` | Whitelisted values for group column value in sample file. | `EUR EAS` |
| `--individual_filters` | Optional. Regular expression for filtering individual's IDs | `HG* NA2*`|
| `--input_format` | Format that describes input data. Possible values are *IMPUTE* or *PrediXcan*. | `IMPUTE` <br> [`PrediXcan`] |
| `--output_format` | Format that will be used for data output. Possible values are *IMPUTE* or *PrediXcan*. | `PrediXcan` <br> [`IMPUTE`] |

## M01_covariances_correlations.py

This script takes dosages in *PrediXcan* (see below) or *[IMPUTE2](https://mathgen.stats.ox.ac.uk/impute/1000GP%20Phase%203%20haplotypes%206%20October%202014.html)* formats, and figures out the covariance and/or correlation matrices between snp data, grouped according to transcriptome model. Output is a gzipped text file with each line holding a pairwise covariance/correlation value between two SNP's; they are labelled by gene to group them according to the transcriptome model.

Some of this script's interface should be treated as 'private' because of implementation volatility. The following table shows the public interface:

| **Argument** | **Description** | **Example Value** <br> **[default]**|
| --- | --- | --- |
| `--verbosity` | Controls logging verbosity. The lower value, the more logging you will get. In general, `5` is logging at individual SNP data level, and `10` is usually critical/status logic information. | `5`  |
| `--weight_db` | Path to the sqlite file holding transcriptome model information | `data/DGN-WB_0.5.db` |
| `--input_folder` | Path to folder containing SNP dosage data | `temp/filtered` |
| `--correlation_output` | Path were correlation matrix will be output. If not provided, will not output correlations. | `temp/cor/my_cor.txt.gz` [None] |
| `--covariance_output` | Path were covariances matrix will be written to. Defaults to a name based on the transcriptome model name. | `temp/cov/my_cov.txt.gz` |
| `--input_format` | Format of input dosage data. Possible values are *IMPUTE* or *PrediXcan*. | `IMPUTE` <br> `[PrediXcan]` |
| `--min_maf_filter` | Optional. Ignore SNP's with frequencies below this value | `0.05` <br> [None] |
| `--max_maf_filter` | Optional. Ignore SNP's with frequencies above this value | `0.95` <br> [None] |

## M02_variances.py

Nothing to see here, move along.

Just kidding. This script was deprecated. It calculates SNP variances grouped by transcriptome model; so, it is sort of related to **M01_covariances_correlations.py**. Options are where to load dosage data from, which transcriptome model to use, and where to output the variances.

## M03_betas.py

This script exists as an adapter to different GWAS file formats. It can handle text files (maybe compressed) with tables of SNP GWAS data. Most of the options are concerned with identifying which column holds which data.

Once columns are specified, it will read the files and:
- Exclude any non-SNP data
- Exclude any SNP's not in the transcriptome
- Flip *beta* or *Odd Ratio* value if reference allele is the converse of what's identified by the transcriptome model

It will try  to use the following (in that order) if available from the command line arguments and input GWAS file:
 
1) use a z-score column if available from the arguments and input file;
2) use a p-value column and either effect, odd ratio or direction column;
3) use effect size (or odd ratio) and standard error columns if available.

The outputs are gzipped text files with the fixed format read by MetaXcan. See section below.

*SNP*, *Effect Allele*, *Other/Reference Allele* are considered mandatory.

| **Argument** | **Description** | **Example Value** <br> **[default]**|
| --- | --- | --- |
| `--verbosity` | Controls logging verbosity. The lower value, the more logging you will get. In general, `5` is logging at individual SNP data level, and `10` is usually critical/status logic information. | `5`  |
| `--model_db_path` | Path to the sqlite file holding transcriptome model information | `data/DGN-WB_0.5.db` |
| `--output_folder` | Path were the processed files will be output. | `temp/beta_f` |
| `--gwas_folder` | Path to the folder containing GWAS data | `data/GWAS` |
| `--gwas_file_pattern` | Optional. Regular expression used to filter file names in the GWAS folder (for example, if log files are present). | `".*gz"` |
| `--separator` | Optional. Specify which character separates column data. If any whitespace is the actual separator, don't specify it. |  `,`  <br> [Any whitespace]|
| `--snp_column` | Name of column holding SNP data. | `SNP_ID` <br> [`SNP`] |
| `--non_effect_allele_column` | Name of column holding "other/non effect" allele data. | `REFERENCE` <br> [`A2`] |
| `--effect_allele_column` | Name of column holding effect allele data. | `EFFECT` <br> [`A1`] |
| `--or_column` | Name of column holding Odd Ratio data. | `OR` |
| `--beta_column` | Name of column holding beta data. | `BETA` |
| `--beta_sign_column` | Name of column holding sign of beta. | `direction` |
| `--zscore_column` | Name of column holding *zscore* of beta. | `Z` |
| `--pvalue_column` | Name of column holding *p-values* data. | `P` |
| `--throw`| Output a full stack trace in case of error. | |

## M04_zscores.py

This script holds the actual MetaXcan computation. It expects output as built from *M03_betas.py* (see section below on formats).

| **Argument** | **Description** | **Example Value** <br> **[default]**|
| --- | --- | --- |
| `--verbosity` | Controls logging verbosity. The lower value, the more logging you will get. In general, `5` is logging at individual SNP data level, and `10` is usually critical/status logic information. | `5`  |
| `--model_db_path` | Path to the sqlite file holding transcriptome model information | `data/DGN-WB_0.5.db` |
| `--covariance` | Path to file containing the covariance matrices for the SNP dosage and transcriptome. Expects output as built from *M01_covariances_correlations.py* | `temp/cov_eur/dgn.cov.txt.gz` |
| `--beta_folder` | Path to folder containing betas. Expects files as built by *M03_betas.py* | `temp/beta_f` |
| `--output_file`| Path were the MetaXcan results will be output. | `results/zscores.csv` |
| `--overwrite` | Overwrite the resulting file if it already exists. | |
| `--throw`| Option to output a full stack trace in case of error | |
| `--remove_ens_version`| Option to remove ensemble id's version suffix from genes. | |

This script expects that the covariance file has information matching the genes and snps in the tissue transcriptome model. That is, if a tissue transcriptome model contains certain snps grouped under a gene, the covariance file should have a covariance matrix made of those same snps for that gene. Both parameters are independent, since you may have multiple covariances matching a transcriptome model, but calculated on different populations.

## MetaXcan.py

This script is a convenience wrapper around *M03_betas.py* and *M04_zscores.py*. It takes GWAS input data and outputs MetaXcan's association results. It has the same user interface as those scripts.


## MetaMany

This is another wrapper around **M03_betas.py** and **M04_zscores.py**. It will serially perform multiple MetaXcan runs on a GWAS study using multiple tissues in a single command. 

### Differences from standard MetaXcan parameter set

MetaMany was written to simplify the execution of multiple MetaXcan runs where the user is 
interested in looking at multiple tissues. In order to facilitate this in the most convenient
manner, MetaMany's argument set is slightly different than those of the regular program:

#### --model_db_path doesn't exist in MetaMany
 
Unlike MetaXcan proper, the user points directly to one or more weight databases
directly on the command line with no argument prefix. The program will iterate over each of these
in serial fashion and perform the same analysis that would have been performed had the user done
each individually using MetaXcan. The matching covariance file will be inferred from the file name,
and you can customize the relationship between covariance file name and model file name.

#### --covariance is now --covariance_directory in MetaMany

Rather than specifying a single covariance file, users must specify a single directory and MetaMany 
will look for a matching covariance file inside that directory. To find a matching covariance file, 
MetaMany strips the tissue database filename of the ".db" extension and replaces it with 
".cov.txt.gz". If such a file is not found, the program will halt and an error will be reported. 

#### --output_file is now --output_directory in MetaMany

Results are written to the directory specified by --output_directory under the filename similar to
the tissue database where the ".db" extension is replaced by ".csv". 

### MetaMany Important Note

This script is based on MetaXcan.py, with chances necessary for running the analysis over multiple 
tissues in serial fashion. In order for this script to work, there is a major assumption about the 
file arrangement of the tissue databases and covariates:

**Databases and covariances must be named identically except for extensions (as can be seen in the 
current version of the GTEX tissue databases). The script allows for separate directories for
each of the two types of data, but they must be named identically up to a certain point. For 
instance, CrossTissue_elasticNet0_0.5.db has a corresponding covariance file named 
CrossTissue_elasticNet0_0.5.cov.txt.gz.**

### Example MetaMany Statement

The following command line would perform typical MetaXcan analysis on for the output in GWAS_Results 
for each of the tissues starting with TW_Brain_ inside the `GTEx-2016-02-29` directory. It will look
inside the directory `GTEx-2016-02-29/covariances/0.5/` for appropriate covariance files for each 
of the databases (the default behavior is to have the covariances in the same folder, in such a case the covariance argument is not needed). Results would be written to the directory, results, with similar file names as each
of the corresponding databases. 

```bash
$ MetaMany.py  \
    --gwas_folder GWAS_Results/ \
    --beta_column beta \
    --pvalue_column p \
    --se_column se \
    --frequency_column maf \
    --snp_column markername \
    --effect_allele_column effect_allele \
    --non_effect_column other_allele\
    --covariance_directory GTEx-2016-02-29/covariances/0.5/ \
    --output_directory results \
    GTEx-2016-02-29/TW_Brain_*.DB
```

# Supported File Formats

## IMPUTEv2

[IMPUTE2](https://mathgen.stats.ox.ac.uk/impute/1000GP%20Phase%203%20haplotypes%206%20October%202014.html) is supported at scripts that require allele dosage input data, such as *M00_prerequisites.py* and *M01_covariances_correlations.py*. This format specifies two files per chromosome: one for the marker information (such as its type) and another for the population dosage

## PrediXcan format

This is a format for a describing a population's allele dosages. It holds information in gzipped-compressed text files without a header, and each line holds the following information:

```bash
#chr number snp_id   #position #ref_allele #eff_allele #allele average #individual dosage data
chr1        rs940550 88169     C           T           0.157057654076  [ ... ]
```
Seventh column and onward hold individual's allele dosage. These files should be accompanied by a **samples** text file describing individual's information such as:

```bash
ID  POP GROUP SEX
123 GBR EUR   male
...
```

## MetaXcan's input files

*M04_zscores.csv* takes gzipped-compressed flat column table files as input. At its most basic level, it needs two columns:
- snp id
- zscore of beta
So that a minimum input file could look like:

```
rsid      beta_z
rs5746887 -0.91
rs5748664 -0.20
rs874836  -0.01
...
```

