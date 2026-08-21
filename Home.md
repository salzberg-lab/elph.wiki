# ELPH<br>Estimated Locations of Pattern Hits

<img src="elph.gif" data-align="CENTER" width="220" height="80" />

## Overview

ELPH is a general-purpose Gibbs sampler for finding motifs in a set of DNA or protein sequences. The
program takes as input a set containing anywhere from a few dozen to thousands of sequences, and
searches through them for the most common motif, assuming that each sequence contains one copy of
the motif. We have used ELPH to find patterns such as ribosome binding sites (RBSs) and exon
splicing enhancers (ESEs). See below for instructions on downloading the complete system, including
source code.   

## System requirements

ELPH is released as source code and was tested on Linux RedHat 6.x+, Sun Solaris, and Alpha OSF1,
but should work on any Unix system.

## Obtaining ELPH

This software is  
<a href="https://opensource.org/">OSI Certified Open Source Software<img src="https://upload.wikimedia.org/wikipedia/commons/c/c0/Osi_standard_logo.png" alt="OSI Approved" width="60"></a>

To download and compile the ELPH system, just run
```
git clone https://github.com/salzberg-lab/elph.git
cd elph/sources
make
```

A directory named `elph/` will be created which contains the `elph` executable, training data sets, and other supporting files.

## Documentation

A basic user [manual](manual) for ELPH is available [here](manual).

# Contact Information

Please email [mpertea@jhu.edu](mailto:mpertea@jhu.edu) for questions.

## Acknowledgements

**The project is supported in part by [NSF](https://www.nsf.gov/) Award MCB-0114792, 
"[Arabidopsis 2010: Pre-mRNA Splicing Signals in Arabidopsis](https://www.life.umd.edu/labs/mount/2010-splicing/)".**
	
