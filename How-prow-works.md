* `/lgtm` says you reviewed it 
  * Will be automatically removed when PR is changed
  * Must be org member
* `/approve` says you have authority and believe it’s been reviewed enough to be merged
  * Approvers should check that the reviewers did a good job, unless they implicitly trust the reviewers\
  * Must be an `Approver` in OWNERS
* OWNERS file
  * Approvers Section - one of these people must `/approve`
  * Reviewer Section - one of these people is picked by blunderbuss prow plugin
* Merges happen when tide sees PR with [appropriate labels](https://github.com/kubernetes/test-infra/pull/8710/commits/f8671d941bf48c9aa85bf24f3f71bfbb7bf05010)