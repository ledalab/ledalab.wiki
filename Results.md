## Event-related Analysis:

Select *Results - Export event-related activation*. You can define a response window (e.g., 1 to 4 seconds after the event) and a minimum amplitude threshold (e.g., 0.01 muS). All SCRs meeting these criteria are considered when calculating event-related phasic parameters for each single event.

This analysis can be exported to Matlab, Text, or Excel.

Description of event-related variables:


| Variable<br> (Labels used in exported files) | Description |
|----------------------------------------------|-------------|
| **Event data** |                                           |
| Event.nr       | Sequence number of event/marker           |
| Event.nid      | Numerical ID of event                     |
| event.name     | Optional name or decription of event      |
| Event.ud       | Optional userdata associated with event   |
| **Continuous Decomposition Analysis (CDA)** | **(Extraction of Continuous Phasic/Tonic Activity based on Standard Deconvolution)** |
| CDA.nSCR       | Number of significant (= above-threshold) SCRs within response window (wrw) |
| CDA.Latency    | Response latency of first significant SCR wrw \[s\]                         |
| CDA.AmpSum     | Sum of SCR-amplitudes of significant SCRs wrw (reconvolved from corresponding phasic driver-peaks) \[muS\] |
| CDA.SCR        | Average phasic driver wrw. This score represents phasic activity wrw most accurately, but does not fall back on classic SCR amplitudes \[muS\] |
| CDA.ISCR       | Area (i.e. time integral) of phasic driver wrw. It equals SCR multiplied by size of response window \[muS\*s\] |
| CDA.PhasicMax  | Maximum value of phasic activity wrw \[muS\] |
| CDA.Tonic      | Mean tonic activity wrw (of decomposed tonic component) |
| **Discrete Decomposition Analysis (DDA)** | **(Extraction of Discrete Phasic/Tonic Components based on Nonnegative Deconvolution)** |
| DDA.nSCR       | Number of significant (= above-threshold) SCRs within response window (wrw) |
| DDA.Latency    | Response latency of first significant SCR wrw \[s\] |
| DDA.AmpSum     | Sum of SCR-amplitudes of significant SCRs wrw (recomposed from corresponding phasic driver-peaks/overshoot) \[muS\] |
| DDA.AreaSum    | Sum of SCR-area of significant SCRs wrw (recomposed from corresponding phasic driver-peaks/overshoot) \[muS\] |
| DDA-Tonic      | Mean tonic activity wrw (of decomposed tonic component) |
| **Standard trough-to-peak (TTP) or min-max analysis**|
| TTP.nSCR       | Number of significant (= above-threshold) SCRs within response window (wrw) |
| TTP.AmpSum     | Sum of SCR-amplitudes of significant SCRs wrw \[muS\] |
| TTP.Latency    | Response latency of first significant SCR wrw \[s\] |
| **Global Measures** | |
| Global.Mean    | Mean SC value within response window (wrw) |
| Global.MaxDeflection | Maximum positive deflection wrw |

Mind: The event-related analysis will either include CDA or DDA measures (dependent on your analysis); but in any case classic TTP and Global measures are included so that they can be compared with CDA/DDA measures

## Export SCR-List:

Select *Results - Export SCR-List*. in order to export all SCR-onsets and amplitudes of above-threshold SCRs
 The results can be exported to Matlab, Text, or Excel. Export to mat or xls is recommended as it includes results of CDA (DDA) and TTP.