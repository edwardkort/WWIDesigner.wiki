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