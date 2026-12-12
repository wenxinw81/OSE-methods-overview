# Methods Overview

## 1. Research Focus

Satellite nighttime light imagery can describe both broad lighted areas and the arrangement of smaller lighting units. The analysis considers how roads, cross-water corridors, and large facilities appear in imagery, and how their local patterns relate to surrounding brightness.

The main questions are:

- How are brightness values distributed across an image and within local lighting features?
- How do linear lighting responses vary along roads and corridors?
- How are neighboring lighting units and darker intervals arranged within facilities?
- How are the same types of facility patterns represented in different nighttime light products?

## 2. Original-Pixel Analysis and Spatial Visualization

Quantitative DN measurements use original image pixels. Scene-wide distributions, local-window statistics, and along-line responses therefore share the original measurement basis.

RPC models and elevation data support geographic referencing and orthorectified visualization. Original sampling boundaries and tracks are mapped into those views so that displayed locations correspond to the analyzed pixels. Orthorectified output spacing and sensor spatial resolution are treated as separate quantities.

## 3. Brightness Distributions and Local Contrast

Scene-wide distributions describe the central brightness range and higher-value tail. Local distributions then relate visible lighting features to their adjacent surroundings.

For a lighting feature and its nearby reference areas, mean difference and contrast-to-noise ratio are defined as:

```text
Delta DN = mean(target) - mean(background)
CNR = Delta DN / sample_standard_deviation(background)
```

Mean difference describes local brightness separation. CNR expresses that difference relative to background variability. Their interpretation is combined with the visible scene structure.

## 4. Linear Lighting and Facility Structure

Fixed along-line profiles describe local increases and decreases along illuminated roads and corridors. Adjacent reference profiles provide context for variations in surrounding brightness.

Within facilities, local image views and pixel distributions characterize concentrated clusters, elongated bands, and intervening darker areas. Such comparisons describe selected locations within a scene rather than whole categories of facilities.

## 5. Cross-Product Views and Relative-Brightness Profiles

Facility layouts provide references for approximate local spatial correspondence across products. Each product retains its own sampling basis, and display mappings are identified separately from quantitative measurements.

Along-line profiles use a common distance reference and product-specific percentile normalization:

```text
relative_brightness = (value - P10) / (P90 - P10)
```

P10 and P90 are calculated independently for each profile. This supports interpretation of the sequence of brighter and darker responses; it does not place different products on a common absolute radiometric scale.

## 6. Availability

This document provides a conceptual methods overview. No study-specific measurements, sample geometry, imagery, implementation parameters, or executable analysis routines are distributed here.
