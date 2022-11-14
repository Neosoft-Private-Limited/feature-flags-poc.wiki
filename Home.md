# Introduction

Feature flags are built upon conditional logic that control visibility of functionality for users at run time. In modern cloud-native systems, it's common to deploy new features into production early, but test them with a limited audience. As confidence increases, the feature can be incrementally rolled out to wider audiences.

**Other use cases for feature flags include:**

* Restrict premium functionality to specific customer groups willing to pay higher subscription fees.
* Stabilize a system by quickly deactivating a problem feature, avoiding the risks of a rollback or immediate hotfix.
* Disable an optional feature with high resource consumption during peak usage periods.
* Conduct experimental feature releases to small user segments to validate feasibility and popularity.

_**Here is an image to demonstrate feature flag**_ -

![Feature Flagging Diagram](https://user-images.githubusercontent.com/92291258/201641011-c58c3271-1f14-4a2e-af2a-3f5843458748.png)
