The batch mode is activated from SEV's main menubar.

Select 'Batch>Enter batch mode' or Ctrl+B.

This brings up the SEV batch mode dialog box. The first section allows you to select the EDF directory to load the EDF batch. The "EDF Directory" button allows you to select the pathname. "Output Settings" brings up another dialog box for the naming convention, classifier format, summaries, and target output directory for output of the batch process.

The Create Channels section loads channels. You can add as many channels as you desire by pressing the "Add Channel" button. "Config" (Rules for Synthesis) brings up the Filter Toolbox, described in the Single User Mode instructions.

Event Detection and Artifact Detection allows selection of event/artifact detectors, similar to the event toolbox. 

Power Spectrum allows selection of PSD or MUSIC power spectrum.

Sample Batch Mode Output 

The batch mode will create a log file that outputs to the root pathname you supplied in the Output Settings above. It will be named '_log.txt' plus the date and time created. Information on number files the batch process was run on, event detectors run, artifact detectors run, and power spectral density run plus parameters for all. It then reports on successfully processed EDFs or errors encountered, and time needed to complete processes.