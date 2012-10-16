NafOptimizationRunner (under com.wwidesigner.gui) is a proof-of-concept of both the implemented core engine and the JIDE libraries as the basis of a stand-alone GUI application. As implemented, it supports:
* Opening instrument and tuning XML files
* Editing of the above XML files
* Selecting a subset of the above files to calculate expected tuning
* Selecting various optimizers for creating optimized instruments
* Using those optimized instruments to calculated expected tuning and saving them for future use

### Prerequisites for Use ###
1. Sync to the github master
1. Install the JIDE and JDAF libraries as indicated in .classpath

You may run NafOptimizationRunner either as a Java application within Eclipse or by creating an executable jar file (File/export in Eclipse).

### Using the Application ###
1. Files (instrument and tuning XML) must be opened for use
1. After the first use, the program will "remember" both the most recent files used and the directory used to open files
1. Open at least one instrument and one tuning file. The program will parse and validate those files, putting them in the appropriate branch of the Study tree
1. In the Study tree, click on (select) one instrument, one tuning file, and one Instrument calculator (the UI will enforce singe selection of each). 
1. The "Tool/Calculate tuning" menu item will now be active. Clicking on the menu item will create an InstrumentTuningTable sited in the upper left corner of your display. Each click of the menu item will make a new frame, but you will need to move the top one to see the ones below
1. Select an optimizer and a constraint set in the Study view
1. The "Tool/Optimize instrument" menu item will now be active. Clicking on the menu item will perform the specified optimization. A new instrument will be created in the main window and added to the Study view. The Console view will also reflect output from System.out and System.err.
1. Select the new instrument (called Untitled?) in the Study view and click "Tool/Calculate tuning" to see how will we did.

Other things you can do include:
* Edit, in place, any of the instrument and tuning files in the main window. Those edits will be used in subsequent calculations (tuning and optimization) without having to do a save.
* Play with toggling the visibility of the Study and Console views
* Play with docking and undocking the Study and Console views
* Observe that unpredictably the optimizer will generate bogus solutions

### Next Steps ###
* You will notice that the constraints (lower and upper bounds, and hole groupings) are hard wired. It is now time to define structures that allow user interaction with such data
* Add progress bars to the application
* Make editors/viewers so that the user does not have to interact with XML
* Add utilities for creating starting instrument and tuning files based on criteria.
* Add other instruments (optimizers and constraint sets)

### Overall Impressions ###
Ok, I'm pretty stoked! I intend to use the application, over the next several days, to design real instruments.

The JDAF library has a fairly steep learning curve. But you will notice that there are very few lines of UI code that I had to write to create the application. I think that it is worth moving forward with JDAF until/if we seriously bump our heads.