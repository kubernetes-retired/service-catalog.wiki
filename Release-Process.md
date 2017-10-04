This document is for core maintainers who will release a new version of the service catalog. Releases are listed on the [milestones page](https://github.com/kubernetes-incubator/service-catalog/milestones?direction=asc&sort=due_date&state=open).

The step-by-step instructions below should be followed to release a new version of service-catalog.

# Before Creating the Release

1. Ensure that all PRs in the milestone are merged, or move them out to the next appropriate open milestone
2. Ensure that all issues in the milestone are closed or moved, as appropriate. Any open issues not automatically closed by PRs in the milestone should be manually closed with an explanatory comment

# Creating the Release

1. [Close the milestone](https://github.com/kubernetes-incubator/service-catalog/milestones) that will be released.
  And create a new milestone for the next release, if appropriate.
2. [Create a new GitHub release](https://github.com/kubernetes-incubator/service-catalog/releases/new), using `v$MILESTONE` as the tag name (for example, if the milestone is `0.0.1`, the tag name should be `v0.0.1`). In the
notes for the release you can include a list of key PRs that have been merged. The github query to get the list of commits, which also shows the PRs, looks similar to this:
    https://github.com/kubernetes-incubator/service-catalog/compare/v0.0.15...master
    Just replace "v0.0.15" with the name of the previous release.
3. [Travis](https://travis-ci.org/kubernetes-incubator/service-catalog) will automatically build and push Docker images to [our quay.io repository](https://quay.io/kubernetes-service-catalog) with the newly released Git tag
4. After all images are in Quay, submit a single pull request to do all of the following:
    1. Updates all documentation (i.e. [the walkthrough](https://github.com/kubernetes-incubator/service-catalog/blob/master/docs/walkthrough.md)) to reference the newly tagged images
    2. Updates all Helm chart values to reference the newly tagged images (i.e. the [`values.yaml` in the catalog chart](https://github.com/kubernetes-incubator/service-catalog/blob/master/charts/catalog/values.yaml) and [ups-broker chart](https://github.com/kubernetes-incubator/service-catalog/blob/master/charts/ups-broker/values.yaml)).
    3. After that PR passes CI, you can merge it w/o review


***


# Creating the Release (Proposed new process)

1. [Close the milestone](https://github.com/kubernetes-incubator/service-catalog/milestones) that will be released.
  And create a new milestone for the next release, if appropriate.
2. Submit a single pull request to do all of the following:
    1. Updates all documentation (i.e. [the walkthrough](https://github.com/kubernetes-incubator/service-catalog/blob/master/docs/walkthrough.md)) to reference the new tagged images you are about to create
    2. Updates all Helm chart values to reference the new tagged images you are about to create (i.e. the [`values.yaml` in the catalog chart](https://github.com/kubernetes-incubator/service-catalog/blob/master/charts/catalog/values.yaml) and [ups-broker chart](https://github.com/kubernetes-incubator/service-catalog/blob/master/charts/ups-broker/values.yaml)).
    3. After that PR passes CI, you can merge it w/o review
3. [Create a new GitHub release](https://github.com/kubernetes-incubator/service-catalog/releases/new)
    1. Use `v$MILESTONE` as the tag name (for example, if the milestone is `0.0.1`, the tag name should be `v0.0.1`)
    2. Reference the commit of the PR you just merged (not `master`) as the "Target"
    3. In the notes for the release you can include a list of key PRs that have been merged. The github query to get the list of commits, which also shows the PRs, looks similar to this:
    https://github.com/kubernetes-incubator/service-catalog/compare/v0.0.15...master
    Just replace "v0.0.15" with the name of the previous release.
3. [Travis](https://travis-ci.org/kubernetes-incubator/service-catalog) will automatically build and push Docker images to [our quay.io repository](https://quay.io/kubernetes-service-catalog) with the newly released Git tag.
