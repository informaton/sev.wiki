The SEV is a sleep analysis tool.  It is written in MATLAB and it is not for everyone.  


## Is it for you?

### Yes
You have European Data Format sleep studies.

You want a platform to quickly prototype your own algorithms with some visual feedback and base code set to handle a lot of the boring housekeeping details you may find the SEV very helpful.

### Maybe Yes
You need a free piece of software for viewing European Data Format sleep studies and scoring some events (e.g. apneas).

### Maybe not
You are an engineer who prefers to roll your own code for automating sleep analysis algorithms or only have one or two studies to write code.

### No
You don't have MATLAB


## Features
Visual interface.
Batch processing for large datasets.
Validated Periodic Leg Movement detection algorithms.
Cascadeable filter toolbox for data cleaning and denoising.
Artifact detection algorithms.
Biomarker detection algorithms - validated PLM detector (using manually scored respiratory events, not provided).
Power Spectral Density processing of any and all polysomnogram channels  using MUSIC or periodogram averaging
Easy to use screen capture tools for putting into reports and manuscripts.
Text output readily formatted for manipulation in R, Excel, or more MATLAB.

# Initialization

There are several parameters that can be adjusted using the SEV interface which help with analysis.  In order to prevent having to continually set these parameters for each instance that SEV is run or trying to remember what the parameters were for a particular occasion an initialization feature was created.  At startup, SEV checks for its initialization file.  If the file does not exist then preset values are loaded.  When SEV is closed, the last set parameters be it the defaults that were loaded or values that were changed by the user, are saved to an initialization file in the same directory as the SEV program.  The values and parameters in this file are loaded into SEV on subsequent execution.  

The initialization file is overwritten (or created) each time SEV is closed. In order to keep track of which SEV parameters were used on a particular batch job, an initialization file with the batch parameters is stored in the same directory as the other batch analysis files.

![begin screen](http://www.stanford.edu/~jli17/begin_screen.PNG)
## Help
www.stanford.edu/~hyatt4/software/sev




