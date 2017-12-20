# Description
The PLM calculator uses a variable noisefloor and triple amplitude threshold to locate AASM 2007 defined leg movements which can be later consolidated into periodic leg movements.
#Channels Used

 - LAT/RAT - The first channel is a leg EMG
 - ECG - Second channel is optional, but required if filter_with_anc is 1.

# Normal operation
In the Event Toolbox under the PLM Calculator menu, there is the option of synthesizing a new channel for the PLM calculator output, or assigning the events to an existing channel.

Open the filter toolbox and choose "anc_rls1 filter" to apply to the LAT/RAT channel, with ECG as reference channel. Alternatively, do not filter beforehand, and under Settings in the Event Toolbox, toggle "filter with anc" on (1).


# Settings

 - Filter with anc – {0, 1} : 0 means not to filter with Adaptive Noise Cancellation;  1 means to adaptively remove the reference channel. 
 -Min_duration_sec – {default 0.5} : 

Average power window – {default 20} :

Merge within sec – {default 2} : This denotes the window size around when two LMs are merged and counted as one

Use summer – {0, 1} : Toggles off and on a 2 sample summer that increases signal to noise ratio

Median removal – {0, 1} : Looks at “density” of LMs

### Right-clicking on “plm_calculator” label on the left hand side
Next event epoch

Previous event epoch – takes you directly to the next/previous event

Delete event – deletes channel

Rename event – renames channel

Show histogram – histogram on bottom left shows counts of events divided among sleep stages

Summary statistics – shows count statistics in tabular form: count, count/hr, duration (sec), duration index (sec/hour), pct count; all, stages 1-5

Export to workspace

Change color

Parameter – changes parameter that labels events: median (default), rms, abs amplitude, dur sec, density, auc, low uV, high uV, HR min, HR max, HR lead, HR lag, HR delta, HR run, HR slope, none

Update – pops up properties for PLM calculator

