# hmmer3
For windows, you can install hmmer fellow this [tutorial](https://www.youtube.com/watch?v=MBtbgZ7OmNM).

Possible bug: Can't find cygwin1.dll. [Solution](https://blog.csdn.net/weixin_44457768/article/details/106578202).

For other system, you can install hmmer fellow the [documentation ](http://hmmer.org/documentation.html)in HMMER.

Type `hmmscan -h` in cmd command to check install.
# Clustal Omega
Fellowing this [install tutorial](http://www.clustal.org/omega/INSTALL).

Type `clustalo -h` in cmd command to check install.

# Pfam
Pfam-A models can be downloaded in [InterPro](https://www.ebi.ac.uk/interpro/download/pfam/).
```
cd your/Pfam/database/path 
wget ftp://ftp.ebi.ac.uk/pub/databases/Pfam/releases/Pfam37.0/Pfam-A.hmm.gz
gunzip Pfam-A.hmm.gz
hmmpress Pfam-A.hmm
```
Pfam database folder should include these files: Pfam-A.hmm, Pfam-A.hmm.h3f, Pfam-A.hmm.h3i, Pfam-A.hmm.h3m,Pfam-A.hmm.h3p.

# motif information
## Matlab‐version
You can find in [NRPS-motif-Finder-matlab-version/reference_motif](https://github.com/RuolinHe/NRPS-motif-Finder/tree/main/script/NRPS-motif-Finder-matlab-version/reference_motif).
