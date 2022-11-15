## Cloud Setup

### Create Feature Flags

The Feature Manager in the Azure portal for App Configuration provides a UI for creating and managing the feature flags that you use in your applications.

_To add a new feature flag these are some steps we need to follow_ -

**1. Create App Configuration-**

**Search app configuration and click create new then enter details and click _**review+create**_**

[![thumbnail](https://user-images.githubusercontent.com/92291258/201840320-4d580f67-ebe5-4c51-aaa2-d812a6996517.png)](https://user-images.githubusercontent.com/92291258/201838047-e72430b3-629f-438b-bfb1-7df0f4fedea6.mp4)

**2. Create Feature Flag-**

**Open an Azure App Configuration store which we just created, select **Feature Manager > +Add.****

![feature manager create](https://user-images.githubusercontent.com/92291258/201833578-f8266061-3427-4d1f-be6c-24bc549a44c5.png)

_**then fill the details and click apply**_

![create form](https://user-images.githubusercontent.com/92291258/201833580-a7db8040-8583-40fd-aefd-b59c946e2dc9.png)

**We need some configurations in our .Net Core app** -

* _**nuget**_  package

```bash 
Microsoft.Azure.AppConfiguration.AspNetCore
Microsoft.FeatureManagement.AspNetCore
```

* _**Connection String**_

To find the connection string go to _**Access keys**_ section on azure app configuration and copy the connection string provided

![connection string azure](https://user-images.githubusercontent.com/92291258/201893374-77d8cb7b-e1e7-4101-8923-043182187069.png)

Paste this _**connection string**_ in _**secret.json**_ like this

```bash
{
  "ConnectionStrings:AppConfig": "Endpoint=https://testresource123.azconfig.io;Id=mK9v-li-s0:TM0ICbtYYTRh4whFhe+X;Secret=0re+KsyYnqhpdxT+hGW/p/rFwcEpgKKUlS+Yxb1dJ6I="
}
 ```

* Add configurations in _**program.cs**_

```bash
 var connection = settings.GetConnectionString("AppConfig");
                config.AddAzureAppConfiguration(options =>
                    options.Connect(connection).UseFeatureFlags(featureFlagOptions =>
                    {
                        featureFlagOptions.CacheExpirationInterval = TimeSpan.FromMinutes(5);
                    }));

 ```

```bash
builder.Services.AddAzureAppConfiguration();

```

```bash
builder.Services.AddFeatureManagement()
    .AddFeatureFilter<TargetingFilter>()   //for TargetingFilter
    .AddFeatureFilter<PercentageFilter>()  //for PercentageFilter
    .AddFeatureFilter<TimeWindowFilter>()  //for TimeWindowFilter
```

* Create a class with all the features we have created on azure to access features in our application

```bash 
 public enum MyFeatureFlags
    {
        FeatureA,
        FeatureB
    }
```

* We can use features in our controller like this

```bash 
 public class FeatureAController : Controller
    {
        [FeatureGate(MyFeatureFlags.FeatureA)]
        public IActionResult Index()
        {
            return View();
        }
    }
```

* We can use features in our views using feature tag

```bash 
 <feature name="FeatureA">
       <li class="nav-item">
             <a class="nav-link text-dark" asp-area="" asp-controller="FeatureA" asp-action="Index">FeatureA</a>
       </li>
 </feature>
```