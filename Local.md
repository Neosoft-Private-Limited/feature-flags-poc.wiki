## Local Setup
We can add Feature Management to any of the projects locally.

**Steps to setup Feature Management locally**

**Step 1:** Install the NuGet package **_Microsoft.FeatureManagement.AspNetCore_** to the application.

**Step 2:** Add the Feature Management Service to the Program.cs

 ``` bash
 builder.Services.AddFeatureManagement();
 ```

**Step 3:** Adding feature flags to the configuration.

_ Add the name Add the feature flags to the appsettings.json file under FeatureManagement _

``` bash
"FeatureManagement": {
    "FeatureA": true,
    "FeatureB": false
  }
```