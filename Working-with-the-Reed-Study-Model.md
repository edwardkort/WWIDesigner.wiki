## Introduction

The Reed Study Model models the playing frequencies of single and double reed woodwinds with toneholes.  It can also model a limited set of lip reed instruments with or without toneholes, such as didgeridoos, cornetts and serpents.  As yet, WIDesigner cannot model instruments with valves, crooks or slides, such as trumpets and trombones.  At present, the reed model is still a prototype; we need more empirical data before we can be sure the model predicts the behaviour of real instruments.

This page covers two basic concepts:

- [Measuring Frequencies](#measuring-frequencies)
- [Calibrating the Reed Model](#calibrating-the-reed-model)

An additional tutorial discusses
[[evaluating an instrument design|Evaluating-Instruments-with-the-Tuning-Table-and-Tuning-Graph]],
using [[tuning tables|Evaluating-Instruments-with-the-Tuning-Table-and-Tuning-Graph#the-tuning-table]]
the reed model generates.
The [[reed study model provides a number of optimizers|Optimizers-in-the-reed-study-model]]
for optimizing instrument designs.

## Measuring Frequencies

For each note, the reed model works with two different frequencies:

**Target frequency** or **expected frequency** is the frequency you want the note to play at, such as A4 = 440 Hz.  This number goes in the "Frequency" column, or &lt;frequency&gt; tag, of your tuning file.

**Nominal playing frequency** is the frequency that the instrument produces for the note under normal playing conditions.  To calibrate the reed model, you will put measured playing frequencies in the "Frequency" column, or &lt;frequency&gt; tag, of a tuning file.

## Calibrating the Reed Model

The reed model uses two calibration factors, referred to as alpha and beta.  As yet, we do not have a connection between the mouthpiece geometry and these factors, but we do expect them to be constant for a given mouthpiece over a range of instrument geometries and playing frequencies.

You can use the procedure below to calibrate the reed model
for a specific instrument, even while it is under construction.
For double reeds, the calibration parameters of a reed and staple should remain the same
if you move the reed and staple to a different instrument.
On the other hand, the individual player may influence the calibration parameters.

1. Measure the playing frequency for each note through
the range of the instrument.  Even before drilling the holes, or
cutting the tube to final length, you can measure the harmonics of the
bell note.  Save these measured frequencies in a tuning file.

1. Measure the current dimensions of the instrument, and save them in an
instrument file.  

1. Select the instrument and tuning files in the WIDesigner Study panel.
Select [["1. Reed Calibrator"|Optimizers-in-the-Reed-Study-Model#1-reed-calibrator]]
in the Optimizer branch of the Study panel.

1. Run _Tool-->Optimize instrument_ to generate a new instrument.
Alpha and beta for this new instrument minimize the deviation
between the measured frequencies, and the predictions
of the reed model.  Transfer the alpha and beta parameters to your original
instrument definition.
