# AgentArch configuration

This repository is the AgentArch workspace configuration: the tree the AgentArch
control plane loads, validates into an immutable snapshot, and runs agent work
against. The repository root **is** the factory source tree. A run records the
digest of the version published from it, so this repository is the reviewable
description of how AgentArch's own implementation work happens.

It is public on purpose: it contains no credentials and no machine-specific
values, and the same tree works on any installation.

## Layout

```text
.
├── catalog.yaml                          platform-owned: bundles and models
├── agentarch/                            workspace id is the folder name
│   ├── factory.yaml                      defaults and run policy
│   ├── workflows/                        optional: specialist workflow definitions
│   ├── agents/
│   │   └── implementation.yaml           how an implementation run works
│   └── skills/
│       └── verify-platform-change/
│           └── SKILL.md                  verification checklist
├── .github/workflows/validate.yml        runs the platform's loader in CI
├── CODEOWNERS                            who reviews which folder
└── README.md
```

The tree is strict: the loader rejects unknown keys, unresolved references and
any file a workspace folder is not allowed to hold, naming the file and the
field. Comments and ordering are free; they never change a version.

## What this tree controls

- **Workspace defaults.** `agentarch/factory.yaml` names the runtime bundle and
  model an agent inherits when it names none. A default is a fallback, not a
  constraint: an agent may choose anything the catalogue allows.
- **Run policy.** `agentarch/factory.yaml`'s `policy:` block bounds and gates
  every run in the workspace: a default timeout of 1800 s with a 2400 s
  maximum, a default budget of $5.00 with a $20.00 maximum, and an approval gate
  that must be answered within 3600 s. A create request above the workspace
  maximum is refused, not clamped.
- **Specialist workflows.** An optional `agentarch/workflows/<name>.yaml` file
  defines a bounded read-only specialist workflow: one to four `kind: verify`
  agents from this workspace, required timeout and budget limits, output
  switches (`card_comment`, `pr_comment`, `gate_evidence`), and optional
  advisory `column` triggers validated against the workspace squad or
  `on: pull_request` triggers (bounded actions, default opened/synchronize) for
  cardless same-repository pull request workflows. An advisory
  trigger starts when a card enters or parks at that column, stores a
  fail-closed result, optionally comments on the card and linked pull request,
  and adds the result to review-gate evidence. A squad stage with
  `action: workflow` and `workflow:` or `workflows:` can run one or more
  definitions as a blocking stage that routes the card on their joined result
  through a fenced card-workflow board move and summary comment; a specialist
  workflow itself never moves a card or approves a gate. This workspace has no
  `squad.yaml` and no workflow yet, so it declares no column triggers. The validator image pinned in
  `.github/workflows/validate.yml` predates `workflows/`; bump that
  `validator-image` digest in the same pull request that adds a workflow file.
- **Agents.** `agentarch/agents/*.yaml` describes one run: its name, runtime,
  model, selected skills, and instructions.
- **Skill content.** `agentarch/skills/<name>/SKILL.md` is UTF-8 text published
  as an immutable ConfigMap and mounted read-only for the run. A skill named in
  an agent must resolve to either a bundle skill or a workspace skill, not both.
  The bounds are 256 KiB per skill and 768 KiB per workspace.
- **The catalogue names.** `catalog.yaml` declares the bundles and models the
  workspace may reference. It is in this repository so a change is reviewable,
  but it is platform-owned: review it as a platform change.

**Board mapping.** `agentarch/factory.yaml` maps the workspace to GitHub project
1 (`AgentArch implementation`) in the `agentarchdev` organization: a successful
run moves its card to `Review`, because a draft pull request is the work
product, and a failed run moves it to `Todo`. The project
credential stays in the platform-owned Secret and never appears here. The
mapping is pinned into a run at create, so editing a column affects the next
run, not one already in flight.

## What stays with the platform

This tree cannot change, and must never contain:

