# Aims

The aim of Ledalab is to provide a decomposition of skin conductance (SC) data into its tonic and phasic components. The decomposition results in the extraction of unsuperposed response components and thus allows for an unbisaed quantification of SCR characteristics (e.g., SCR amplitude).
Both methods assume that there is a certain intraindividual stability of the general shape of the SCR. A physiologial model of two-compartment sweat diffusion suggests that the Bateman function (bi-exponetial function) may be adequate for describing this general response shape. The shape parameters of this response are estimated inter-individually.
The current version of Ledalab (V3.x) features two EDA analysis strategies:

## Continuous Decomposition Analysis (CDA):
This method extracts the phasic (driver) information underlying EDA, and aims at retrieving the signal characteristics of the underlying sudomotor nerve activity (SNA). SC data is deconvolved by the general response shape which results in a large increase of temporal precision. Then data is decomposed into continuous phasic and tonic components (Benedek & Kaernbach, 2010b). It is the method we generally recommend for the analysis of skin conductance data. It features the computation of several standard measures of phasic EDA. Moreover, straightforward measures such as the average (or integrated) phasic driver activity are provided.

## Discrete Decomposition Analysis (DDA):
This method decomposses SC data into distinct phasic components and a tonic component by means of Nonnegative Deconvolution. The method captures and explores all intraindividual deviations of the general response shape and computes a detailed full model of all components in the entire data set (Benedek & Kaernbach, 2010a). This method is especially suited for studies of physiological models of the SCR but may be slow for large data.

Standard phasic and tonic EDA measures are computed as well.