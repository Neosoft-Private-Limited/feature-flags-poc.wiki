## Local Setup
We can add Feature Management to any of the projects locally without using the cloud.

**Steps to setup Feature Management locally**

**Step 1:** Install the NuGet package **_Microsoft.FeatureManagement.AspNetCore_** to the application.

**Step 2:** Add the Feature Management Service to the Program.cs

 ``` bash
 builder.Services.AddFeatureManagement();
 ```

**Step 3:** Adding feature flags to the configuration.

  _Add the name Add the feature flags to the appsettings.json file under FeatureManagement_

``` bash
"FeatureManagement": {
    "FeatureA": true,
    "FeatureB": false
  }
```

**Step 4:** Enable the feature flags at the controller or action level, use the FeatureGate attribute.

  _Add the attribute on the controller._
 
``` bash
 [FeatureGate(MyFeatureFlags.FeatureB)]
    public class FeatureBController: Controller
    {
        public IActionResult Index()
        {
            return View();
        }
    }
```

 _Add the attribute to the action._

``` bash
public class FeatureAController: Controller
    {
        private readonly IFeatureManager _featureManager;

        public FeatureAController(IFeatureManagerSnapshot featureManager) =>
            _featureManager = featureManager;

        [FeatureGate(MyFeatureFlags.FeatureA)]
        public IActionResult Index()
        {
            return View();
        }

    }
```
