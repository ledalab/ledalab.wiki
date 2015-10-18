The batch-mode is intended to analyze larger amounts of data automatically. It will simply be run from the Matlab command window. The basic idea is to apply Ledalab to a directory of data files and just handing over some settings. All data files in directory will then be processed one after the other, which can be run unattendedly. Finally, the batch-mode also generates a protocol.mat containing the main settings and outcomes of the batch analysis.

In the batch-mode you just have to define a target directory; further settings are optional. All settings that can not be specified explicitly will be set the way they were set the last time when using Ledalab (saved in personal settings).
After processing all files will be saved (i.e., overwritten) to the target directory. So you may want to have a copy of you raw data before analyzing them in batch-mode.


    Ledalab('P:\EDA_Data\', 'open', 'biotrace', 'downsample', 2, 'analyze','CDA', 'optimize',4, 'export_era', [1 4 .01 3])

... imports all Biotrace files from directory `P:\EDA_Data\`, `downsample`s them by factor `2` (e.g. from 32 Hz to 16 Hz), `analyze`s them by means of `CDA` (`optimize`s the parameters with of `4` initial values), `export`s the event-related data (for a response window of `1` to `4` sec after each marker, with an SCR amplitude threshold of `.01` muS) to Excel-result files (`3`) and saves them to Ledalab files (including data and analysis).

Overview of settings and respective options:

### open

Defines what file type to open.

Parameter: one of `biotrace`, `biopac`, `biopacmat`, `cassylab`, `leda`, `varioport`, `visionanalyzer`, `vitaport`, `portilab`, `psychlab`, `mat`, `text` (Type 1), `text2` (Type 2)

Default: `leda`

### filter

Apply low-pass Butterworth filter with given settings, e.g. [1 5] for a 1rst order low-pass filter with 5Hz cutoff.

Parameter: `[filter_order, lower-cutoff frequency]`

Default: no filter

### downsample

Downsampling of data by a given factor (>2)

Default: 0

### smooth

Perform data smoothing using a smoothing type (one of `mean` (moving average), `hann` (hanning window), `gauss` (gauss window), `adapt` (adaptive smoothing using gauss) and a window width in samples.

Parameter: `{type, width}`

### analyze

Type of [Decomposition Analysis](Aims), either `DDA` or `CDA`.

### optimize

Number of different sets (1-6) of initial values to be considered in optimization.

Default: 2

### export_era

Export event-related activation after events within a window from `respwin_start` to `respwin_end` (in seconds) with a minimum amplitude threshold given in `amp_threshold` (in muS).

The optional filetype can be one of `1` (Matlab file = default), `2` (Text file), `3` (Excel file)

Parameter: `[respwin_start respwin_end amp_threshold (filetype)]`

### export_scrlist

Export all detected skin conductance responses above `amp_threshold` (in muS).

The optional filetype can be one of `1` (Matlab file = default), `2` (Text file), `3` (Excel file)

Parameters: `[amp_threshold (filetype)]`

### overview

Save a graph of the decomposition result as specified filetype.

Parameter: one of `0` (no overview is saved), `1` (tiff), `2` (png)