Event detector .m files should be saved to the <i>+detection</i> directory in the SEV's root installation path.  Currently, the file name is prefixed with <i>detection_</i> and followed by the detection name.  For example, the filename containing SEV's PLM calculator is <i>detection_plm_calculator.m</i>.  Information about the detection method must be entered in the <i>detection.inf</i> file, which can be edited with MATLAB or any text editor.  More will be said about this later.


#Event Detector Prototype
The SEV prototype for any MATLAB based pattern recognition classifier (i.e. an event detection algorithm) is as follows

`function detectStruct = detection_funcname(signal_data, optional_params, stageStruct)`

where <i>funcname</i> should be replaced with the actual filename (sans .m) or equivalently the detector name.  

## signal_data
<b><i>signal_data</i></b>  is either a vector of one polysomnography recording, or a cell containing two or more vectors of polysomnogram recordings.  Many event detection algorithms require only one channel for processing, while others (like the PLM calculator) require additional channels for reference cleaning or context.

The PLM calculator's prototype is

`function detectStruct = detection_plm_calculator(channel_cell_data, optional_params, stageStruct)`

The leg EMG data is found in <i>channel_cell_data{1}</i> and the reference ECG data is in <i>channel_cell_data{2}</i>.

## optional_params
Developers can choose to allow users (to include themselves) to adjust certain parameters of their algorithm if they wish.  This can be helpful during development process where some fine tuning is needed on the fly or where a variety of parameter choices may be acceptable under possible settings (e.g. wavelet based methods with different kernel choices).  
<i>optional_params</i> is an optional argument, which is either empty, or is a struct whose fields may be adjusted by the user and accessed within the event detection .m file.  Event detection specific parameters are saved in a .plist (xml-based) file in order to retain user preferences.

The following code is taken from <i>detection_artifact_hp_20hz.m</i> and is shown here as an example of how to define which parameters will be available to users through SEV's graphical interface, and how their default values are set. 

    if(~isempty(optional_params))
        params = optional_params;
    else
        pfile = strcat(mfilename('fullpath'),'.plist');    

        if(exist(pfile,'file'))
            params = plist.loadXMLPlist(pfile);

         else
             params.scale_factor=1.5;
             params.rms_short_sec=2;
             params.rms_long_min=5;
             params.additional_bufer_sec = 1; 
             params.merge_within_sec = 5;        
             plist.saveXMLPlist(p**file,params);
         end
     end

If optional parameters are passed in, then the code stores them in the <i>params</i> variable.

    if(~isempty(optional_params)
        params = optional_params;


Otherwise, SEV checks to see if a .plist file exists which will holds the last used parameter settings, and loads them if the file exists.  The file is the same name as detection .m file, but with the .m extension replaced by .plist (this is done automatically with the strcat and mfilename('fullpath') calls:

`else
    pfile = strcat(mfilename('fullpath'),'.plist');    
    if(exist(pfile,'file'))
        params = plist.loadXMLPlist(pfile);
`

If no file is found, then default parameter fields are added with corresponding values, and then these are saved to the .plist file for future reference, as such:

    else
        params.scale_factor=1.5;
        params.rms_short_sec=2;
        params.rms_long_min=5;
        params.additional_bufer_sec = 1; 
        params.merge_within_sec = 5;
        
        plist.saveXMLPlist(pfile,params);
    end

### Troubleshooting
If you have added or removed a params field and a .plist file already exists, you will need to delete the .plist file and run the detection .m file again.  For example, if I decide that I no longer want to give the user the option to change <i>additional_buffer_sec</i>, and remove it from the above snippet in  <i>detection_artifact_hp_20hz.m</i>, then I should next delete <i>detection_artifact_hp_20hz.plist</i> from the <i>+detection</i> directory before running the event detector in the SEV.
##stageStruct