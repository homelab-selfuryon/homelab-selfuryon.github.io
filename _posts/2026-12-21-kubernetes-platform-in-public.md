---
title: "A small company's Kubernetes platform, built in public"
description: "How the homelab-selfuryon org works end to end: pull-only GitOps of signed OCI artifacts, a lockfile per cluster, least privilege generated from one list, and one CUE file per app. With the decisions behind each part and the alternatives I rejected."
image: /assets/img/delivery.jpg
reading: about 30 minutes
---

Most GitOps examples stop at "a controller syncs a folder of YAML". That part is easy. The hard
questions start right after it: who is allowed to produce what the cluster runs, how a version gets
from upstream to production without surprises, what a broken chart can damage, and how a product
team ships without learning Kubernetes.

[`homelab-selfuryon`](https://github.com/homelab-selfuryon) is my attempt to answer those questions
in public. It is a GitHub organization built as a worked example of how a **small company's
platform team** could run Kubernetes with **secure defaults**, and how **product teams** ship onto
it without an internal developer portal and without writing Helm charts. Everything is described
in **CUE**. It runs on one mini PC at home, so the point is the shape of the system, not its scale.

This article walks through how it works, part by part, and for each part points at the decision
behind it. The decisions are written down in
[`meta/decisions.md`](https://github.com/homelab-selfuryon/meta/blob/main/decisions.md) with their
dates and the alternatives that were rejected; that file may be the most useful thing in the org.

**In short:**

- **Pull only.** CI renders every manifest, signs it with cosign keyless and publishes it as an OCI
  artifact. No CI job has cluster credentials. Flux and Argo CD pull artifacts by digest and never
  read git.
- **A lockfile per cluster.** Every chart and every container image, Talos and Flux included, is
  pinned by digest in `pins.json`. Renovate proposes, a promote step with a written policy moves
  versions, and admission lets in only the images of the render.
- **Least privilege written once.** Each platform component declares the cluster-scoped objects it
  may create; that one list becomes a CI check, the component's own RBAC and an admission policy.
- **One CUE file per app.** A team writes `deploy.cue`; the platform renders the Deployment,
  network policy, route, database and secret access, per environment.

## The map

The org has eleven repositories. Each has one job and a written contract with the others
([`meta/delivery.md`](https://github.com/homelab-selfuryon/meta/blob/main/delivery.md)).

| Repository                 | What it is                                                                                                     |
| -------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `meta`                     | The map: guides, contracts between repositories, decisions, security baseline.                                 |
| `catalog`                  | Teams and apps, declared once in CUE. Every repository that needs them gets its view as a PR.                  |
| `platform-terraform`       | OpenTofu for the GitHub org itself (repositories, rulesets, teams, environments) and for OpenBao.              |
| `github-workflows`         | Reusable workflows: build, sign, render, publish, open the PR to `gitops`. Their identity is the trust anchor. |
| `platform-kit`             | The paved road: the CUE `#App` schema and the devenv module for Rust apps.                                     |
| `platform-components`      | Cluster definitions (Talos), platform components, Kyverno policies, teams. Releases one artifact per cluster.  |
| `gitops`                   | What runs where: digests per cluster and per app environment, rendered to Flux and Argo CD objects.            |
| `rust-app-template`        | The GitHub template a new app starts from.                                                                     |
| `notes-api`, `notes-stats` | Two example apps: a REST API with Postgres, and a service that calls it with a projected ServiceAccount token. |
| `.github`                  | Org profile and the shared Renovate preset.                                                                    |

The stack, by layer:

| Layer                    | Tools                                                                     |
| ------------------------ | ------------------------------------------------------------------------- |
| Nodes and network        | Talos, Cilium (network policy, host firewall, Hubble)                     |
| Delivery                 | Flux Operator, Argo CD, cosign                                            |
| Admission                | Kyverno (CEL policies)                                                    |
| Ingress and certificates | Envoy Gateway (Gateway API), cert-manager, external-dns                   |
| Data and secrets         | CloudNativePG, local-path provisioner, OpenBao + Secrets Store CSI driver |
| Metrics and cost         | VictoriaMetrics, OpenCost                                                 |
| Code and tooling         | CUE, devenv, Renovate, OpenTofu, octo-sts                                 |

## The shape: pull-only, rendered, pinned by digest

![Pull-only GitOps: app repositories and platform-components publish signed OCI artifacts and open PRs with new digests to gitops; the cluster pulls and verifies.](/assets/img/delivery.jpg)

Three rules shape everything else.

**Pull, never push.** No CI job holds cluster credentials. CI publishes signed artifacts to GHCR,
and the cluster pulls them. The only ways in from outside are the private access network and an
offline break-glass path. A leaked CI token can publish an artifact, but it cannot make the cluster
run it: the artifact still has to be pinned in a reviewed PR and carry the right signature.

**Rendered, not templated, in the cluster.** Upstream charts and the apps' `deploy.cue` are
rendered in CI. What a reviewer sees in the PR diff is exactly what the cluster applies: plain
Kubernetes objects, no values files resolved somewhere at runtime.

**OCI artifacts by digest, not git.** Neither Flux nor Argo CD reads a git repository. Every
artifact is content-addressed and pinned by digest in `gitops`. Rollback is a revert of a one-line
change there; the old artifact is still in the registry and still signed.

### Source repositories release, `gitops` only pins

The split I settled on is the one Rust developers know from `Cargo.lock`: each source repository
keeps its own **input lock** and publishes its own artifact, and `gitops` holds the **output lock**,
what runs where.

- An app keeps `Cargo.lock` and its `cue.mod`; a release renders its manifests for every
  environment into one artifact. Promotion moves the same digest from staging to prod.
- `platform-components` keeps a `pins.json` per cluster and publishes one artifact per cluster.
- `gitops` holds only data: small version files (`{version, digest}`, plus the source for readers)
  from which CUE renders thin Flux and Argo CD objects. A release PR can change a digest and nothing
  else. On merge, `gitops` publishes its own render as a signed artifact per cluster, and that is
  what Flux pulls.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/assets/img/diagrams/gitops-prs-dark.png">
  <img alt="Three kinds of pull requests to gitops: a platform release moves clusters/<cluster>/releases.json and the platform approves it; an app release moves staging.json and auto-merges after checks; an app promote moves prod.json and the team approves it. After merge gitops publishes, Flux verifies and applies, Argo CD syncs each app as its team." src="/assets/img/diagrams/gitops-prs-light.png">
</picture>

Rejected along the way:

- <del>Rendered YAML committed to git</del>: huge diffs nobody reads, merge conflicts between
  unrelated releases, and the repository turns into a dump of generated files.
- <del>Input and output locks both in `gitops`, render in `gitops` CI</del>: two steps per change,
  and the render logic lives away from the code it renders.
- <del>`gitops` polls the registry instead of receiving PRs</del>: no review point and no
  place to put the checks.

## What a product team writes

![One CUE file per app: deploy.cue with name, team, port, size, public, database and network, and what it renders per environment.](/assets/img/deploy-cue.jpg)

A team writes Rust and one file:

```cue
package deploy

import "github.com/homelab-selfuryon/platform-kit/app"

app.#App & {
	name:     "notes-api"
	team:     "notes"
	port:     8080
	size:     "small"
	public:   true
	database: postgres: {}
	network: allowFrom: [{app: "notes-stats"}]
}
```

From that, platform-kit renders per environment: a Deployment and Service with the hardened
defaults (Pod Security `restricted`, read-only root filesystem, all capabilities dropped, no token
automount), an HTTPRoute and DNS name if the app is public, a CiliumNetworkPolicy that opens only
what is declared (here: `notes-stats` may call it), a CloudNativePG `Cluster`, and secret access
through OpenBao. Images are always by digest, signed in CI. An app that sets `metrics: true` gets a
separate metrics port that only VictoriaMetrics may reach and that never goes through the Service
or the Gateway, so `/metrics` is not public even for a public app.

The schema makes the right thing easy, but it is not the fence. Admission is: Kyverno checks the
same rules in the cluster, so a hand-written manifest that skips the schema gets nowhere. The
security baseline puts it as "schema is convenience, admission is the fence".

### Why not an IDP, Helm charts, or an existing app model

At this scale the alternatives cost more than they give. Backstage-style portals, Kratix,
KusionStack, Humanitec and similar tools all add a product to run and learn. KubeVela is the
closest in spirit (it uses CUE too), but CUE plus GitOps gives the same result without CRDs and a
controller. Timoni is a real alternative and I like it, but it was still 0.x when I started.
A per-app Helm chart puts the whole Kubernetes surface in front of every team. The `#App` schema
is closer to Score or OAM: small, custom, and owned by the platform.

### A thin template, the logic in versioned dependencies

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/assets/img/diagrams/paved-road-dark.png">
  <img alt="An app repository is created from rust-app-template and gets platform-kit, github-workflows and the .github Renovate preset as versioned dependencies; platform-terraform configures the repository, its environments and OpenBao roles." src="/assets/img/diagrams/paved-road-light.png">
</picture>

`rust-app-template` is copied once and then belongs to the team. Everything that has to keep
evolving comes as a pinned dependency that Renovate bumps: the CUE module and devenv module from
`platform-kit`, the reusable workflows from `github-workflows` (pinned by commit SHA), the Renovate
preset from `.github`. There is no template sync tool, because there is nothing to sync.

### `#App` is an API

Once many apps depend on one schema, a schema change is an API change, and the checks have to
scale with the number of apps:

- **Versions.** Inside `@v0` an update never breaks a `deploy.cue` that the previous release
  accepted. A breaking change is a new major, the old one keeps getting fixes until apps have
  moved, and a deprecated field stays valid for a while and is announced in the release notes.
- **Waves by tier.** Every app has a tier in the catalog. Renovate brings a new platform-kit to
  tier-3 apps right away, to tier-2 after two days and to tier-1 after five.
- **Each app's CI is the gate.** A reusable `render-diff` job renders staging and prod at the PR's
  base and head. A Renovate PR whose render changes is not merged automatically; it waits for a
  person who can read the diff.

Rejected: <del>render every app on every platform-kit PR</del>, which works for two apps and not for
two hundred, and <del>a schema subsumption check</del>, because the CUE CLI has none and the
OpenAPI export fails on the schema's disjunctions.

### The app lifecycle

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/assets/img/diagrams/app-change-dark.png">
  <img alt="Pull request: CI and an optional preview. Release: release-please, tag, signed image and manifests, PR to gitops staging.json that auto-merges. Promote: from the tag, PR to gitops prod.json that the team approves. Cluster: gitops publishes, Flux applies, Argo CD syncs as the team." src="/assets/img/diagrams/app-change-light.png">
</picture>

1. **Pull request.** CI runs the toolchain checks (format, clippy, tests, `cargo deny`), `cue vet`
   of `deploy.cue` and workflow lint. A job called `final-check` is the one required check.
   **Previews are opt-in:** the label `preview` builds an image and manifests signed with a
   separate _preview_ identity, which staging and prod never accept. An Argo CD ApplicationSet
   creates `<team>-pr-<n>`, with its own database if the app has one; closing the PR removes it, and Kyverno deletes the
   empty namespace within the hour.
2. **Release to staging.** release-please keeps a release PR with the next version from
   Conventional Commits. Merging it tags `v<version>`, and the reusable `app-release` workflow
   builds the image from a Containerfile (distroless runtime, bases by digest) with SBOM and
   provenance, renders the manifests for every environment, signs both with cosign keyless, and
   opens a PR that moves `apps/<team>/<app>/staging.json`. That PR auto-merges once `gitops`
   verifies the signature.
3. **Promote to prod.** A person runs the `promote` workflow **on the tag**. It resolves the same
   manifests digest, verifies it, and opens the PR for `prod.json`. CODEOWNERS make the team the
   owner of its own `prod.json`, so with required code-owner review the platform cannot ship a
   team's prod alone, and one team cannot touch another's.
4. **Rollback** is a revert of that PR.

A merge to `main` alone deploys nothing: staging starts at a tag, prod at a person's decision.
GitHub Environments `staging` and `prod` exist in every app repository, but as **identity**, not as
a gate: the OIDC token carries `environment:<env>`, so only the release workflow running in that
environment can get a token for `gitops`. The gate is the PR.

### A new app is one PR

Teams and apps live in the `catalog` repository: one CUE file per team with its apps, on a schema
with defaults. On merge, catalog CI generates one `catalog.json` and opens a PR with it in
`platform-terraform` (GitHub team, the repository created from the template, environments, OpenBao
roles), `platform-components` (namespaces, quotas, RBAC, Argo CD AppProjects) and `gitops` (app
registration, CODEOWNERS). Each of them validates the file with its own checks.

Before the catalog, a team with one app took four or five PRs in three repositories, in the right
order, and nothing checked that they agreed. The rule that keeps the catalog small: **the catalog
holds facts, each system holds its own settings.** A team's description and an app's tier are
facts several repositories read; quotas are a setting only `platform-components` reads, so they
live there.

## The platform side

`platform-components` describes every cluster in CUE. A component is an upstream chart rendered
with `helm template` from typed CUE values, plain objects, or both. CI renders a cluster into
**sets**, applied in a fixed order:

| Set        | Contents                                                                        |
| ---------- | ------------------------------------------------------------------------------- |
| `rbac`     | namespaces and the per-component Flux ServiceAccounts with their RBAC           |
| `system`   | Cilium, Flux Operator, Kyverno, cert-manager, OpenBao and the other operators   |
| `policy`   | the Kyverno policies and the host firewall                                      |
| `platform` | Argo CD, Gateways, ClusterIssuers, everything that uses the operators           |
| `tenants`  | one component per team: namespaces, quotas, deploy ServiceAccounts, AppProjects |

Policies arrive before what they police. All sets go out as **one signed artifact per cluster**,
a directory per set, tagged with a hash of its content, so an unchanged platform is not pushed
again. One artifact means one digest to move or revert, and a component always arrives together
with its ServiceAccount. I started with one artifact per set and cluster and dropped it: five
digests that can drift apart, to allow holding one set back, which nothing needed.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/assets/img/diagrams/platform-change-dark.png">
  <img alt="Renovate bumps latest.json, promote copies versions into a cluster's pins.json; the PR renders, checks and shows an object diff; on main a signed cluster artifact is pushed and a PR to gitops releases.json opened for the platform to approve; after merge gitops publishes, Flux verifies and applies set by set." src="/assets/img/diagrams/platform-change-light.png">
</picture>

Every PR to `platform-components` renders every cluster, checks every cluster-scoped object against
its component's whitelist (more on that below), runs kubeconform, and runs the rendered Kyverno
policies over the render, once per component and as that component's Flux ServiceAccount, so rules
that look at who makes the request are exercised too. A PR comment shows the object-level diff
against `main`. A Renovate PR is also checked against what it will lead to: CI applies the
promotion each cluster would get and renders and checks again, so a chart that needs an image
`latest.json` does not have yet fails in the Renovate PR, not later in the promote PR. On merge, the release workflow renders again, pushes and signs the cluster artifact, and opens a PR to
`gitops`. The platform approves that one by hand.

### Rendered by default, HelmRelease with a reason

Rendering in CI has one real cost: Helm hooks. The render script keeps or drops each kind of hook by
an explicit policy (install hooks become plain objects, the rest are dropped). That is fine for
most charts. Kyverno is the exception: its post-upgrade hook migrates stored resources to new CRD
versions, and its pre-delete hook removes the webhooks so that removing Kyverno cannot lock the API
server. Dropping those would be dangerous, so Kyverno is a Flux `HelmRelease`, from the same OCI
chart pinned by digest. CI still renders it approximately, so the whitelist check, the policies and
the PR diff still cover it. A component can only be a HelmRelease with a written reason.

## Versions: a lockfile per cluster

![pins.json, a Cargo.lock for clusters: Renovate updates latest.json, promote copies versions into clusters/<name>/pins.json; charts and every container image pinned by digest.](/assets/img/pins.jpg)

Renovate never touches a cluster. It bumps chart versions and digests in `registry/latest.json`.
A **promote** step (`cue cmd promote -t to=<cluster>`) copies versions into that cluster's
`pins.json` and opens a PR whose body lists every change, from and to, and everything it skipped
and why. The next cluster is promoted from the previous one, not from `latest`.

Promotion follows a written policy instead of "take the newest":

- **Holds**: a component can be held on all clusters or on one, with a reason, a date and an
  optional end date.
- **Never downgrade.** A rollback is an explicit edit of `pins.json`.
- **New majors only by name.** A major version, a changed suffix or a version the script cannot
  parse moves only for a component named in the run, and a major also needs `allow_major`. This
  rule exists because an early, plain promotion from `latest` moved PostgreSQL from 18 to 19, which
  needs a data migration.

The test cluster promotes by itself: a merged Renovate PR runs promote, and the promote PR
auto-merges when its checks pass. There, the policy is the gate and the render checks are the
review. The release PR to `gitops` that follows is still merged by a person.

### Every image by digest, and admission enforces it

Pinning charts is not enough: a chart refers to images by tag, and tags move. So every container
image is an entry of its own, `<component>:<image>`, in `latest.json` and `pins.json`, bumped
together with its chart. The render pins every container to `tag@digest` and **fails** on an image
without a digest or one older than its chart asks for.

The same goes for everything else that can move under you:

- OCI charts by digest; charts that only exist in git by the commit of their release tag.
- Flux itself comes from the distribution embedded in the flux-operator image, pinned by digest,
  not from the public manifests artifact whose `latest` moves.
- Talos' own images (control plane, kubelet, CoreDNS, installer) are pinned in the repository too;
  a Kubernetes upgrade is a change there plus `talosctl apply-config`.

In the cluster, the Kyverno policy `platform-images` admits outside tenant namespaces **only the
images of the render, by exact digest**. The `system` set is the exception: it rolls out before the
policies, so a new Cilium image would otherwise wait for a list that arrives after it. There the
rule is "this repository, with a digest".

Rejected: <del>verify upstream signatures instead</del>, because not every upstream signs (it can be
added per component later); <del>any digest, no list</del>, which leaves any image from half a
dozen registries open.

## Signatures, and two traps worth knowing

Every signature is cosign keyless: the GitHub OIDC token goes to Fulcio, and there are no signing
keys to store or rotate.

| Artifact                | Signed in                                                 | Checked by                                                              |
| ----------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------- |
| app image and manifests | the reusable `app-release` workflow in `github-workflows` | the `gitops` verify check; Kyverno for every pod image, per environment |
| platform artifact       | `platform-components`' own release workflow, on `main`    | Flux                                                                    |
| `gitops` render         | `gitops`' own publish workflow, on `main`                 | Flux                                                                    |

**Trap one: reusable workflows and Flux.** Flux verifies a keyless signature by issuer and subject
only. When a reusable workflow signs, the certificate subject names the _reusable_ workflow, not
the caller's branch. If `platform-components` signed through a shared workflow, any branch of it
could publish an artifact that Flux accepts. So the artifacts Flux verifies are signed in a job
defined in the publishing repository itself, and the subject ends in `@refs/heads/main`.

**Trap two: pinning by SHA and forks.** App artifacts are the opposite case: they _should_ be
signed by the platform's reusable workflow, so an app repository cannot sign something the platform
accepts on its own. Callers pin that workflow by commit SHA, which means the accepted identity has to
allow any ref. But a commit in a fork is reachable by SHA through the parent repository, so a fork
could produce a signature that looks like ours. The `gitops` verify check closes this: it reads the
signing commit from the certificate and requires it to be on `github-workflows`' `main`.
<del>Accept tags only</del> was the other option; it gives up SHA pinning.

Argo CD cannot verify OCI signatures. That is a deliberate, written deviation: the digest pinned in
a reviewed `gitops` PR is the integrity check, and the signature is verified on that PR.

## Least privilege in delivery

![Whitelist written once, enforced three times: each component declares the cluster-scoped objects it may create; CI checks the render, the component's own Flux ServiceAccount gets RBAC for exactly these, and a generated Kyverno policy denies anything else.](/assets/img/whitelist.jpg)

### Flux: one ServiceAccount per component

A single cluster-admin Flux means a compromised or simply broken upstream chart can do anything.
Here every component is its own Flux `Kustomization` with its own ServiceAccount, and the default
ServiceAccount has no rights. The RBAC is derived from the component's declaration. A bad chart is
contained to what its component may do, and the audit log names the component. Flux, Cilium,
Kyverno and the bootstrap RBAC run privileged, each with a written reason. This does not protect
against a compromised Flux controller, and the decision log says so.

The declaration is a **whitelist of cluster-scoped objects by exact name**, enforced three times:

1. **CI**: every cluster-scoped object in the render must match it, or the PR fails.
2. **RBAC**: the component's ServiceAccount may create those kinds and nothing else.
3. **Admission**: a generated Kyverno policy checks names and API groups, which RBAC `create`
   cannot restrict.

Another policy stops a Kustomization from borrowing another component's ServiceAccount. A known
gap, also written down: the _contents_ of a whitelisted ClusterRole are not inspected, only its
name. Charts are pinned by digest and every render change is a reviewed diff, which I accept here.

### Argo CD: headless, and acting as the team

Flux runs the platform; Argo CD runs the tenants. Argo CD is not used for platform components: it
would need cluster-admin and cannot verify signatures. And it cannot widen its own rights, because
Flux installs it.

- **Headless.** No API server, UI, Dex, notifications or plugins. Nothing to log into, no tokens
  to leak. Teams see their state through Kubernetes RBAC.
- **No git access.** Sources are the apps' OCI manifest artifacts, by digest.
- **Impersonation.** Every Application syncs as the target namespace's `deployer` ServiceAccount,
  whose Role covers only the kinds an app renders: no Secrets, no RBAC objects, no `pods/exec`.
  The controller itself reads a fixed list of kinds and may impersonate only those ServiceAccounts.
- **An AppProject per team**, owned by the platform: the team's repositories as sources, its own
  namespaces as destinations, nothing cluster-scoped.
- A team's staging and prod Applications live in its own `argocd-<team>` namespace, where it can
  read them and their events and nothing else of Argo CD. Previews have to stay in `argocd-system`
  (an ApplicationSet's Applications live in its own namespace, and ApplicationSets in several
  namespaces make the controller watch Secrets cluster-wide), and a Kyverno policy holds the
  preview deployer to `<team>-pr-<n>` namespaces only.

## Tenant isolation and Kyverno

![Secure by default: signed artifacts, pull only, exact images, least privilege, tenant isolation, no secrets in git.](/assets/img/security.jpg)

A tenant namespace gets, without asking for any of it:

- Pod Security `restricted`, quotas and limit ranges;
- default-deny ingress and egress in Cilium, each app opening only what its `deploy.cue` declares:
  the team's own namespaces, kube-dns, named FQDNs and, if declared, the API server;
- images only from the org's registry, signed for that environment and pinned by digest;
- no exec, attach, port-forward or ephemeral containers, and no ServiceAccount token Secrets;
- host names only from the team's own names, on its environment's Gateway;
- secrets as files from OpenBao, never as Kubernetes Secrets.

All Kyverno policies are CEL (`policies.kyverno.io/v1`), in Enforce mode unless stated otherwise,
rendered with the cluster and run over the render in CI. By purpose: supply chain (images by digest,
signatures per environment, the render's images only, allowed registries), tenant boundaries (no
shell access, no cluster-scoped objects, network policies, routes, Postgres clusters, the preview
scope), platform delivery (the component whitelist, namespaces, ServiceAccounts of Kustomizations
and HelmReleases), and defaults (the generated default-deny, limits, quotas, cleanup of finished
pods and empty preview namespaces).

### One thing that bit me

The `tenant-network-policies` policy says, roughly, "every ingress rule in a tenant network policy
must name its peers". Sensible: a rule with only ports and no peers admits anyone. But the
default-deny policy that the platform _generates_ for every tenant namespace is `ingress: [{}]`,
which in Cilium means "admit nothing", and which, by the letter of the rule, has no peers. The
validation policy rejected the generated object, so a new tenant namespace would have come up
without its default-deny. The only signal was a failing policy report.

The fix was one condition (an empty rule is allowed) and, more importantly, a test: the policy test
suite now includes the generated object. Policies that generate objects have to be tested against
each other, not only against what users write.

## Secrets and tokens

**OpenBao runs in the cluster from day one, without External Secrets Operator.** Apps get secrets as
**files** through the Secrets Store CSI driver with the OpenBao provider, authenticated by their own
ServiceAccount (Kubernetes auth). No Kubernetes Secret is created for a tenant secret. Each app has
a role per environment, bound to its ServiceAccount in `<team>-<env>`, with a policy for its own
path only. OpenBao's configuration (auth, mounts, policies, roles) is code in `platform-terraform`.

There are two written exceptions: components that insist on a Kubernetes Secret (the DNS provider
token for cert-manager and external-dns) get one synced by the CSI driver, allowed only in
`*-system` namespaces; and CloudNativePG's generated app credentials are a Secret for now.

Rejected: <del>a SaaS secrets manager with ESO</del>, which needs a static credential in the cluster
(or the SaaS calling a private API server for Kubernetes auth); <del>SOPS or Sealed Secrets</del>,
because encrypted secrets in public git are still secrets in public git.

**No personal access tokens and no stored Actions secrets anywhere.** Cross-repository PRs and tag
pushes go through [octo-sts](https://github.com/octo-sts/app): a workflow exchanges its OIDC token
for a short-lived GitHub token under a trust policy that lives in the _target_ repository and pins
the workflow, event, ref or environment. The OIDC token carries custom repository properties (`owner-team`,
`kind`), so a trust policy can say "any app repository" instead of listing names.
The default `GITHUB_TOKEN` is read-only and cannot open or approve PRs.

Using the public octo-sts instance is an accepted, written risk: its GitHub App has broad
permissions and is shared with other users. Rulesets still block pushes to `main` (the App is no
bypass actor), releases need our own workflow identity and a tag on `main`, and every artifact goes
through the verify check. For a real company the next step would be a self-hosted octo-sts.

## GitHub and the tooling, as code

**The GitHub org is OpenTofu** in `platform-terraform`: org settings, repositories, teams, custom
properties, environments, rulesets, the Actions policy. Local state, with an `import {}` block for
everything that existed before, so a lost state can be rebuilt from code. The owner applies by hand;
CI only lints. GitHub Free has no org-level rulesets, so the same two rulesets are created in every
repository: the default branch (PRs, signed commits, linear history, no force-push, one required
check `final-check`), and immutable `v*` tags, because tags are the release identity that
signatures and digests refer to. The Actions policy allows GitHub's own actions plus an explicit
list, and requires every action to be pinned by commit SHA.

One honest exception: this org has one maintainer, and GitHub never lets an author approve their own
PR. A required code-owner review could only be met by bypassing the ruleset, and a bypass skips the
required checks too. So review is not required here, while PRs, signatures and checks are. The
decision log says plainly that a real organization must not copy this.

**devenv everywhere.** Every repository gets its tools from devenv, and CI runs the same commands
through `devenv shell`, so laptops and CI use the same versions. Shared layers (git hooks for
secrets and private keys, formatters, workflow linters, the CUE build) come from `platform-kit`.
Images are not built with Nix: a multi-stage Containerfile with buildx gives SBOM and provenance with
less machinery. A weekly workflow refreshes `devenv.lock`; Renovate bumps everything else.

One example of how strict gates behave in practice: the first release scan (critical, fixed-only
vulnerabilities) stopped every app release because the Debian 12 distroless image had stopped
receiving rebuilds and still shipped an old `libssl3`. The binaries do not even link OpenSSL (TLS is
rustls), but the gate is about the image, not about reachability, and a per-package exception would
outlive its reason. The fix was to move build and runtime images to Debian 13 together.

## The cluster and the network

One node, Talos, Cilium with the host firewall in default-deny. Nothing is exposed to the internet.
external-dns writes the Gateway's **private** addresses (a LAN address and an IPv6 ULA address) to
public DNS: anyone can resolve the names, nobody outside can reach them. At home the LAN works
directly; elsewhere the ULA prefix is routed over NetBird by a routing peer that runs in the cluster.
Certificates come from cert-manager with DNS-01. Break-glass does not depend on NetBird: an offline,
encrypted talosconfig and admin kubeconfig plus the home LAN.

Ingress is Envoy Gateway (Gateway API), one Gateway per environment; teams only write HTTPRoutes,
through `#App`. Databases are CloudNativePG, one cluster per app and environment, so a preview gets
its own database that lives and dies with the PR, and one app's upgrade or restore never touches
another. Metrics are a single-node VictoriaMetrics that scrapes the kubelets by itself (no operator,
no node-exporter); OpenCost uses it for showback per team and environment. Kubelet serving
certificates come from the cluster CA through a CSR approver that checks node names and IPs, so
nothing scrapes the kubelet with `insecure-skip-verify`.

## Ordering traps of a set-by-set rollout

Applying sets in order, with Flux dry-running every object of a component before creating any, has
some sharp edges. The ones I hit:

- **A new ClusterRole name.** The admission whitelist in the cluster knows only the names of the
  release already running. So the policies' ClusterRoles ship one set _after_ the policies that
  whitelist them.
- **A RoleBinding to a Role of the same component** needs `bind` on that Role's name: otherwise the
  API server looks the Role up during Flux's dry-run, before it exists, and answers "not found".
- **A new GeneratingPolicy with `generateExisting`** runs once when it arrives, before its RBAC in
  the next set, and does not retry. Only new triggers generate.
- **A PostgreSQL major upgrade** takes three releases: add the new major to the image catalog next
  to the old one, raise the major in platform-kit so each app upgrades in place as it takes the
  release, then drop the old major. Clusters and apps release separately, so one of them is always
  ahead; doing it in one step was rolled back.

## Trade-offs and what is missing

- **Single node, no HA**, by design. The point is the shape.
- **No backups yet.** The configuration is all in git and the cluster can be rebuilt from it; the
  data (databases, OpenBao) cannot. Backups and DR (CloudNativePG with Barman Cloud, OpenBao
  snapshots, etcd) are the next big item.
- **No off-cluster API audit log and no alerting yet.** Metrics are there; logs, alerts and a
  tamper-proof audit trail are not.
- **Human identity for web UIs** is open; for now nothing has a UI, which is also a choice.
- **Disk encryption** waits for a reinstall with Secure Boot on.
- **One maintainer**, so no required reviews (see above), and the **public octo-sts** instance.
- **ClusterRole contents** are pinned by name and reviewed as diffs, not inspected by a policy.

## Where to start reading

- [`meta`](https://github.com/homelab-selfuryon/meta): start with the README, then the three guides:
  [GitOps architecture](https://github.com/homelab-selfuryon/meta/blob/main/gitops-architecture.md),
  [platform release lifecycle](https://github.com/homelab-selfuryon/meta/blob/main/platform-lifecycle.md)
  and [app release lifecycle](https://github.com/homelab-selfuryon/meta/blob/main/app-lifecycle.md).
- [`decisions.md`](https://github.com/homelab-selfuryon/meta/blob/main/decisions.md): every decision
  with its date and the rejected alternatives, and the open questions.
- [`platform-components`](https://github.com/homelab-selfuryon/platform-components): components,
  the render, the policies and their tests.
- [`notes-api`](https://github.com/homelab-selfuryon/notes-api): what a product team actually
  writes.

Questions, criticism and "we do this differently" are very welcome, as an issue in `meta` or
wherever you found this article. I am especially curious how others handle per-cluster version
pinning, and Helm hooks when charts are rendered in CI.
