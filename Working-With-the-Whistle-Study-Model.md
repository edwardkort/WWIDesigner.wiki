## Introduction

The Whistle Study Model models the playing frequencies of whistles and other keyless fipple flutes.  In keeping with the discussion at [Tuning Winds](/edwardkort/WWIDesigner/wiki/Tuning-Winds), it predicts a minimum and maximum playing frequency for each note along with a nominal playing frequency.

## Measuring Frequencies

For each note, the whistle model works with four different frequencies.

**Maximum frequency** is the frequency of the _highest_ steady pitch that you can play for the note before it breaks into the next register.  This number goes in the "Max Freq" column, or &lt;frequencyMax&gt; tag, of your tuning file.

**Minimum frequency**, in the second register and higher, is the frequency of the _lowest_ steady pitch that you can play before it drops down into a lower register.  In the lowest register, "minimum frequency" is not well defined: generally speaking, it would be the lowest steady pitch that sounds like a musical note rather than wind noise.  This number goes in the "Min Freq" column, or &lt;frequencyMin&gt; tag, of your tuning file.

**Target frequency** or **expected frequency** is the frequency you want the note to play at, such as A4 = 440 Hz.  This number goes in the "Frequency" column, or &lt;frequency&gt; tag, of your tuning file.

**Nominal playing frequency** is the frequency that the whistle produces for the note under normal playing conditions.  This is the frequency that [Flutini](http://www.novasession.org/Flutini/) aims to capture.  To predict the nominal playing frequency, the whistle model assumes that you will steadily increase the air velocity in the windway as you go from the lowest note on the instrument to the highest.  The [blowing level](/edwardkort/WWIDesigner/wiki/WIDesigner-Options#blowing-level) parameter in the [WIDesigner Options](/edwardkort/WWIDesigner/wiki/WIDesigner-Options) provides some control over the start and end points of this steady increase.
