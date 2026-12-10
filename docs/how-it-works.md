# How self-service works

You request repositories, teams, secret access and Docker Hub repositories in Backstage. Automation does the rest.

```text
 Backstage  ──►  tracking issue  ──►  pull request  ──►  merge  ──►  cluster
                        ▲                                               │
                        └────────────────── notifier ───────────────────┘
```

Follow a request on its tracking issue in [rancherlabs/eio](https://github.com/rancherlabs/eio/issues). Every pull request it produces is linked there, and the notifier comments a few minutes after the resource is ready. The requester closes the issue once everything works.

Signing in uses GitHub through oauth2-proxy, open to the `rancher` org teams `eio`, `release-team` and `employees`. The issues and pull requests are opened by `eio-automated-org-management`, the same GitHub App Crossplane uses. Notifier comments come from `rancherbot`.

Nothing merges on its own. CODEOWNERS makes EIO the reviewer for every `org` repository.

## The parts

| # | Repository | What it is | Who changes it |
| --- | --- | --- | --- |
| 1 | [rancher-eio/backstage](https://github.com/rancher-eio/backstage) | The Backstage app. | EIO, rarely |
| 2 | [rancher-eio/internal-production](https://github.com/rancher-eio/internal-production) | The cluster. Flux deploys Backstage here. It also holds the [RGD](self-service-repositories.md#the-rgd) and two of the workflows. | EIO |
| 3 | [rancher-eio/backstage-templates](https://github.com/rancher-eio/backstage-templates) | The forms, the merge workflows, these docs and the service list. Backstage re-reads it on a loop, so changes show up without a deploy. | EIO |
| 4 | `<org>/org`, e.g. [rancherlabs/org](https://github.com/rancherlabs/org) | Where a request lands as a pull request. One per GitHub org. | Anyone, through a form |
| 5 | [rancher-eio/eio-k8s-github-notifier](https://github.com/rancher-eio/eio-k8s-github-notifier) | The notifier. Comments on the tracking issue when a request is ready. | EIO |

## The templates

| Template | What it does |
| --- | --- |
| [GitHub Repository](https://github.com/rancher-eio/backstage-templates/blob/main/templates/github/create-repository-request-direct.yaml) | Creates a repository or updates an existing one. Pull request to the org's `org` repository. See [Self-service GitHub repositories](self-service-repositories.md). |
| [GitHub Team](https://github.com/rancher-eio/backstage-templates/blob/main/templates/github/add-team-members/template.yaml) | Creates a team or adds people to one. Pull request to the org's `org` repository. |
| [Secret Access](https://github.com/rancher-eio/backstage-templates/blob/main/templates/secrets/request-secret-access.yaml) | Gives an existing repository access to a shared secret. Pull request to internal-production. |
| [Docker Hub Repositories](https://github.com/rancher-eio/backstage-templates/blob/main/templates/dockerhub/create-dockerhub-repo.yaml) | Opens an issue for EIO. No pull request. |

Every template opens the tracking issue first, because its number goes into the pull request and the generated YAML.

## The workflows

Backstage triggers these GitHub Actions workflows and moves on. You can watch them run in each repository's Actions tab.

| Workflow | Triggered by | What it does |
| --- | --- | --- |
| [merge-repository-request.yaml](https://github.com/rancher-eio/backstage-templates/blob/main/.github/workflows/merge-repository-request.yaml) | GitHub Repository | Merges the request into the repository's existing file, so an update adds to it instead of replacing it. Then marks the pull request ready for review. |
| [merge-team-request.yaml](https://github.com/rancher-eio/backstage-templates/blob/main/.github/workflows/merge-team-request.yaml) | GitHub Team | The same, for the team's files. |
| [link-pr-to-issue.yaml](https://github.com/rancher-eio/internal-production/blob/main/.github/workflows/link-pr-to-issue.yaml) | Every template that opens a pull request | Adds a `Pull request` section to the tracking issue. |
| [add-vault-role-and-policy.yaml](https://github.com/rancher-eio/internal-production/blob/main/.github/workflows/add-vault-role-and-policy.yaml) | Requests that involve secrets | Opens Vault role pull requests in internal-production and kitchen, and links them from the issue. |

A workflow has to be on `main` before it can be triggered. If it isn't, the trigger fails silently.

## When a request is stuck

Work down the chain. Names follow the request: `<org>--<repo>`, with teams and collaborators as `<org>--<repo>--<item>`.

1. **Workflows.** Check the Actions tab of backstage-templates and internal-production for a failed run.
2. **Flux.** `flux get kustomizations -n github-org--<org>` should show `<org>--org` ready, at the merged commit.
3. **kro.** `kubectl get repositoryrequest <org>--<repo>` should show `ACTIVE`.
4. **Crossplane.** `kubectl get managed | grep <org>--<repo>` shows each resource. Look for `SYNCED False` and `kubectl describe` it.
5. **Notifier.** `kubectl -n k8s-event-exporter logs deploy/eio-k8s-github-notifier` if everything is ready but no comment came.

## How the notifier knows

Generated YAML carries these annotations:

```yaml
annotations:
  github.eio.rancher.engineering/requested-by: "username"
  github.eio.rancher.engineering/issue-number: "4452"
  github.eio.rancher.engineering/resource-count: "3"
```

The notifier watches the cluster directly. When a resource with an `issue-number` becomes ready, it comments on that issue. `resource-count` says how many resources belong to the request, so it waits for all of them and comments once.

## Removing access, and changing a collaborator's permission

The forms only add or change access. The merge workflow never removes a team or collaborator, so to remove one, edit the `RepositoryRequest` in `<org>/org` by hand.

Changing a team's permission applies on merge. Changing an existing collaborator's permission does not: the GitHub provider refuses, and the collaborator shows `Synced: False` with:

```text
cannot change the value of the argument "permission" from "push" to "admin"
```

Merge the change anyway so the YAML records the new permission, then set it on GitHub with an org owner's token:

```sh
gh api -X PUT repos/<org>/<repo>/collaborators/<username> -f permission=<permission>
```

The error clears within a few minutes. No new invite is sent.
