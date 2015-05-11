## Introduction

This tutorial illustrates how you can use the _Calculate tuning_ and _Graph tuning_ tools to evaluate the tuning of an instrument.
It assumes you have followed the instructions in
[Working With the Whistle Study Model](/edwardkort/WWIDesigner/wiki/Working-With-the-Whistle-Study-Model) to
[measure](/edwardkort/WWIDesigner/wiki/Working-With-the-Whistle-Study-Model#measuring-frequencies)
the tuning of your whistle, and
[calibrate](/edwardkort/WWIDesigner/wiki/Working-With-the-Whistle-Study-Model#calibrating-the-whistle-model)
the model for your instrument.
As our example, we use the sample PVC high-D whistle included with the WIDesigner release:
the instrument definition is at WhistleStudy\instruments\SamplePVC-Whistle.xml, the tuning is at
WhistleStudy\tunings\SamplePVC-tuning.xml.

## The Tuning Table

For the sample PVC whistle, The _Calculate tuning_ tool produces the table below.

![Tuning Table](/edwardkort/WWIDesigner/blob/master/WWIDesigner/images/SamplePvcTuningTable.png)

The whistle model produces three sets of information.

- For the nominal playing frequency: the expected value, from the tuning file, the predicted value from the whistle model, and the difference between the two, in cents.

- For the minimum frequency: the actual value, from the tuning file, the predicted value from the whistle model, and the difference between the two, in cents.

- For the maximum frequency: the actual value, from the tuning file, the predicted value from the whistle model, and the difference between the two, in cents.

For the sample PVC whistle, we see that most of the fmax deviations are small, with the exception of the high C#.  This indicates that the Window Height in the instrument file is set appropriately, and except for that high C#, the whistle model can accurately predict fmax.

In the upper octave, the fmin deviations are reasonably close.  For this octave, the Beta parameter in the instrument file is set appropriately, the whistle model is doing a reasonable job of predicting fmin.  For the bottom 5 notes, however, the predictions are consistently flat.  This is not a serious concern for two reasons: (1) for these notes, fmin is not as well defined, and (2) for these notes, fmin has much less influence on the nominal playing frequency than fmax.

## The Tuning Graph

For the sample PVC whistle, The _Graph tuning_ tool produces the table below.

![Tuning Table](/edwardkort/WWIDesigner/blob/master/WWIDesigner/images/SamplePvcGraph.png)
