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

Check the Use feature filter checkbox and select _**Targeting**_.

**Select the following options:**

* Default percentage: 0
* Groups: Enter a Name of contoso.com and a Percentage of 50
* Users: test@contoso.com

![Edit feature A Form](https://user-images.githubusercontent.com/92291258/201856848-97aec4cb-f3a8-4922-90ef-0b3d67c9c509.png)

_**These settings result in the following behavior:**_

* The feature flag is always enabled for user test@contoso.com, because test@contoso.com is listed in the Users section.
* The feature flag is enabled for 50% of other users in the contoso.com group, because contoso.com is listed in the Groups section with a Percentage of 50.
* The feature is always disabled for all other users, because the Default percentage is set to 0.

**Step 6:** Click apply

Now you can see the feature filter in set to _**targeting**_
![targeting filter lbl](https://user-images.githubusercontent.com/92291258/201857892-9a322c5b-748a-4b28-b4ac-2618078076e4.png)

### Demo video of Targeting Filter

user1 and user2 both are in contoso group and 50% of the users will be able to see feature and 50% will not, in out demo user1 is able to see the feature and user2 is not able to see.

[![thumbnail](https://user-images.githubusercontent.com/92291258/201840320-4d580f67-ebe5-4c51-aaa2-d812a6996517.png)](https://user-images.githubusercontent.com/92291258/201904808-49501f93-1c24-41e9-8e11-a049c4316ee7.mp4)
