# @risk-labs/serverless-orchestration

This repository contains scripts that enable bots to be run in a serverless fashion.

## Orchestration scripts

The two serverless orchestration scripts are:

1. The `ServerlessHub` script which reads in a global configuration file stored and executes parallel serverless instances for each configured bot. This enables one global config file to define all bot instances. This drastically simplifying the devops and management overhead for spinning up new instances as this can be done by simply updating a single config file.

1. The `ServerlessSpoke` script which enables serverless functions to execute any arbitrary command from the UMA/Across Docker container. This can be run on a local machine, within GCP cloud run or GCP cloud function environments.

### Run tests 🦾

To run tests, you'll need to start a local hardhat node on port 9545:

```
npx hardhat node --port 9545
```

## Publishing a package release

Create a published GitHub release named `v<package.json version>` after the
version change is reviewed and merged. The `published` release event runs
`.github/workflows/publish.yml`, which publishes that tag's package to npm.
Merging a version change alone does not publish it.

If an existing published release has no successful npm publication, run
**Publish Package to npmjs** manually from Actions on `master`, supplying its
`release_tag` (for example `v1.4.1`). The workflow requires a published release,
checks out its tag rather than master, and verifies the package version matches.
It does not delete or move tags. Check npm first: an already published package
version cannot be overwritten.
