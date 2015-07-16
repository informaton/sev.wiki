# Incorporating filters into SEV
Newly created event classifiers are added to the SEV by inserting a description line into the **filter.inf** file found in the _+detection_ path.  This file can be edited with MATLAB (e.g. type `edit +filter/filter.inf` from MATLAB's console window when in SEV's working directory) or any text editor.  

The first line should not be changed and contains the header, or descriptive fields that must be entered for each event detection algorithm that will be used by SEV.  

`#MATLAB_filename   Label Number_of_channels_required Dialog_name Batch_mode_score`

For example, 

filter_scale filter_scale 0 plist_editor_dlg FilterScale

Each following row describes how an event detector is viewed and handled by SEV.

Once the fields have been entered, save the file and then run SEV's event detection toolbox and select your new algorithm to see your updates.  