This document is for core maintainers who will release a new version of the service catalog. Releases are listed on the [milestones page](https://github.com/kubernetes-incubator/service-catalog/milestones?direction=asc&sort=due_date&state=open).

The step-by-step instructions below should be followed to release a new version of service-catalog.

1. The day before the release:
    1. Ensure that all PRs in the milestone are merged, or move them out to the next appropriate open milestone
    2. Ensure that all issues in the milestone are closed. Any open issues not automatically closed by PRs in the milestone should be manually closed with an explanatory comment
2. The day of the release:
    1. Close the milestone that will be released
    2. [Create a new GitHub release](https://github.com/kubernetes-incubator/service-catalog/releases/new), using `v$MILESTONE` as the tag name (for example, if the milestone is `0.0.1`, the tag name should be `v0.0.1`) 
    3. [Travis](https://travis-ci.org/kubernetes-incubator/service-catalog) will automatically build and push Docker images to `quay.io` with the newly released Git tag
    4. After the images are in [the quay.io registry](https://quay.io/organization/kubernetes-service-catalog), submit a pull request that updates all documentation (i.e. [the walkthrough](https://github.com/kubernetes-incubator/service-catalog/blob/master/docs/walkthrough.md)) to reference the new image tags