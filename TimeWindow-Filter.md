## TimeWindow Filter

**_TimeWindowFilter_** enables the feature flag during a specified window of time.

**Steps to add the _TimeWindow Filter_**

**Step 1:** Registering a feature filter

``` bash
services.AddFeatureManagement().AddFeatureFilter<TimeWindowFilter>();
```

**Step 2:** Configuring a feature filter in Azure App Configuration.

 *  _Click on the context menu for the FeatureA feature flag that you created in the quickstart. Click Edit._
![AzureFlags](https://user-images.githubusercontent.com/87525401/201849939-09f92a85-91bf-4aa1-ab76-06f9a984a06b.png)

* _Check the Use feature filter checkbox and select **TimeWindow**. Fill in the Date and Time, when to activate the feature, and when to deactivate the feature._ 
![TimeWindow](https://user-images.githubusercontent.com/87525401/201860869-b6179996-4183-4bc3-8474-e5cd8043c4aa.PNG)

* _On Feature Filter it has the value TimeWindow._
![TimeWindow1](https://user-images.githubusercontent.com/87525401/201861479-2dc6a088-d9cf-4206-8225-5c8a5769614e.PNG)


**Here is a small Demo.**

_In which we apply TimeWindow Filter, we added the Start Date and Time when the feature will appear on the screen and the End Date and Time when the feature will disappear._

[![thumbnail](https://user-images.githubusercontent.com/92291258/201840320-4d580f67-ebe5-4c51-aaa2-d812a6996517.png)](https://user-images.githubusercontent.com/87525401/201903126-0d1b786f-bb21-42c1-b432-dadc4393cd3f.mp4)