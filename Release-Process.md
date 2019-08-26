This document describes how we organize new features, bugfixes, and other additions to our codebase into releases.

# What a Release Is

A release is a [GitHub Release](https://github.com/kubernetes-incubator/service-catalog/releases), its associated Git tag, and a set of [Docker images on quay.io](https://quay.io/organization/kubernetes-service-catalog) that are all tagged with the Git tag. The images never change, and are intended to be an immutable artifact. Anyone should be able to reference them with confidence that they will never change.

# Details

Release pipeline is very similar to the pipeline that is triggered for every commit on the master branch, but it sets different versions and creates a Helm chart:

![Service Catalog Release Process](https://raw.githubusercontent.com/kubernetes-sigs/service-catalog/master/docs/images/sc-release-process.svg)

We support two major versions of Service Catalog:
- v0.2 - deprecated, API-server-based
- v0.3 - the current master branch, CRDs-based

During the release process three types of artifacts are created:
- docker images
- svcat binaries
- Helm charts

They are created for the following platforms: amd64, arm, arm64, ppc64le, s390x

All artifacts from the v0.2 branch that are created after the `v0.3` version, are followed with the `-v0.2` suffix. It means that we can easily create bug-fix releases for the deprecated version without interfering with the current releases.

# Schedule

At the time of this writing, we are in the `0.3.x` release family. If you are a core maintainer and need to run a release, please see [the document about the release process](https://github.com/kubernetes-incubator/service-catalog/wiki/Release-Process) for instructions. We do not currently create a branch, and thus do not update a release after it is created.

# Organizing Each Release

Pull requests and issues are scheduled for a release by being tagged with a [milestone](https://github.com/kubernetes-incubator/service-catalog/milestones) that corresponds to that release. These milestones correspond to the entries on [our roadmap](https://github.com/kubernetes-incubator/service-catalog/wiki/Roadmap). Core maintainers are responsible for updating the roadmap and organizing pull requests and issues into the appropriate milestones.

# Release Organizer

@MHBauer will run the release each week, or delegate if unavailable.

The person running the release is the release organizer. They should try to ensure that there are no pending pull requests that could or ought to get merged before the release is cut. If there is a merge between creating the release PR and the release PR build finishing, it should be re-run to ensure a green build at the end.

The helm chart will be automatically updated by a process under control of the chart repo.