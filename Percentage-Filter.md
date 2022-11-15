## Percentage Filter

**_PercentageFilter_** enables the feature flag based on a percentage.

**Steps to add the _Percentage Filter_**

**Step 1:** Registering a feature filter

``` bash
services.AddFeatureManagement().AddFeatureFilter<PercentageFilter>();
```

**Step 2:** Configuring a feature filter in Azure App Configuration.

 *  _Click on the context menu for the FeatureA feature flag that you created in the quickstart. Click Edit._
![AzureFlags](https://user-images.githubusercontent.com/87525401/201849939-09f92a85-91bf-4aa1-ab76-06f9a984a06b.png)


*  _Check the Use feature filter checkbox and select Custom. In the Name field, **Microsoft.Percentage**._
![PercentageAzure](https://user-images.githubusercontent.com/87525401/201851697-e038acd5-7b2e-4089-94fd-c7ceaf44ab0a.png)

 * _Click the context menu next to the feature filter name. Click Edit filter parameters._
![PercentageEdit](https://user-images.githubusercontent.com/87525401/201852230-f633ef1d-7148-48d6-a444-ca853357602d.png)

 *  _Enter a Name of Value and a Value of 50. Click Apply. Then click Apply again to save the feature flag settings._ 

  The Value field indicates the percentage of requests for which to enable the feature filter.

![PercentageValue](https://user-images.githubusercontent.com/87525401/201853181-923bc8f0-6f26-4f89-8998-5dd7f44df437.PNG)

* _On Feature Filter it has the value Custom._
![CustomFilter](https://user-images.githubusercontent.com/87525401/201854475-48ef35d3-fe41-48a9-bcc1-39fdb1bc9828.PNG)

**Here is the small Demo.**

_In which we apply a percentage filter. Feature A will appear 50% of the time on screen._

[![thumbnail](https://user-images.githubusercontent.com/92291258/201840320-4d580f67-ebe5-4c51-aaa2-d812a6996517.png)](https://user-images.githubusercontent.com/87525401/201895359-44ae82f8-782b-4aab-8e26-a825a734e31e.mp4)
