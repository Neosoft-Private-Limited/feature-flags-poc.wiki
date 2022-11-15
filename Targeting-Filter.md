## Targeting Filter

_**TargetingFilter**_ enables the feature flag based on a target audience.

**Steps to add the Percentage Filter**

**Step 1:**  Add a _**TestTargetingContextAccessor.cs**_ file

```bash 
using Microsoft.AspNetCore.Http;
using Microsoft.FeatureManagement.FeatureFilters;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

namespace TestFeatureFlags
{
    public class TestTargetingContextAccessor : ITargetingContextAccessor
    {
        private const string TargetingContextLookup = "TestTargetingContextAccessor.TargetingContext";
        private readonly IHttpContextAccessor _httpContextAccessor;

        public TestTargetingContextAccessor(IHttpContextAccessor httpContextAccessor)
        {
            _httpContextAccessor = httpContextAccessor ?? throw new ArgumentNullException(nameof(httpContextAccessor));
        }

        public ValueTask<TargetingContext> GetContextAsync()
        {
            HttpContext httpContext = _httpContextAccessor.HttpContext;
            if (httpContext.Items.TryGetValue(TargetingContextLookup, out object value))
            {
                return new ValueTask<TargetingContext>((TargetingContext)value);
            }
            List<string> groups = new List<string>();
            if (httpContext.User.Identity.Name != null)
            {
                groups.Add(httpContext.User.Identity.Name.Split("@", StringSplitOptions.None)[1]);
            }
            TargetingContext targetingContext = new TargetingContext
            {
                UserId = httpContext.User.Identity.Name,
                Groups = groups
            };
            httpContext.Items[TargetingContextLookup] = targetingContext;
            return new ValueTask<TargetingContext>(targetingContext);
        }
    }
}
```

**Step 2:** In _**Startup.cs**_, add a reference to the _**Microsoft.FeatureManagement.FeatureFilters**_ namespace

```bash 
using Microsoft.FeatureManagement.FeatureFilters;
```

**Step 3:** Update the _**ConfigureServices**_ method to register _**TargetingFilter**_, following the call to _**AddFeatureManagement()**_

```bash 
services.AddFeatureManagement()
        .AddFeatureFilter<TargetingFilter>();
```

**Step 4:** Update the _**ConfigureServices**_ method to add the _**TestTargetingContextAccessor**_ created in the earlier step to the service collection. The _**TargetingFilter**_ uses it to determine the targeting context every time that the feature flag is evaluated.

```bash
services.AddSingleton<ITargetingContextAccessor, TestTargetingContextAccessor>();

```
**Step 5:** Configuring a feature filter in Azure App Configuration.

_Click on the context menu for the _**FeatureA**_ feature flag that you created in the quickstart. Click Edit._

![Edit feature A](https://user-images.githubusercontent.com/92291258/201855228-4f651899-7f19-42fb-bed0-3ca5403b2740.png)