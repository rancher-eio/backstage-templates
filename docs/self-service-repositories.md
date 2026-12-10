# Self-service GitHub repositories

The GitHub Repository form opens a pull request in your org's `org` repository. Once EIO merges it, the cluster creates or updates the repository. The repositories involved are listed on [How self-service works](how-it-works.md#the-parts).

## The flow

```text
Backstage form
  │
  ├──► tracking issue in rancherlabs/eio ◄───────────────────┐
  │                                                          │
  ├──► pull request in <org>/org, with a RepositoryRequest   │
  │      │                                                   │
  │      ▼                                                   │
  │    EIO reviews and merges                                │
  │      │                                                   │
  │      ▼                                                   │
  │    Flux applies it to the cluster                        │
  │      │                                                   │
  │      ▼                                                   │
  │    kro expands it using the RGD                          │
  │      │                                                   │
  │      ▼                                                   │
  │    Crossplane calls the GitHub API                       │
  │      │                                                   │
  │      ▼                                                   │
  │    repository ready ──► notifier comments ───────────────┘
  │
  └──► only if secrets were requested:
       Vault role pull requests in internal-production and kitchen
```

EIO merging the pull requests is the only manual step: the one in `<org>/org`, plus the two Vault role pull requests if secrets were requested. Changing an existing collaborator's permission needs [one more step](how-it-works.md#removing-access-and-changing-a-collaborators-permission).

## The RGD

A `RepositoryRequest` is a short file the form writes from [templates/github/content/](https://github.com/rancher-eio/backstage-templates/tree/main/templates/github/content/): org, name, teams, collaborators, branch protection and secrets. The [RGD](https://github.com/rancher-eio/internal-production/blob/main/manifests/-/resources/ResourceGraphDefinition/github-repository-request.yaml) in internal-production defines what that file turns into: the repository, its team access, collaborators, ruleset and secrets. kro reads both. Changing how repositories are provisioned means editing the RGD, not the form.

## The `rancher` org is different

RepositoryRequest names are shared across the whole cluster, so each one starts with its org, like `rancherlabs--fluent-bit`. For most orgs, Flux adds that prefix. `rancher/org` is older and already writes `rancher--` into its own files, so Flux leaves it alone, and the form adds the prefix itself when you pick `rancher`.

Don't turn on Flux's prefix for `rancher`. It would rename around 700 objects, and removing the old ones would take 387 people out of the org. If `rancher/org` is ever migrated to match the others, remove the `rancher` case from `resourceName` in the [form's](https://github.com/rancher-eio/backstage-templates/blob/main/templates/github/create-repository-request-direct.yaml) `template-manifest` step in the same change.
