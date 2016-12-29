## Introduction
This page summarizes the optimizer tools that the reed study models provides.  Each optimizer varies specific aspects of the instrument geometry, to produce an instrument that plays as close as possible to the selected tuning.  The reed study models currently support the optimizers listed below.  A number of these optimizers appear in two versions, a normal version for making local refinements to a near-optimal instrument, and a global version for finding a global optimum in the entire search space.

- [[Reed Calibrator|Optimizers-in-the-Reed-Study-Model#01-reed-calibrator]]
- [[Hole Size Optimizer|Optimizers-in-the-Reed-Study-Model#03-hole-size-optimizer]]
- [[Hole Spacing Optimizer|Optimizers-in-the-Reed-Study-Model#04-hole-spacing-optimizer]]
- [[Hole Size+Spacing Optimizer|Optimizers-in-the-Reed-Study-Model#05-hole-sizespacing-optimizer-14-global-hole-sizespacing-optimizer]] (local and global)
- [[Conical Bore Optimizer|Optimizers-in-the-Reed-Study-Model#06-conical-bore-optimizer]]
- [[Bore Diameter Optimizer|Optimizers-in-the-Reed-Study-Model#07-bore-diameter-optimizer]]
- [[Bore Point Position Optimizer|Optimizers-in-the-Reed-Study-Model#08-bore-point-position-optimizer]]
- [[Bore Point Optimizer|Optimizers-in-the-Reed-Study-Model#09-bore-point-optimizer-15-global-bore-point-optimizer]] (local and global)
- [[Hole and Conical Bore Optimizer|Optimizers-in-the-Reed-Study-Model#10-hole-and-conical-bore-optimizer]]
- [[Hole and Bore Diameter Optimizer|Optimizers-in-the-Reed-Study-Model#11-hole-and-bore-diameter-optimizer-16-global-hole-and-bore-diameter-optimizer]] (local and global)
- [[Hole and Bore Point Position Optimizer|Optimizers-in-the-Reed-Study-Model#12-hole--bore-position-optimizer]]
- [[Hole and Bore Point Optimizer|Optimizers-in-the-Reed-Study-Model#13-hole--bore-point-optimizer-17-global-hole--bore-point-optimizer]] (local and global)

Unless specified below, optimizers minimize the difference in cents between the target frequency and the frequency predicted by the reed model, for all notes in the tuning file that have a target frequency.  When optimizing the tuning of more than one note, the optimizer minimizes the sum of the squares of the differences (multiplied by any optimization weights).

The reed study model offers a number of options for optimizing the bore profile.
The bore profile optimizations, in particular, tend to be difficult for optimizers.
The standard (local) optimizers work well refining an instrument design from a reasonable initial geometry.
However, the success of the local optimizers can be highly dependent on the initial instrument geometry.
A local optimizer may find a local optimum close to the initial geometry, missing a much better global optimum that is farther away.  

If you do not have a reasonable initial geometry, or want to find the best solution over the entire search space, use the global version of the optimizer.  The global optimizers may take considerably more time than the local versions.  Global optimizers do not use the initial geometry, but success can be highly dependent on the constraints used.  You should generally reduce the constraint bounds, particularly the bounds on bore length or bore diameter ratios, to bracket the expected solution.  You may need to run several trials with different constraint bounds for best results.

### 01. Reed Calibrator
Varies the alpha and beta factors to minimize the difference between the measured playing frequencies and the predictions of the reed model. Total number of dimensions: 2. 

Used in [[calibrating the reed model|Working-With-the-Reed-Study-Model#calibrating-the-reed-model]].  The tuning file must have measured frequencies, rather than target frequencies.

### 03. Hole Size Optimizer
Varies the sizes of all holes to minimize the tuning error.  Total number of dimensions = number of holes.

### 04. Hole Spacing Optimizer
Varies the total bore length and the spacing between holes to minimize the tuning error.  Total number of dimensions = number of holes + 1.

### 05. Hole Size+Spacing Optimizer, 14. Global Hole Size+Spacing Optimizer
Varies the total bore length and spacing between holes, and the sizes of holes, to minimize the tuning error.  Total number of dimensions = 2 * number of holes + 1.

### 06. Conical Bore Optimizer
Varies the diameter at the bottom bore point and (proportionally) any other bore points in the bottom part of the bore.  Total number of dimensions = 1.

### 07. Bore Diameter Optimizer
Varies the diameter of all bore points except the top two.  Leaves the top two bore points unchanged to represent the staple or reed mouthpiece.  The constraints limit the absolute diameter of the bottom bore point,
and the relative ratios between remaining bore points.
Use of diameter ratios rather than absolute diameters allows the constraints to control
the direction of taper.  When the lower bound is 1.0, the bore will flare out toward the bottom;
when the upper bound is 1.0, the bore will taper inward toward the bottom.
Total number of dimensions = number of bore points - 2.

### 08. Bore Point Position Optimizer
Varies the position of all bore points except the top two.  Leaves the top two bore points unchanged to represent the staple or reed mouthpiece.  The constraints limit the absolute position of the bottom bore point,
and the relative positions of remaining bore points.  The relative position constraints should always be greater than zero and less than 1.  Total number of dimensions = number of bore points - 2.

### 09. Bore Point Optimizer, 15. Global Bore Point Optimizer
Varies the position and diameter for all bore points except the top two.  Leaves the top two bore points unchanged to represent the staple or reed mouthpiece.  Uses the same form of constraints as the bore diameter and bore position optimizers described above.  Total number of dimensions = 2 * (number of bore points - 2).

### 10. Hole and Conical Bore Optimizer
Varies position and diameter of toneholes, plus the diameter at the bottom bore point and (proportionally) any other bore points in the bottom part of the bore.  Total number of dimensions = 2 * number of holes + 2.

### 11. Hole and Bore Diameter Optimizer, 16. Global Hole and Bore Diameter Optimizer
Varies position and diameter of toneholes, plus the diameter of all bore points except the top two.
Total number of dimensions = 2 * number of holes + number of bore points - 1.

### 12. Hole + Bore Position Optimizer
Varies position and diameter of toneholes, plus the position of all bore points except the top two.
Total number of dimensions = 2 * number of holes + number of bore points - 2.

### 13. Hole + Bore Point Optimizer, 17. Global Hole + Bore Point Optimizer
Varies position and diameter of toneholes, plus the position and diameters of all bore points except the top two.
Total number of dimensions = 2 * number of holes + 2 * number of bore points - 4.
