## TimeWindow Filter

TimeWindowFilter enables the feature flag during a specified window of time.

**Steps to add the TimeWindow Filter**

**Step 1:** Registering a feature filter

``` bash
services.AddFeatureManagement().AddFeatureFilter<PercentageFilter>();
```

**Step 2:** Configuring a feature filter in Azure App Configuration.

 *  _Click on the context menu for the FeatureA feature flag that you created in the quickstart. Click Edit._
![AzureFlags](https://user-images.githubusercontent.com/87525401/201849939-09f92a85-91bf-4aa1-ab76-06f9a984a06b.png)