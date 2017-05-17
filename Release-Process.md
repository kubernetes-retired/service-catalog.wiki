This document is for core maintainers who will release a new version of the service catalog. Releases are listed on the [milestones page](https://github.com/kubernetes-incubator/service-catalog/milestones?direction=asc&sort=due_date&state=open).

The step-by-step instructions below should be followed to release a new version of service-catalog.

# The Day Before the Release

1. Ensure that all PRs in the milestone are merged, or move them out to the next appropriate open milestone
2. Ensure that all issues in the milestone are closed or moved, as appropriate. Any open issues not automatically closed by PRs in the milestone should be manually closed with an explanatory comment

# The Day of the Release

1. Close the milestone that will be released
2. [Create a new GitHub release](https://github.com/kubernetes-incubator/service-catalog/releases/new), using `v$MILESTONE` as the tag name (for example, if the milestone is `0.0.1`, the tag name should be `v0.0.1`) 
3. [Travis](https://travis-ci.org/kubernetes-incubator/service-catalog) will automatically build and push Docker images to [our quay.io repository](https://quay.io/kubernetes-service-catalog) with the newly released Git tag
4. After all images are in Quay, submit a single pull request to do all of the following:
    1. Updates all documentation (i.e. [the walkthrough](https://github.com/kubernetes-incubator/service-catalog/blob/master/docs/walkthrough.md)) to reference the newly tagged images
    2. Submit a pull request to update all references to old image tags to `v$MILESTONE` (including [charts/catalog](https://github.com/kubernetes-incubator/service-catalog/blob/master/charts/catalog/values.yaml) and [charts/ups-broker](https://github.com/kubernetes-incubator/service-catalog/blob/master/charts/ups-broker/values.yaml) `values.yaml` files).
    3. After that PR passes CI, you can merge it w/o review
    4. Once the PR is merged, make sure to [close the milestone](https://github.com/kubernetes-incubator/service-catalog/milestones)