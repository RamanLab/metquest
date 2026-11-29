MetQuest
========

[![Paper](https://img.shields.io/badge/Scientific_Reports-10.1038%2Fs41598--018--28007--7-2ea44f)](https://doi.org/10.1038/s41598-018-28007-7) [![Protocol](https://img.shields.io/badge/Protocol-Methods_Mol_Biol-b45309)](https://doi.org/10.1007/978-1-0716-5080-6_9) [![Project page](https://img.shields.io/badge/Project_page-ramanlab.github.io-ee2128)](https://ramanlab.github.io/software/metquest/)

MetQuest is a dynamic programming based algorithm for identifying all
possible pathways from metabolic networks between the source and the
target metabolites. MetQuest requires the genome-scale metabolic
reconstructions, set of seed, source and target metabolites and the
pathway length cut-off. MetQuest is compatible with Python 3 and is
OS-independent. An extensive documentation can be found [here](http://metquestdoc.readthedocs.io/).

Citation
========

If you use MetQuest in your work, please cite:

> Aarthi Ravikrishnan, Meghana Nasre, Karthik Raman (2018). Enumerating all possible biosynthetic pathways in metabolic networks. *Scientific Reports* **8**:9932. [doi:10.1038/s41598-018-28007-7](https://doi.org/10.1038/s41598-018-28007-7)

```bibtex
@article{Ravikrishnan2018Enumerating,
  author  = {Aarthi Ravikrishnan and Meghana Nasre and Karthik Raman},
  title   = {Enumerating all possible biosynthetic pathways in metabolic networks},
  journal = {Scientific Reports},
  year    = {2018},
  volume  = {8},
  pages   = {9932},
  doi     = {10.1038/s41598-018-28007-7}
}
```

**Step-by-step protocol.** A detailed walkthrough is published in *Methods in Molecular Biology*. If you followed it, please also cite:

> Pratyay Sengupta, Sandhya Vasudevan, Karthik Raman (2026). Evaluating Metabolic Support in Pairwise Microbial Communities Using MetQuest. *Methods Mol Biol* **3006**:175–190. [doi:10.1007/978-1-0716-5080-6_9](https://doi.org/10.1007/978-1-0716-5080-6_9)

The `MSI_Protocol/` folder contains the notebook and environment files for the protocol, and `MetQuest_tutorial_jupyter_notebook/` has a step-by-step tutorial.

Learn more
==========

- **Project page:** [ramanlab.github.io/software/metquest](https://ramanlab.github.io/software/metquest/): an overview, how others have used it, and related publications
- **Documentation:** https://metquestdoc.readthedocs.io/
- **PyPI:** https://pypi.org/project/metquest/
- **Lab:** [Computational Systems Biology Lab, IIT Madras](https://ramanlab.github.io/)

Authors
=======

-   [Aarthi Ravikrishnan](https://github.com/aarthi31)
-   Meghana Nasre
-   [Karthik Raman](https://github.com/karthikraman)


Acknowledgments
===============




* Indian Institute of Technology Madras grant ERP/1314/004/RESF/KARH to [Karthik Raman](https://github.com/karthikraman)
* INSPIRE fellowship, Department of Science and Technology, Government of India to [Aarthi Ravikrishnan](https://github.com/aarthi31).
* High Performance Computing Environment, P G Senapathy Centre for Computing Resources, IIT Madras
* [Initiative for Biological Systems Engineering](https://ibse.iitm.ac.in/)
* [Robert Bosch Centre for Data Science and Artificial Intelligence (RBCDSAI)](https://rbcdsai.iitm.ac.in/)

<img title="IBSE logo" src="https://github.com/RBC-DSAI-IITM/rbc-dsai-iitm.github.io/blob/master/images/IBSE_logo.png" height="200" width="200"><img title="RBC-DSAI logo" src="https://github.com/RBC-DSAI-IITM/rbc-dsai-iitm.github.io/blob/master/images/logo.jpg" height="200" width="351">


Installation
------------

Use pip3 to install metquest from
[PyPI:](https://pypi.python.org/pypi/metquest)

Via Python Package
==================

``` {.sourceCode .bash}
pip3 install metquest
```

Direct installation
===================

1.  Install [Python 3.4 or higher](https://www.python.org/downloads/)
2.  Clone this repository to your computer using `git` or [download the
    repository](https://github.com/aarthi31/MetQuest/) and decompress
    it.
3.  Navigate to the folder where metquest is downloaded and type

``` {.sourceCode .bash}
python3 setup.py install
```

(Elevated `sudo` rights may be required depending on the platform)

Required python packages
========================

1.  cobra \>= 0.11.3
2.  numpy \>= 1.14.3
3.  scipy
4.  python-libsbml
5.  networkx \>= 2.1

Input
=====

Folder whose structure is as shown:

``` {.sourceCode .text}
mainfolder/
|-Example1/
|   |-- SBML model(s) of metabolic networks # XML files of the metabolic networks(COBRA-compatible)
|   |-- seed_mets.txt       # Text file containing the seed metabolites separated by a newline
|   |-- source_mets.txt     # Text file containing the source metabolites separated by a newline
|   |-- target_mets.txt     # Text file containing the target metabolites separated by a newline
|   |-- cutoff.txt          # Text file containing the size cut-offs separated by a newline  
|-Example2/
|   ...
```

Kindly ensure that the SBML model has the field \<model id\> and the
metabolites are prefixed with the model identifiers, for instance, if
the model identifier is \'ecoli\_core\_model\', and the seed metabolite
is \'fum\_c\', the input text file should contain ecoli\_core\_model
fum\_c

Running MetQuest
================

### From command line

MetQuest can be directly run from the terminal as

``` {.sourceCode .bash}
metquest.sh <path containing the input folder>
```

Navigate to the folder where metquest is installed and type

``` {.sourceCode .bash}
python3 execute_metquest.py <path containing the input folder>
```

### From python console

``` 
>>> import metquest
>>> metquest.execute_all_codes()
```

When prompted, enter the path containing the folder with all the data files

### Running examples

In the python console, type the following

```
>>> import metquest
>>> metquest.example.run_this_example()
```

This will run the example files.
