Ledalab imports various data formats. It imports data from
- Varioport
- Cassy Lab, and
- BioPac (native and Matlab export)
- BioTrace
- Vitaport
- PortiLab
- PsychLab
- Vision Analyzer (Matlab export)
- text files

Here you find an [example text file (Type 1)](https://raw.githubusercontent.com/ledalab/sampledata/master/textfile_type1.txt) and [an example Matlab file](https://github.com/ledalab/sampledata/raw/master/ledalab_matlab.mat), which illustrate the required data organization in these formats.
The Ledalab import functionality shall be continuously extended. If you have Matlab-functions at hand which import file formats currently not included in Ledalab, your are invited to share them. These functions may then be added to the Ledalab import functionality and will become accessable via the Ledalab menu in upcoming versions.
For BioPac, you can use either a single event/marker-channel which features different marker-types, or you can use multiple event/marker-channels each representing one event-type. The channels can be selected automatically (if labelled GSR/EDA/SC or EVENT) or manually. 