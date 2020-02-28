# Introduction

In the following, we focus on the indivual-level implementation of PrediXcan.

The method was originally implemented in [this repository](https://github.com/hakyimlab/PrediXcan).
However, maintenance and new features were hard to enact, 
so we reimplemented the method to integrate with latest MetaXcan features.

# Features

- Handles multiple input genotype formats (vcf, bgen, text format)
- For bgen, only those variants available to the model get loaded, saving a lot of time
- Output can be stored in HDF5 for granular and efficient access.
- Supports prediction models built upon different versions of the human genome.
    - If your genotypes are in (say) hg19 and use one of the latest models defined on hg38,
genotype variants can be lifted over behind the scenes from hg19 to hg38
- If you use non-standard variants, you can provide a table mapping from your variants to PrediXcan

