WWIDesigner is, at its heart, a parametric optimizer in which the parameters are various components of the woodwind instrument design, and the optimization target is the tuning accuracy of that design. These parameters might include the size and position of the tone holes, bore characteristics, or any other parameter that is part of the instrument's design model. In order to constrain the values of these parameters during the optimization process, and to yield an instrument useful by its intended audience, lower and upper bounds are defined for each parameter.

The optimizers in WWIDesigner use plugins, called objective functions, that define the design strategy to be performed by the optimizer. And there are many such strategies defined, such as:
* Vary only the tone-hole sizes
* Vary tone-hole sizes and positions
* Vary tone-hole sizes and positions, and include simple bore perturbations
* As above, but also specify that the spacing of defined groups of tone holes are uniform
Each of these strategies may be applied to different instrument types, with various number of tone holes. The associated parameters and bounds similarly proliferate.

The objective function only needs to serve two arrays of numbers to the optimizer, one each for the lower and upper bounds. The array size must match the number of parameters, and the order must be the same is the order the parameters are presented to the optimizer.