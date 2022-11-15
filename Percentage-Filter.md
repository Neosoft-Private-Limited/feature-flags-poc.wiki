## Percentage Filter

**PercentageFilter** enables the feature flag based on a percentage.

**Steps to add the Percentage Filter**

**Step 1:** Registering a feature filter

``` bash
services.AddFeatureManagement().AddFeatureFilter<PercentageFilter>();
```