Event detector .m files should be saved to the <i>+detection</i> directory in the SEV's root installation path.  Currently, the file name is prefixed with <i>detection_</i> and followed by the detection name.  For example, the filename containing SEV's PLM calculator is <i>detection_plm_calculator.m</i>.  Information about the detection method must be entered in the <i>detection.inf</i> file, which can be edited with MATLAB or any text editor.  More will be said about this later.


#Event Detector Prototype
The SEV prototype for any MATLAB based pattern recognition classifier (i.e. an event detection algorithm) is as follows

`function detectStruct = detection_funcname(signal_data, optional_params, stageStruct)`

where <i>funcname</i> should be replaced with the actual filename (sans .m) or equivalently the detector name.  

 ##signal_data
__signal_data  is either a vector of one polysomnography recording, or a cell containing two or more vectors of polysomnogram recordings.  Many event detection algorithms require only one channel for processing, while others (like the PLM calculator) require additional channels for reference cleaning or context.

The PLM calculator's prototype is
'function detectStruct = detection_plm_calculator(channel_cell_data, optional_params, stageStruct)'

The leg EMG data is found in __channel_cell_data{1} and the reference ECG data is in __channel_cell_data{2}'.

##optional_params

##stageStruct
