## Introduction
WIDesigner is a Java application to assist the design of woodwind instruments.  In its current version, it calculates instrument dimensions to provide optimum tuning accuracy over the range of an instrument.  At present, it supports only fipple flutes, but we hope to add transverse flutes and reeds in the near future.

WIDesigner supports two "Study Models". The **NAF Study Model** predicts a nominal playing frequency for each note, and offers geometry models suited for the design of Native American Flutes.  The **Whistle Study Model** predicts a minimum and maximum playing frequency for each note along with a nominal playing frequency, and offers a simpler set of geometry models. [WIDesigner Options](/edwardkort/WWIDesigner/wiki/WIDesigner-Options) describes how to choose a study model, and set other WIDesigner parameters. [WIDesigner Video Tutorials](/edwardkort/WWIDesigner/wiki/WIDesigner-Video-Tutorials) provides links to YouTube videos describing how to use the program.

See the [Bibliography](/edwardkort/WWIDesigner/wiki/Bibliography) for published work describing the acoustic models in WIDesigner.

## Data Files
WIDesigner stores three types of data in XML files.  Users can display and edit each type of file either using the WIDesigner GUI panels, or directly as XML.  Users can open one or more files of each type.  WIDesigner displays the open files of each type in the left-hand **Study** panel.  Users select specific files to work with from the Study panel.

**Instrument** files record the description and geometry of an instrument, including the number of holes and their size and positions.

**Tuning** files record the tuning of notes in the scale of an instrument for specific note fingerings.  In general, the playing frequencies in a tuning file represent the targets of a properly tuned scale.  For the whistle study model, the tuning file can also store measured minimum and maximum playing frequencies of a specific instrument. 

**Constraint** files record upper and lower bounds to be placed on each geometry dimension when optimizing an instrument design.

## Modeling Instrument Tuning
Once the user selects an instrument and tuning, WIDesigner offers the following tools on the Tool menu to model instrument behaviour.   In general, each tool displays results in a new pop-up window, but does not shift focus to that window. 

*Tool-->Calculate tuning* displays an instrument tuning table in a new window, comparing predicted and target tuning.  The NAF study model displays only playing frequencies.  The whistle study model displays playing frequencies, along with minimum and maximum frequencies for each note.

*Tool-->Graph tuning* displays a graph of instrument impedance vs. frequency for the notes in the tuning.  This tool is most useful with the whistle study model.

*Tool-->Sketch instrument* displays a scaled diagram of the current instrument.

## Optimizing Instruments
For each study model, WIDesigner offers a set of instrument optimizers, displayed on the Study panel.
Select an optimizer in the Study tree, and use *Tool-->Optimize instrument* to run the specified optimization. A new instrument will be created in the main window and added to the Study tree. The Console panel displays the outcome of the optimization.

Select the new instrument (called Untitled*n*) in the Study tree and click *Tool-->Calculate tuning* or *Tool-->Graph tuning* to model the optimized instrument.

To compare the optimized instrument with the original, select the original instrument in the Study panel and the optimized instrument in the editor pane, and click on *Tool-->Compare instruments*.
