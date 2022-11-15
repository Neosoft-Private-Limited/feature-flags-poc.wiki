## Percentage Filter

**PercentageFilter** enables the feature flag based on a percentage.

**Steps to add the Percentage Filter**

**Step 1:** Registering a feature filter

``` bash
services.AddFeatureManagement().AddFeatureFilter<PercentageFilter>();
```

**Step 2:** Configuring a feature filter in Azure App Configuration.

  _Click on the context menu for the Beta feature flag that you created in the quickstart. Click Edit._
