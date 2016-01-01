## Introduction
This page summarizes the optimizer tools that the flute and whistle study models provide.  Each optimizer varies specific aspects of the instrument geometry, to produce an instrument that plays as close as possible to the selected tuning.  The flute and whistle study models currently support the optimizers listed below.

- [[Window Height Calibrator|Optimizers-in-the-Whistle-and-Flute-Study-Models#1-window-height-calibrator]] (whistle study model only)
- [[Airstream Length Calibrator|Optimizers-in-the-Whistle-and-Flute-Study-Models#1-airstream-length-calibrator]] (flute study model only)
- [[Beta Calibrator|Optimizers-in-the-Whistle-and-Flute-Study-Models#2-beta-calibrator]]
- [[Length Optimizer|Optimizers-in-the-Whistle-and-Flute-Study-Models#3-length-optimizer]]
- [[Hole Size Optimizer|Optimizers-in-the-Whistle-and-Flute-Study-Models#4-hole-size-optimizer]]
- [[Hole Spacing Optimizer|Optimizers-in-the-Whistle-and-Flute-Study-Models#5-hole-spacing-optimizer]]
- [[Hole Size+Spacing Optimizer|Optimizers-in-the-Whistle-and-Flute-Study-Models#6-hole-sizespacing-optimizer]]
- [[Taper Optimizer|Optimizers-in-the-Whistle-and-Flute-Study-Models#7-taper-optimizer]]
- [[Hole and Taper Optimizer|Optimizers-in-the-Whistle-and-Flute-Study-Models#8-hole-and-taper-optimizer]]
- [[Rough-Cut Optimizer|Optimizers-in-the-Whistle-and-Flute-Study-Models#9-rough-cut-optimizer]]

Unless specified below, optimizers minimize the difference in cents between the target frequency and the frequency predicted by the flute model or whistle model, for all notes in the tuning file that have a target frequency.  When optimizing the tuning of more than one note, the optimizer minimizes the sum of the squares of the differences (multiplied by any optimization weights).

The tutorial [[Optimizing a Whistle or Flute Design]] explains a process for using these optimizers to optimize the design of a whistle or transverse flute.

### 1. Window Height Calibrator
Varies the window height to minimize the difference between the measured _maximum_ frequencies and the predictions of the whistle model. Total number of dimensions: 1. 

Used in [[calibrating the whistle model|Working-With-the-Whistle-Study-Model#calibrating-the-whistle-model]].  The tuning file must include measured maximum frequencies for at least some of the notes.

### 1. Airstream Length Calibrator
Varies the airstream to minimize the difference between the measured _maximum_ frequencies and the predictions of the flute model. Total number of dimensions: 1. 

Used in [[calibrating the flute model|Working-With-the-Flute-Study-Model#calibrating-the-flute-model]].  The tuning file must include measured maximum frequencies for at least some of the notes.

### 2. Beta Calibrator
Varies the beta factor to minimize the difference between measured _minimum_ frequencies and the predictions of the flute or whistle model.  Total number of dimensions = 1.

Used in [[calibrating the whistle model|Working-With-the-Whistle-Study-Model#calibrating-the-whistle-model]]
or [[the flute model|Working-With-the-Flute-Study-Model#calibrating-the-flute-model]].  The tuning file must include measured minimum frequencies for at least some of the notes.

### 3. Length Optimizer
Varies the total bore length to minimize the difference between the target and predicted tuning _for the lowest note only_.  Total number of dimensions = 1.

### 4. Hole Size Optimizer
Varies the sizes of all holes to minimize the tuning error.  Total number of dimensions = number of holes.

### 5. Hole Spacing Optimizer
Varies the total bore length and the spacing between holes to minimize the tuning error.  Total number of dimensions = number of holes + 1.

### 6. Hole Size+Spacing Optimizer
Varies the total bore length and spacing between holes, and the sizes of holes, to minimize the tuning error.  Total number of dimensions = 2 * number of holes + 1.

### 7. Taper Optimizer
Introduces a basic two-section taper in the bore.  Keeps the diameter at the first and second bore points (nearest the mouthpiece) constant, and keeps the total bore length constant.  Varies the position of the second bore point (relative to the total bore length), and the diameter at the bottom bore point (relative to the diameter at the second bore point).  Total number of dimensions = 2.

### 8. Hole and Taper Optimizer
Introduces a basic two-section taper in the bore.  Varies the total bore length, spacing between holes, the sizes of holes, the position of the second bore point, and the diameter at the bottom bore point.  Keeps the diameter at the first and second bore points constant.  Total number of dimensions = 2 * number of holes + 3.

### 9. Rough-Cut Optimizer
Similar to the hole spacing optimizer, varies the total bore length and the spacing between holes to minimize the tuning error.  Total number of dimensions = number of holes + 1.  

Whereas the other optimizers start from the current dimensions of the instrument, the rough-cut optimizer tries a wide variety of starting points searching for the best geometry.  Useful when starting from a very rough draft of an instrument, or modifying a design for a drastically different tuning.
