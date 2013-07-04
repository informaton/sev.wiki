### Input/Output functions

#### [loadEDF]
loadEDF[loadEDF]
Load selected channels and header information from European Data Format (.edf) files.

function [HDR, signal] = loadEDF(filename,channels)
//%[HDR, signal] = loadEDF(filename,channels)
%Loads EDF files (not EDF+ format), if only one output is specified then
%only the header information (HDR) is loaded.
%channels is a vector of the numeric signals to be loaded.  If left blank,
%then all of the channels in the EDF will be loaded.  
</syntaxhighlight>