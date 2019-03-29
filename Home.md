Welcome to the wiki of the C3S Data Rescue Quality Control tools.

This is a collection of tools that were developed to assist climate data rescuers in the quality control of digitized instrumental observations from weather stations.

## Getting started
The tools are organized in a R package (`dataresqc`). Therefore, the free software R (>= 3.1.2) is required. You can download R [here](https://www.r-project.org/).

### Install the package
The easiest way to install `dataresqc` is by using the library `devtools`. If you have not done it already, you can install `devtools` from the R command line by typing:

    > install.packages("devtools")

You can then install C3S-QC with:

    > devtools::install_github("c3s-data-rescue-service/dataresqc")

After the installation is complete, you can load `dataresqc` with:

    > library(C3S-QC)

At this point, several useful functions will be available to you to analyze and flag your data. In this wiki you will find one page for each function (see panel on the right). Moreover, each function has a built-in documentation that you can call from the R command line by writing `?` followed by the name of the function. You can also [download](https://github.com/C3S-Data-Rescue-Lot1-WP3/C3S-QC/raw/master/data-raw/C3S-QC.pdf) all the documentation as a pdf.

### Data format
The package `dataresqc` reads and write the standard data format defined by the C3S Data Rescue Service, called the [Station Exchange Format](https://github.com/C3S-Data-Rescue-Lot1-WP3/SEF/wiki) (SEF). You can use the function [write_sef](https://github.com/c3s-data-rescue-service/dataresqc/wiki/write_sef) to convert your data into SEF. The main purpose of the SEF is to facilitate data and metadata exchange, therefore its use is strongly recommended if you plan to share your data with the scientific community.

If you do not want to use the SEF, all functions can also read R data frames with the structure described in the documentation of each function.
