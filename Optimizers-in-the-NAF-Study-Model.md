## Introduction
This page summarizes the optimizer tools that the NAF study model provides.  Each optimizer varies specific aspects of the instrument geometry, to produce an instrument that plays as close as possible to the selected tuning.  The NAF study model currently supports the optimizers listed below.

- [[Fipple factor|Optimizers-in-the-NAF-Study-Model#fipple-factor]]
- [[Grouped-hole position &amp; size|Optimizers-in-the-NAF-Study-Model#grouped-hole-position--size]]
- [[Hole size &amp; position|Optimizers-in-the-NAF-Study-Model#hole-size--position]]
- [[Hole size only|Optimizers-in-the-NAF-Study-Model#hole-size-only]]
- [[Single taper, grouped hole|Optimizers-in-the-NAF-Study-Model#single-taper-grouped-hole]]
- [[Single taper, hemi-head, grouped hole|Optimizers-in-the-NAF-Study-Model#single-taper-hemi-head-grouped-hole]]
- [[Single taper, hemi-head, no hole grouping|Optimizers-in-the-NAF-Study-Model#single-taper-hemi-head-no-hole-grouping]]
- [[Single taper, no hole grouping|Optimizers-in-the-NAF-Study-Model#single-taper-no-hole-grouping]]

Unless specified below, optimizers minimize the difference in cents between the target frequency and the frequency predicted by the whistle model, for all notes in the tuning file that have a target frequency.  When optimizing the tuning of more than one note, the optimizer minimizes the sum of the squares of the differences, multiplied by the optimization weight of the note.

### Fipple factor
Varies the fipple factor value to minimize the difference between the measured frequencies in the tuning file and the predictions of the NAF model. Total number of dimensions: 1. 

Used in calibrating the NAF model for a given instrument.  The tuning file must specify actual, _measured_ frequencies for the instrument, rather than target frequencies.

### Grouped-hole position &amp; size
Varies the total bore length and spacing between holes, and the sizes of holes, to minimize the tuning error.  The holes for each hand are equally spaced. Total number of dimensions = 1 for no holes, 11 for 6 holes, 13 for 7 holes.

### Hole size &amp; position
Varies the total bore length and spacing between holes, and the sizes of holes, to minimize the tuning error.  The spacing between holes are varied independently of each other. Total number of dimensions = 2 * number of holes + 1.

### Hole size only
Varies the sizes of all holes to minimize the tuning error.  Total number of dimensions = number of holes.

### Single taper, grouped hole
Introduces a three-section bore with a taper.  Keeps the diameter at the bottom bore point constant.  Varies the following dimensions:
- Diameter of the top section, relative to the diameter of the bottom section.
- Position of the start of the taper, relative to the total bore length.
- Length of the taper, relative to the bore length below the taper.
- Total bore length.
- Spacing between holes, with equal spacing between the holes for each hand.
- Hole sizes.

Total number of dimensions = 4 for no holes, 14 for 6 holes, 16 for 7 holes.

### Single taper, hemi-head, grouped hole
Identical to the [[Single taper, grouped hole|Optimizers-in-the-NAF-Study-Model#single-taper-grouped-hole]] optimizer, but also introduces a hemispherical head at the top of the bore, with a radius equal to the radius at the top bore point.

### Single taper, hemi-head, no hole grouping
Identical to the [[Single taper, no hole grouping|Optimizers-in-the-NAF-Study-Model#single-taper-no-hole-grouping]] optimizer, but also introduces a hemispherical head at the top of the bore, with a radius equal to the radius at the top bore point.

### Single taper, no hole grouping
Introduces a three-section bore with a taper in the middle section.  Keeps the diameter at the bottom bore point constant.  Varies the following dimensions:
- Diameter of the top section, relative to the diameter of the bottom section.
- Position of the start of the taper, relative to the total bore length.
- Length of the taper, relative to the bore length below the taper.
- Total bore length.
- Spacing between holes, varied independently of each other.
- Hole sizes.

Total number of dimensions = 2 * number of holes + 4.