- **Credentials.** Model keys, the board app's key and MCP credentials live in
  Kubernetes Secrets, resolved by platform-owned naming. No secret is named
  here.
- **The pod contract.** The pod template, security context (non-root, read-only
  root, dropped capabilities), identity, injected environment, resource limits,
  the minted key and its budget and lifetime.
- **The mechanism.** The loader and validator, snapshot storage and retention,
  the run workflow and its approval gate, and the run API.
- **Platform ceilings.** `POLICY_MAX_TIMEOUT_SECONDS` (default 86400) and
  `POLICY_MAX_BUDGET_USD` (default $50). A workspace maximum above a ceiling
  fails publish, so a configuration pull request cannot grant itself an
  unbounded run.
- **The publish allow-list.** Merging a folder does not publish it. The
  platform's `control-plane.factory.workspaces` must name a workspace before its
  snapshot exists and a run can use it.

## Changing a workspace

1. Branch, edit the tree, and open a pull request against `main`. A change to
   `agentarch/` or `agentarch/workflows/` needs only the workspace owner,
   except `agentarch/lessons/`,
   which is gated like a platform change; a change to `catalog.yaml`, the
   workflow, or this README follows `CODEOWNERS` and needs the platform owner.
2. `.github/workflows/validate.yml` calls
   `agentarchdev/agentarch/.github/workflows/factory-validate.yml@main`, which
   runs the same `factoryctl validate` the platform runs at publish, from the
   digest-pinned validator image named in the workflow. A tree that would not
   load fails the pull request with the file and the field named, so the bad
   definition never reaches the platform.
3. Merge. The platform's watcher republishes on its sync interval, so the next
   run uses the new version without a restart. A run already in flight keeps the
   version it started with.

`main` is protected by review: do not push a change to it directly.

## Catalogue images are pinned by digest

The `coding` bundle, the workspace default, imports
`ghcr.io/agentarchdev/agentarch/coding-harness@sha256:10fd6ad6452d58c2284f3ba64de2672c040fbcc1da4ae4122c5110fdbeecb1da`.
That is the multi-arch manifest-index digest of the published `0.7.0` image;
`docker buildx imagetools inspect ghcr.io/agentarchdev/agentarch/coding-harness:0.7.0`
prints the same digest.

The `stub-shell` bundle imports
`busybox@sha256:73aaf090f3d85aa34ee199857f03fa3a95c8ede2ffd4cc2cdb5b94e566b11662`.
That is the manifest-index digest of `busybox:1.36` on Docker Hub, resolved from
the registry API rather than copied from a tag:

```sh
token=$(curl -s "https://auth.docker.io/token?service=registry.docker.io&scope=repository:library/busybox:pull" \
  | python3 -c 'import sys,json; print(json.load(sys.stdin)["token"])')
curl -sI -H "Authorization: Bearer $token" \
  -H "Accept: application/vnd.oci.image.index.v1+json" \
  https://registry-1.docker.io/v2/library/busybox/manifests/1.36 \
  | grep -i docker-content-digest
```

The `docker-content-digest` response header is the digest recorded here. A tag
would let the image move under a fixed version, so the version would no longer
describe what actually ran. To update an image, resolve the new digest the same
way, replace exactly that line, and explain the update in the pull request.

## Validate locally

CI runs the published validator image over this tree: no checkout of the
platform and no Go toolchain. From the repository root:

```sh
docker run --rm --network none \
  -v "$PWD":/config:ro \
  ghcr.io/agentarchdev/agentarch/factoryctl@sha256:138204537fcb0d4c50af8f4ed1482581aff4610e36e3f2b5771d1327846a448f \
  validate --source=/config
```

The image digest is pinned so a review validates against the loader that will
publish the tree; update it in the same change as the workflow. The command
exits zero and prints the workspace and agent counts when the tree is valid. To
exercise the platform ceilings explicitly, add
`--policy-max-timeout-seconds 86400 --policy-max-budget-usd 50`; a workspace
maximum above either value is a finding.
