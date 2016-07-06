# Sources for metagenomes
### HMP
HMP data was downloaded from HMP ftp server
### Chinese T2D
All the files from [Qin et al.](http://www.nature.com/nature/journal/v490/n7418/full/nature11450.html) were used.

145 files were accesed from here:
<http://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP008047>

And an additional 225 files from here:
<http://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP011011>

Each page has an option to download an accession list, which makes it easy to then automatically access all the files. In addition, the pages include a Runinfo table that contain the metadata for the files (age, sex, etc.). Unfortunately, these files do not contain the crucial information of which subjects were healthy or sick. To get the disease information I used the excel file abundance.txt [**Nicola Segata**](http://segatalab.cibio.unitn.it/). The Runinfo table could be used to translate the names of samples to a SRA sample number.

### Metahit
