# Route Analysis and Elevation Diagnostics

The Karachi cycling route stayed fixed, yet my estimate of the climb changed from 130 m to 20 m. What changed was the distance between observations.

![Sampling intervals of 100 m and 1,000 m on the same Karachi profile, with full-route estimated ascent of 130 m and 20 m](cover.png)

The dots show sampling positions over one kilometre. The bars summarize estimated ascent over the full route.

## Comparing the same profile

I aligned contour observations to distance along each saved route in a local projected coordinate system. The 100, 200, 500 and 1,000 m grids reused observations and retained the final endpoint. Estimated ascent adds positive elevation changes. Short rises and dips can disappear between widely spaced samples.

| Route | Reduction in estimated ascent, 100 m to 1,000 m |
|---|---:|
| Taipei | 54.8% |
| Karachi | 84.6% |
| San Francisco | 12.5% |

Each percentage uses that route’s 100 m estimate as its denominator. The three routes total 60.7 km of Directions distance and 611 valid baseline contour observations. On the Karachi profile the elevation range was just 30 m. Summing the rises is a different measurement from subtracting the lowest elevation from the highest.

## Scope

These are saved experimental summaries. Mapbox Directions supplied cycling routes and Mapbox Terrain-v2 supplied contour elevations. They are not surveyed ground heights. This portfolio note contains no runnable acquisition tool or downloadable route dataset. Map figures and route coordinates are withheld pending redistribution clearance.

[Mapbox credits](https://www.mapbox.com/about/maps) · [OpenStreetMap contributors](https://www.openstreetmap.org/copyright)
