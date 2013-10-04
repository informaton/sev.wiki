#Description
The PLM calculator uses a variable noisefloor and triple amplitude threshold to locate AASM 2007 defined leg movements which can be later consolidated into periodic leg movements.
#Channels Used

 - LAT/RAT - The first channel is a leg EMG
 - ECG - Second channel is optional, but required if filter_with_anc is 1..
#Settings

 - Filter with anc – {0, 1} : 0 means not to filter with adaptive noise cancellation;  1 means to adaptively remove the reference channel. 
 -Min_duration_sec – default 0.5

Average power window – default 20

Merge within sec – default 2. This is when there are two LMs within a window and the program counts them as one

Use summer – toggle 0/1. small LMs will be amplified

Median removal – toggle 0/1. Looks at “density” of LMs

