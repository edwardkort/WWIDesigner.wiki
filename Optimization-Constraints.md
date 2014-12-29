WWIDesigner is, at its heart, a parametric optimizer in which the parameters are various components of the woodwind instrument design, and the optimization target is the tuning accuracy of that design. These parameters might include the size and position of the tone holes, bore characteristics, or any other parameter that is part of the instrument's design model. In order to constrain the values of these parameters during the optimization process, and to yield an instrument useful by its intended audience, lower and upper bounds are defined for each parameter.

The optimizers in WWIDesigner use plugins, called objective functions, that define the design strategy to be performed by the optimizer. And there are many such strategies defined, such as:
* Vary only the tone-hole sizes
* Vary tone-hole sizes and positions
* Vary tone-hole sizes and positions, and include simple bore perturbations
* As above, but also specify that the spacing of defined groups of tone holes are uniform

Each of these strategies may be applied to different instrument types, with various number of tone holes. The associated parameters and bounds similarly proliferate.

The objective function only needs to serve two arrays of numbers to the optimizer, one each for the lower and upper bounds. The array size must match the number of parameters, and the order must be the same as the order the parameters are presented to the optimizer. This level of obfuscation is tolerable when the bounds were supplied programmatically but is impossible for the user to understand when that user is allowed to edit the bounds.

Enter the concept of a **Constraint**. A Constraint is associated with a single optimization parameter and contains:
* A description of the associated parameter
* A unit of measure for the parameter and its bounds (meters, centimeters, inches, feet, dimensionless)
* A lower bound, in the unit of measure specified
* An upper bound, in the unit of measure specified

Constraint instances are grouped into categories, and multiple categories may be grouped under one objective function. A grouping of Constraint instances is call **Constraints**.

With this bottom-up approach, Constraints are "owned" by an objective function: the Constraint instances are defined within the objective function class and are not interchangeable between objective functions (although they may be share by different MergedObjectiveFunction-derived classes). In practice, an objective function uses an instrument instance in making Constraints, to:
* Determine and set the number of tone holes
* Extract tone-hole names as part of the Constraint description
* Set the unit of measure for each Constraint

The study model (currently either whistle or NAF) also plays a role, defining the bounds for default and blank Constraints construction, which are expected to be different in each study (typically representing different instruments).

A categorical hierarchy grouping Constraints instances would then be:
number of tone holes => objective function name => study model name. As implemented under the NafStudyModel, the UI attempts to help the user in creating and selecting the appropriate Constraints for the instrument and optimizer (really the objective function) being used for a given optimization. The next paragraphs describe these UI features.

The **Options** dialog offers a new preference, the base directory for all Constraints files. The UI uses this base directory to build a file path that reflects the categorical hierarchy described above.
The UI offers 4 new menu items in the **File** menu specific to Constraints handling:
* **Open constraints...** is only enabled when the base directory is set in the **Options** dialog, and an Instrument and Optimizer are selected in the Study View. When selected, this menu item invokes an **Open** dialog set to the appropriate constraints directory. Exiting the dialog resets the "lastDirectory" value of the UI to its prior value.
* **Save-as constraints...** similarly opens a **Save** dialog in the appropriate directory. This menu item is ac