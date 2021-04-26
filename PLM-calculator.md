# Description
The PLM calculator uses a variable noisefloor and triple amplitude threshold to locate AASM 2007 defined leg movements which can be later consolidated into periodic leg movements.
#Channels Used

 - LAT/RAT - The first channel is a leg EMG
 - ECG - Second channel is optional, but required if filter_with_anc is 1.

# Normal operation
In the Event Toolbox under the PLM Calculator menu, there is the option of synthesizing a new channel for the PLM calculator output, or assigning the events to an existing channel.

Open the filter toolbox and choose "anc_rls1 filter" to apply to the LAT/RAT channel, with ECG as reference channel. Alternatively, do not filter beforehand, and under Settings in the Event Toolbox, toggle "filter with anc" on (1).


# Adjustable Settings

- Filter with anc – {0, 1} : 0 means not to filter with Adaptive Noise Cancellation;  1 means to adaptively remove the reference channel. 
- Min_duration_sec – {default 0.5} : 
- Average power window – {default 20} :
- Merge within sec – {default 2} : This denotes the window size around when two LMs are merged and counted as one
- Use summer – {0, 1} : Toggles off and on a 2 sample summer that increases signal to noise ratio
- Median removal – {0, 1} : Looks at “density” of LMs

# Contextmenu options
A contextmenu can be activated with additional options after PLM calculator completes.  Use the mouse to activate this contextmenu by right-clicking the label _plm_calculator_ which appears on the left hand side of SEV's main view window.

The following menu options are available:
- _Next event epoch_ – takes you directly to the next event
- _Previous event epoch_ – takes you directly to the previous event
- _Delete event_ – delete all of the events
- _Rename event_ – Allows you to rename the event something other than _plm_calculator_.
- _Show histogram_ – histogram on bottom left shows counts of events divided among sleep stages
- _Summary statistics_ – shows count statistics in tabular form: count, count/hr, duration (sec), duration index (sec/hour), pct count; all, stages 1-5
- _Export to workspace_
- _Change color_ - Select a different color for displaying the events.
- _Parameter_ – changes parameter that labels events: median (default), rms, abs amplitude, dur sec, density, auc, low uV, high uV, HR min, HR max, HR lead, HR lag, HR delta, HR run, HR slope, none
- _Update_ – pops up properties for PLM calculator to adjust and rerun the PLM calculator output with different parameter settings (see [Settings](#adjustable-settings)).

