# MDB user guide

MDB builds and analyzes CpG-by-sample DNA methylation matrices from ONT and PacBio long reads. Start with one of these workflows:

- [Build TensorQTL input matrices](https://github.com/Fu-Yilei/mdb/wiki/Building-TensorQTL-inputs-with-mdb): create individual-CpG or grouped-CpG methylation phenotypes, match genotype samples, and run TensorQTL.
- [Build a SniffCell find input matrix](https://github.com/Fu-Yilei/mdb/wiki/Building-SniffCell-find-inputs-with-mdb): prepare a reference methylation matrix and run SniffCell find.
- [Run PCA across tissues](https://github.com/Fu-Yilei/mdb/wiki/PCA-of-long-read-methylation-across-tissues): build a cohort, attach tissue metadata, select features, and interpret PCA.
- [Detect strand-specific methylation](https://github.com/Fu-Yilei/mdb/wiki/Detecting-strand-specific-methylation-with-mdb): retain paired strand views and identify methylation-bias hotspots.

The PyPI package is `methdb`; its command-line program is `mdb`.

- [Repository and installation](https://github.com/Fu-Yilei/mdb)
- [Releases](https://github.com/Fu-Yilei/mdb/releases)
- [SniffCell repository](https://github.com/Fu-Yilei/SniffCell)
