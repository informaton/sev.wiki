SEV has two modes of operation:

#  - Single Study Viewing

To start the SEV, make sure MATLAB is in the directory where sev.m is located. Type "sev" in the command line.

## Loading an EDF

Load the EDF of your choice by going to File>Load EDF in the drop down menu. Alternatively, type "Ctrl-L".
This brings up a list of channels. Check the box(es) of channels you wish to display.

## SEV main display window options

Window: Select window of time to display, from 1 sec - 2 hr to entire study. Also can select various sleep stages (display only Stage 2 sleep).

Right-clicking in the SEV display brings up a pop-up menu. 

Align channels: spaces the channels evenly along the vertical axis

Center here: centers the graph at the timepoint selected by the mouse pointer

Minor grid: Toggles on/off minor gridlines

Major grid: Toggles on/off major gridlines

Pop out: Creates MATLAB figure of display
 (MATLAB figure toolbox is available in this window.)

Event toolbox: Opens Event Toolbox

## Using plm calculator

Settings

Filter with anc – toggle 0/1. 

Min_duration_sec – default 0.5

Average power window – default 20

Merge within sec – default 2. This is when there are two LMs within a window and the program counts them as one

Use summer – toggle 0/1. small LMs will be amplified

Median removal – toggle 0/1. Looks at “density” of LMs

### Filter toolbox
Use anc_rls1 filter with ECG as reference channel

### Right clicking on channel graph directly:

Resize – use mouse wheel to size graph vertically

Use default size – snaps selected graph back to default size

Move – mouse up and down to desired position, click to release graph

Add reference lines- Adds dotted reference lines above and below baseline. Dialog box allows you to select voltage, zero will remove lines

Change color – Dialog box to choose desired color

Hide – Hides channel

Align channel – spaces channels evenly along vertical axis

Duplicate – creates a duplicate of selected channel

Copy epoch to clipboard

Export channel to workspace – saves channel to workspace variable

Show PSD

Show MUSIC

Epoch statistics – shows table of median, mean, avg power, rms, variance, standard deviation, entropy

### Right-clicking on “plm_calculator” label on the left hand side
Next event epoch

Previous event epoch – takes you directly to the next/previous event

Delete event – deletes channel

Rename event – renames channel

Show histogram – histogram on bottom left shows counts of events divided among sleep stages

Summary statistics – shows count statistics in tabular form: count, count/hr, duration (sec), duration index (sec/hour), pct count; all, stages 1-5

Export to workspace

Change color

Parameter – changes parameter that labels events: median, rms, abs amplitude, dur sec, density, auc, low uV, high uV, HR min, HR max, HR lead, HR lag, HR delta, HR run, HR slope, none

Update – pops up properties for PLM calculator




#  - [Batch Mode](batch_mode_instructions)