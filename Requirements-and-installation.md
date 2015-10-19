## Requirements

Ledalab requires [Matlab](http://mathworks.com/) or [Octave](http://www.gnu.org/software/octave/).
The GUI requires Matlab and the image processing toolbox. It is currently tested for Matlab version R2011b and R2015a, and Octave 4.0, but should also work for earlier versions.

The decomposition analysis relies on raw, unfiltered, DC recorded SC data.
The analysis (especially DDA) is time consuming and computation time (above all) corresponds to the total number of samples of the data. You can speed up the analysis by downsampling your data (sampling-rates of about 10 Hz appear sufficient) or cutting the data and keeping only relevant periods (see [preprocessing functions](preprocessing)). Moreover, you can use the [batch-mode](batch-mode) to automatically analyze all data files within a specified directory.
For the employment of DDA, artifacts have to be removed before analysis (see [preprocessing functions](preprocessing)).

## Installation

Installation is easy. Simply extract the [provided zip-file](https://github.com/ledalab/ledalab/releases) to any directory. Open Matlab and move to the Ledalab directory, where Ledalab.m should be located. Start Ledalab by typing Ledalab in the command window. All relevant directories will be added to the Matlab path automatically.
