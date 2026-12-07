---
index: UHPC017
title: Charm and product promotion criteria for Charmed HPC
---

# Charm and product promotion criteria for Charmed HPC

## Abstract

This specification defines the testing and release hygiene required to promote Charmed
HPC artifacts along the Charmhub risk ladder `edge -> beta -> candidate -> stable`, at
three levels:

- **Charm**: an individual Ubuntu Juju charm.
- **Component**: a set of charms promoted as a set because they only deliver their
  purpose together, such as the Slurm charms. A component is not a repository (A.1.2).
- **Product**: all Charmed HPC components deployed together.

Part A gates `edge`, `beta`, and `candidate` at the charm and component levels. Part B
defines product testing, which happens once, as a single **product validation
campaign** against revision-pinned `candidate` artifacts. Passing it makes both the
product and its constituent charm revisions eligible for `stable`.

```mermaid
graph TD
    A["charm: edge"] --> B["charm + component: beta"]
    B --> C["charm: candidate"]
    C --> D["pool at candidate"]
    D --> E{"product manager starts campaign?"}
    E --> F["freeze manifest with pinned revisions"]
    F --> G["Phase 1: assembly and smoke"]
    G --> H["Phase 2: functional and compatibility"]
    H --> I["Phase 3: upgrade, rollback, scale"]
    I --> J["required charms eligible for stable"]
    I --> K["Phase 4: sustained load and chaos"]
    K --> L["exit sign-off"]
    L --> M["product: stable"]
    G -- fail --> N["fix, new revision, re-enter edge"]
    H -- fail --> N
    I -- fail --> N
    K -- fail --> N
    N --> A
```

## Rationale

Charmed HPC is made of cooperating charms that are promoted independently but consumed
together. Without defined criteria at each level, it is hard to know what evidence
justifies a promotion or how mature the product is.

Full-stack product testing is the most expensive evidence the project produces: the
largest environment, the longest runtime, the most human attention. Spending it on `edge`
and `beta` artifacts yields little durable signal, because those revisions are superseded
before results can be acted on and failures against moving artifacts are hard to
attribute. A product ladder running in parallel with every component's own ladder also
multiplies out badly as components are added.

Cross-component effort therefore belongs where artifacts are frozen and
production-shaped. Up to `candidate`, a component proves only what it can about itself,
which is where integration defects are cheapest to find and attribute. At `candidate`,
revisions pool until the product manager starts a campaign, which tests only what emerges
from assembling the components. Passing it unlocks `stable` for the product and its
constituents alike, so no charm reaches `stable` unproven in the assembled stack.

The model is grounded in:

- The Charmhub [track + risk channel](https://juju.is/docs/juju/channel) release model.
- The [Charmed HPC contributing guide](https://github.com/canonical/hpc-team/blob/main/CONTRIBUTING.md).
- Common industry progressive-delivery practice (alpha/beta/RC/GA with bake time,
  long-duration reliability testing, and staged sign-off).

## Specification Part A: Charm and component promotion criteria

### A.1 Purpose and scope

This part defines what testing and release hygiene must be satisfied to promote a charm
along the Charmhub risk ladder:

```
edge  ->  beta  ->  candidate  ->  stable
```

It is written to be reusable for any charm or component, and uses the
`canonical/slurm-charms` monorepo (`slurmctld`, `slurmd`, `slurmdbd`, `sackd`,
`slurmrestd`) as the worked example. Part B defines the campaign, which is a
prerequisite for the `stable` gate in A.4.4.

#### A.1.1 What a "promotion" is

A promotion moves a specific charm revision from one risk channel to the next
*within the same track* (for example, `latest/edge` -> `latest/beta`, or
`24.11/beta` -> `24.11/candidate`). Promotion never rebuilds the artifact: the same
revision that passed the lower channel is what gets released to the higher one. This
is the standard "build once, promote the artifact" principle.

#### A.1.2 Charm, component, and product

This follows the CC008 hierarchy of artifact (single charm), component, and product (the
full deployment). Each tier answers a question the tier below it cannot.

| Tier          | Scope | Question it answers | Gated at |
|---------------|-------|---------------------|----------|
| **Charm**     | One charm revision, plus whatever it must relate to in order to function | Does this charm behave correctly | A.4.1 (`edge`) onward |
| **Component** | A set of charms promoted as a set, plus the external dependencies they need | Do these charms cooperate and deliver their own user journey | A.4.2 (`beta`) onward |
| **Product**   | All Charmed HPC components deployed together | Does the assembled stack deliver a real HPC user journey | Part B campaign, at `candidate` |

A component boundary is drawn by **what must be promoted as a set**, not by repository,
and it cuts both ways: charms sharing a repository that are independently useful and do
not integrate with each other are separate components, while charms in different
repositories that only deliver their purpose together are one component.

| Component           | Repositories | Charms promoted as a set |
|---------------------|--------------|--------------------------|
| Slurm               | `canonical/slurm-charms` | `slurmctld`, `slurmd`, `slurmdbd`, `sackd`, `slurmrestd` |
| Identity            | `canonical/sssd-operator`, `canonical/openssh-operator` | `sssd`, `openssh` |
| Filesystem (CephFS) | `canonical/filesystem-charms` | `cephfs-server-proxy`, `filesystem-client` |
| Filesystem (Lustre) | `canonical/filesystem-charms`, `canonical/lustre-server-operator` | `lustre-server-proxy`, `lustre-server`, `filesystem-client` |
| Apptainer           | `canonical/apptainer-operator` | `apptainer` |

The Slurm charms are only a workload manager together. Identity spans two repositories
because neither charm delivers cluster access alone: SSSD supplies directory-backed
identity, OpenSSH consumes it over `ssh-config`, and "a user can log in" is the outcome
they jointly produce. The filesystem components are per flavour because a mount is only
meaningful as a server-and-client pair, and the flavours are independent, so a CephFS
defect must not hold back Lustre. Lustre has two backends, `lustre-server-proxy` for an
externally managed filesystem and `lustre-server` for a charm-managed one, and its gates
run against both.

`filesystem-client` is a **shared member** of both filesystem components: a client
revision may be promoted only once it has cleared every flavour's gates, since one client
serves all of them, whereas a backend needs only its own flavour's gates. This asymmetry
is a reason to keep client-facing changes small and interface-stable.

`nfs-server-proxy` is not part of the product: with no NFS server charm to deploy, it
forms no promotion set and promotes on the Part A gates alone (A.4.4).

A single-charm component such as Apptainer collapses into the charm tier, its component
gates satisfied by its own integration suite.

### A.2 Channel and versioning model

#### A.2.1 Risk channels (the promotion ladder)

| Channel     | Audience                         | Intent                                                      | Stability contract |
|-------------|----------------------------------|------------------------------------------------------------|--------------------|
| `edge`      | Charm developers, CI             | Every merge to the tracked branch; may break at any time    | None |
| `beta`      | Early adopters, integration labs | Feature-complete for this version increment; component functional testing against the target base achieved | Deploys and passes full component functional and acceptance tests |
| `candidate` | Release validators, operators evaluating an upgrade | Release candidate; no known critical or high defects. Entry point for the campaign; revisions pool here | Production-shaped; upgrade and rollback verified |
| `stable`    | Production users                 | Supported, documented, backwards-compatible release, validated as part of the assembled product | Full support contract; guaranteed upgrade path from the previous `stable` |

#### A.2.2 Tracks

A Charmhub **track** groups a compatible line of the charm. For charms with an
upstream project that follows its own major/minor versioning (such as the Slurm
charms), tracks follow that upstream line, e.g. a `YY.MM` track (`track/25.11` in
git) plus `latest` for the current development line. Not every charm has an
upstream to track this way; for those, `latest` may be the only track, or tracks
may instead mark some other compatibility boundary (for example, a breaking
change to a relation interface).

Guidance:

- One track per independently-promoted compatibility line (e.g. per supported
  Slurm major line, where applicable).
- A single track/channel can support multiple Ubuntu bases and architectures at
  once (per the `platforms` entries in `charmcraft.yaml`); the base/architecture is
  not itself part of the track. Adding a new base or architecture is a new platform
  matrix entry that must re-clear the gates below.
- `latest` maps to the `main` git branch; `YY.MM` maps to `track/YY.MM`.

#### A.2.3 Current repository reality (baseline)

The gates below describe the **target** promotion process; gates not yet implemented are
marked *(target)*. Today `slurm-charms` CI publishes only to `*/edge` (`main` ->
`latest/edge`, `track/*` -> `<track>/edge`) via `canonical/charming-actions`, with
candidate and stable promotion manual. It runs `ops.testing` unit tests and `jubilant`
integration tests, with HA behind `--run-high-availability`, and deploys several of the
component's charms together, so the component tier is partly covered but has no dedicated
job-completion gate. It has no acceptance (BDD) suite.

Foundations that already exist elsewhere:

- `sssd-operator` and `openssh-operator` use `pytest-jubilant-bdd` and tag scenarios by
  `type` (`functional`, `solution`) and `risk` in `tests/integration/plans/`. The tiers
  here map onto that convention, with `component` added.
- `sssd-operator` tests against real **OpenLDAP**: an `ubuntu` unit seeded by cloud-init
  in a second model, surfaced to `sssd:ldap` through `ldap-integrator`, asserted with
  `getent passwd`. This is the stand-in A.4.2 prescribes, so identity `beta` needs no new
  mocking infrastructure.
- `openssh-operator` has a cross-charm scenario that deploys `sssd` from `latest/edge`
  and asserts SSSD's `AuthorizedKeysCommand` reaches the SSH config. It consumes `sssd`
  from a channel rather than packing both charms from source; that is the gap to close.
- `filesystem-charms` deploys `filesystem-client` with each backend and parametrizes the
  Lustre test over both backends, so the per-flavour gates mostly mean splitting an
  existing suite into promotion sets.

No campaign tooling exists yet; Part B is a *target* built on `charmed-hpc-benchmarks`
and `pytest-jubilant-bdd`.

### A.3 Testing dimensions

Each dimension is a class of evidence that a promotion gate can require. Test
plans for these dimensions use the test plan types defined in OO001:
functional, component, performance, reliability, and security.
Acceptance tests should be written in BDD style for clarity and maintainability.

| Dimension            | OO001 type  | Question it answers                             | Tooling |
|----------------------|-------------|-------------------------------------------------|---------|
| **Unit**             | N/A         | Does the charm logic behave correctly in isolation | `pytest` + `ops.testing` (Scenario/Context) via `just unit` |
| **Integration**      | functional  | Does the charm deploy, relate, and run against a live Juju/LXD | `jubilant` via `just integration` |
| **Component**        | component   | Do the charms promoted as a set cooperate and deliver their own end-to-end journey | `jubilant`, deploying the whole component plus its external dependencies |
| **Acceptance**       | functional  | Does the component satisfy user-facing behaviors end to end, expressed so a non-developer stakeholder can read them | `jubilant` today; `pytest-jubilant-bdd` Gherkin scenarios *(target)* |
| **Upgrade / refresh**| functional  | Can users move between revisions without data/config loss | `juju refresh` across revisions in a `jubilant` test *(target for full matrix)* |
| **Product**          | component   | Does the assembled stack deliver a real HPC user journey | See Part B |
| **Performance**      | performance | Does it meet scale and performance baselines    | Charm-level timings from the integration suite *(target)*; `charmed-hpc-benchmarks` covers product-level performance and scale (Part B) |
| **Reliability**      | reliability | Does it stay healthy under failure (HA)         | `--run-high-availability`; sustained load and chaos are product-level (B.3.5) |
| **Security**         | security    | Is the artifact free of unresolved critical/high vulnerabilities | CVE/dependency scans |

Sustained-load and chaos testing are deliberately absent from the charm and component
tiers. Both live in a single product-level phase (B.3.5).

#### A.3.1 Definitions

- **Unit tests** exercise charm handlers, config, actions, and libraries with a mocked
  Juju model. Every charm action must have test coverage: unit coverage where the
  action's logic can be exercised with a mocked model, integration coverage where the
  action requires a live deployment to be meaningfully tested.
- **Integration tests** deploy the packed charm to a real controller, form its
  relations, and assert active/idle status plus basic workload function. The minimal
  deploy-and-verify subset of these tests is used as a fast *functional* gate before
  deeper testing.
- **Component tests** deploy every charm of the component into one model, together with
  the external dependencies it needs, and verify both that the intra-component relations
  settle and that the component's own end-to-end journey completes.
- **Acceptance tests** express behaviors as `Given/When/Then` scenarios that a
  non-developer stakeholder can read (e.g. "Given a running cluster, When a user submits
  a batch job, Then it completes and returns output").
- **Upgrade / refresh tests** deploy revision N-1 (or previous stable), `juju refresh`
  to the candidate revision, and assert data/config preservation and healthy status.
  Rollback tests refresh back down and assert recovery.
- **Performance tests** cover horizontal/vertical scale and a performance baseline
  with an agreed regression budget.
- **Reliability tests** cover HA failover and resilience in non-ideal scenarios.
  Sustained, representative load over an extended period, and fault injection under that
  load, are product-level and run once per campaign (B.3.5).
- **Security tests** cover CVE/dependency scanning of the artifact and its
  dependencies, and checks that non-admin users cannot perform privileged
  operations.

### A.4 Per-channel promotion gates

Legend:

| Marker      | Meaning                                   |
|-------------|-------------------------------------------|
| **[CI]**    | Enforced automatically in CI              |
| **[MAN]**   | Manual sign-off                           |
| **[CI/MAN]**| CI-produced evidence that a human reviews |
| *(target)*  | Not yet implemented in-repo               |

#### A.4.1 Promote to `edge`

Trigger: merge to the tracked branch (`main` or `track/*`). Fully automated.

- [CI] Static checks pass: `just check` (format, lint, typecheck).
- [CI] Unit tests pass: `just unit`.
- [CI] Unit coverage >= 85% line coverage (proposed default; currently reported
  via the coverage report / TICS) *(target: fail the build below threshold)*.
- [CI] Charm packs successfully for every supported base (`just repo stage <charm>`
  + `charmcraft pack`).
- [CI] Minimal functional integration: deploy + reach `active/idle` on at least one
  base (a minimal subset of `just integration`, e.g. selected by a pytest marker;
  see A.3.1).
- [CI] `commitlint` checks pass.
- [CI] Auto-published to `<track>/edge` (`canonical/charming-actions/upload-charm`).

#### A.4.2 Promote to `beta`

Intent: feature-complete for this increment, known-good on the target base, and proven
alongside the rest of its component.

Requires everything in `edge`, plus:

Charm tier:

- [CI] Full integration suite green on every supported base: `just integration`.
- [CI] Every charm action is exercised by an integration or unit test.
- [CI] Every `provides`/`requires` relation is exercised by an integration test
  (relation data flows and both sides settle). Where the partner is external
  to the charm under test (COS, SMTP, Apptainer, an identity provider), a local
  stand-in for the external service is sufficient. Existing practice: the
  `slurm-charms` mail tests use an `aiosmtpd` capture server for the external
  mail server, and `sssd-operator` uses OpenLDAP with an Authentik-style schema
  for Authentik. Validation against the real partner is a product gate (Part B).
- [CI] Security check (single-charm): CVE/dependency scan of the
  artifact and its Python/OS dependencies with no unresolved critical/high
  findings, and checks pass that non-admin users cannot perform privileged
  operations *(target: some charms have these checks today; extend to all)*.
- [CI/MAN] Coverage has not regressed versus the current `beta` revision (or the
  previous revision, if none is on `beta` yet).

Component tier:

- [CI] **Component deploy**: every charm in the component deploys into one model
  alongside this revision, with the external dependencies it needs, and the set reaches
  `active/idle` on the target base.
- [CI] All **intra-component relations** settle: for Slurm, all four `slurmctld`
  relations plus `slurmdbd:database` to `mysql`; for identity, `sssd:ssh-config` to
  `openssh` plus `sssd:ldap` to an LDAP directory; for each filesystem flavour, the
  backend's `filesystem-info` to `filesystem-client`.
- [CI] **End-to-end component journey** completes:
  - *Slurm*: submit a batch job through the login path (`sackd`/`slurmrestd` ->
    `slurmctld` -> `slurmd`), confirm it completes and returns output, and confirm the
    run reaches accounting via `slurmdbd`.
  - *Identity*: provision a user in the LDAP directory, confirm it and its groups
    resolve through SSSD on every node (`getent passwd`), log in over SSH via OpenSSH
    with directory credentials, and confirm the session carries the correct UID, GID, and
    groups. Confirm that removing the `ldap` integration or disabling the user upstream
    revokes resolution and access.
  - *Filesystem, per flavour*: the backend exports a filesystem, `filesystem-client`
    mounts it on a principal unit, and a file written through the mount reads back with
    the expected contents and permissions. For Lustre, against both backends.
- [CI] **Reliability / HA** suite passes: `just integration -- --run-high-availability`.
  For Slurm, `slurmctld` leader loss and failover recover the component with a job in
  flight surviving. For identity, logins survive an SSSD unit restart and degrade
  predictably when the directory is unreachable. For each filesystem flavour, a mount
  survives a `filesystem-client` restart and recovers after a brief backend outage.
  Charms without an HA story must instead document why the suite is not applicable. Job
  survival with the wider stack live is a product gate (B.3.3).
- [CI] **Acceptance** scenarios pass, covering the component's primary user journeys
  *(target)*.
- [CI] Basic upgrade check *(target)*: `juju refresh` from the previous released
  revision (or previous `stable`, if none) to the candidate revision preserves
  data/config and returns to healthy status. The full upgrade/rollback matrix is a
  `candidate` gate (A.4.3).
- [CI] The scheduled (nightly) run passes, including the component HA job.

Hygiene:

- [MAN] Draft documentation exists for any new config/action/relation (a paired PR in
  `charmed-hpc-docs`, per the contributing guide).
- [MAN] No open critical or high severity bugs against the revision.

**Which identity provider each tier tests against.** Identity needs an LDAP directory,
but not the same one at every tier. Authentik needs a Kubernetes substrate, a cross-model
offer, TLS certificate transfer, and Terraform-driven user management, which is too heavy
for per-change component CI.

| Tier | Directory under test | What it proves |
|------|----------------------|----------------|
| Component (`beta`, `candidate`) | A lightweight stand-in: OpenLDAP seeded with fixture users, surfaced to `sssd:ldap` through `ldap-integrator`, as `sssd-operator` does today | SSSD and OpenSSH consume LDAP data correctly, cheaply enough to run on every change |
| Product (campaign, B.3.3) | Authentik, cross-model on Kubernetes, users managed as the documentation prescribes | The provider users actually deploy, including LDAPS, `receive-ca-cert` certificate transfer, and the LDAP outpost |

The stand-in must therefore hold the `ldap` **interface contract**, supplying the same
fields Authentik's LDAP outpost does, rather than a specific server's behaviour.
Divergence between stand-in and Authentik is the risk this split accepts, and is why the
campaign gate is not optional.

**Components spanning repositories.** Identity and Lustre each span two repositories, so
their gates cannot run wholly inside either one. Each needs a shared job that packs the
charms from both repositories and tests them together, triggered by a change to either
*(target)*; a change that breaks the joint journey blocks `beta` for the whole set. The
scenarios in A.2.3 are the seed of these suites.

#### A.4.3 Promote to `candidate`

Intent: a production-shaped, upgrade-safe release candidate, ready to be pinned into a
manifest.

Requires everything in `beta`, plus:

- [CI] Upgrade matrix passes *(target)*:
  - refresh from previous stable -> candidate,
  - refresh from previous beta/candidate -> candidate,
  - rollback candidate -> previous revision recovers cleanly,

  each preserving data and config.
- [CI] Charm-level scale *(target)*: scale up and down of applicable applications (units
  and resources), with the component healthy throughout.
- [CI/MAN] Component performance baseline recorded *(target)*: e.g. deploy, reconcile,
  and relation-settle timings from the integration suite, with a regression budget agreed
  by maintainers. Product-level performance and scale baselines are a Part B gate via
  `charmed-hpc-benchmarks` (B.3.4).
- [MAN] Documentation drafted (not yet published): usage, configuration, actions,
  relations, limitations, and any deviation from the non-charmed workload.
- [MAN] Release notes / CHANGELOG entry drafted for the revision.
- [MAN] Backwards-compatibility / interface-stability review: no breaking change to a
  published relation interface without a version/track bump.
- [MAN] Manual QA sign-off on a clean deployment following the documented quickstart.

On promotion the revision becomes eligible to enter a campaign and **pools** at
`candidate`, possibly across several campaign cycles, waiting for its slowest sibling
component and for the product manager (B.2.2).

#### A.4.4 Promote to `stable`

Intent: supported, documented, backwards-compatible general availability, proven in the
assembled product.

Requires everything in `candidate`, plus:

- [CI/MAN] **Product validation**: this exact revision was a required constituent of a
  manifest that passed Phases 1-3 (B.3.2 - B.3.4). Phase 4 sustained load and chaos
  (B.3.5) are not required for charm promotion; they gate product promotion only.
- [CI/MAN] Artifact is reproducible from a tagged, signed commit, and the revision
  promoted is the one recorded in the passing manifest.
- [CI] Upgrade from the current `stable` revision verified, with data and config
  preserved *(target)*.
- [MAN] Security sign-off (no unresolved critical/high; SECURITY.md contact current).
- [MAN] Documentation published, not just drafted, and release notes finalized.
- [MAN] Rollback plan documented (which revision to refresh back to, and how).

Exceptions:

- Urgent security and regression fixes may follow the expedited path in B.4.
- A charm outside the required set (B.1.1) has no campaign to pass and promotes on the
  Part A gates plus product manager approval. If later adopted into the product, the
  campaign gate applies from then on.

### A.5 Automation vs. manual sign-off

Recommended posture: automate what is deterministic and cheap; reserve humans
for judgement, long reliability runs, and scale. Scale runs consume real infrastructure
budget, so they are triggered deliberately (scheduled or manual dispatch), never on every
merge, and a human reviews the evidence before sign-off.

| Gate class                         | edge | beta | candidate | stable |
|------------------------------------|:----:|:----:|:---------:|:------:|
| Static checks / unit / functional (minimal) | CI   | CI   | CI        | CI     |
| Full integration + relations             | -    | CI   | CI        | CI     |
| Component deploy + intra-component relations | - | CI | CI        | CI     |
| Component end-to-end journey             | -    | CI   | CI        | CI     |
| Acceptance + reliability (HA)            | -    | CI   | CI        | CI     |
| Upgrade / rollback matrix                | -    | CI*  | CI        | CI     |
| Performance (charm and component baseline, scale) | - | - | CI+MAN | MAN |
| Security / CVE scan                     | -    | CI   | CI        | CI+MAN |
| Docs                               | -    | MAN  | MAN       | MAN    |
| Release notes                      | -    | -    | MAN       | MAN    |
| Backwards-compat / interface review| -    | -    | MAN       | MAN    |
| Product campaign Phases 1-3 (B.3)  | -    | -    | -         | CI+MAN |
| Final promotion approval           | auto | MAN  | MAN       | MAN    |

`*` basic single-step upgrade at beta; full matrix at candidate.

Promotion to `beta` and above should be a deliberate action (a maintainer running the
promotion, or an approved workflow_dispatch), never an automatic side effect of a merge.

## Specification Part B: Charmed HPC product validation campaign

This part defines the **product validation campaign**: the single body of
cross-component testing that must pass before the product, or any of its required
constituent charms, can be promoted to `stable`. The product has no `edge` or `beta`
channel, only two states:

| Product state | Meaning |
|----------------|---------|
| `candidate`    | Every required component has a revision at `candidate` or better on a compatible track, so a manifest can be frozen and a campaign run |
| `stable`       | A campaign passed in full (Phases 1-4) and the exit criteria in B.3.6 were signed off; the frozen manifest is published as the product release |

### B.1 Product scope

#### B.1.1 Constituent charms

Every component in A.1.2 is a **required** constituent, exercised in every campaign.

| Component | Role in the product |
|-----------|----------------------|
| Slurm | Workload manager: `slurmctld` (hub), `slurmd`, `slurmdbd`, `sackd`, `slurmrestd` |
| Identity | Directory-backed identity across cluster nodes (`sssd`) and authenticated SSH access to login nodes (`openssh`) |
| Filesystem, per flavour | A storage backend plus `filesystem-client`, mounted on compute and login nodes |
| Apptainer | OCI/container runtime integration for compute nodes |

A campaign pins **at least one** filesystem flavour and may pin both. A flavour left out
is not blocked by that campaign, and promotes on its Part A gates plus the evidence of
whichever campaign does pin it.

External integrations are not maintained by the project, so they sit outside the
weakest-link rule. Each is pinned at a validated version, and the campaign confirms the
integration works.

| Integration | Repository | Role in the product |
|-----------|------------|--------------------------|
| MySQL     | `canonical/mysql-operator` | Accounting database backing `slurmdbd`; required |
| COS       | `canonical/cos-lite` | Metrics, alerting, dashboards, and logs via `cos-agent`; required |
| Authentik | `canonical/authentik-server-operator` | Upstream OIDC/LDAP identity provider backing identity (`authentik-server` + `authentik-worker`, plus `authentik-ldap-outpost` for LDAP); required, and validated only here (A.4.2) |
| SMTP      | `canonical/smtp-integrator-operator` | Job status email via an external mail server integrated with `slurmctld`; optional |

COS and Authentik run cross-model on **Kubernetes**, so the campaign environment needs a
Kubernetes substrate as well as a machine one; component CI does not. When SMTP is in
scope, `slurmdbd` must be deployed and integrated first, or `slurmctld` never leaves
`Waiting` status.

Supporting repositories, relied on to build or validate the product but not deployed as
part of it:

| Item                    | Repository                         | Use |
|-------------------------|------------------------------------|-----|
| Charm libraries         | `canonical/charmed-hpc-libs`       | Shared building blocks (interfaces, conditions framework) that constituent charms are built against |
| Benchmarks / validation | `canonical/charmed-hpc-benchmarks` | Representative HPC workloads, scale, sustained-load, and performance measurement |
| Step library            | `canonical/pytest-jubilant-bdd`    | Reusable Gherkin step handlers for acceptance gates |
| Documentation           | `canonical/charmed-hpc-docs`       | Product documentation and release notes |

#### B.1.2 Relation / integration map

This map mirrors the integrations performed in the Charmed HPC
[getting-started tutorial](https://documentation.ubuntu.com/charmed-hpc/latest/getting-started/),
together with the accounting, identity, observability, and mail integrations from the
Charmed HPC how-to guides:

```mermaid
graph TD
    sackd["sackd (login node)"] --> slurmctld
    slurmd["slurmd (compute nodes)"] --> slurmctld
    slurmrestd --> slurmctld
    slurmdbd --> slurmctld
    slurmdbd -- database --> mysql

    filesystem-server["filesystem server (CephFS or Lustre)"] --> filesystem-client
    filesystem-client -- mount --> slurmd
    filesystem-client -- mount --> sackd

    slurmctld -- oci-runtime --> apptainer
    sackd -- juju-info --> apptainer
    slurmd -- juju-info --> apptainer

    slurmctld -- cos-agent --> cos["COS (observability)"]
    slurmctld -- smtp --> smtp["smtp-integrator (external mail server)"]

    slurmctld -- juju-info --> sssd
    slurmd -- juju-info --> sssd
    sackd -- juju-info --> sssd
    sssd -- ssh-config --> openssh
    sackd -- juju-info --> openssh
    authentik["authentik-server (external, cross-model)"] -- ldap --> sssd
```

The campaign exists to validate the surfaces this map creates and the lower tiers cannot
reach:

- A shared filesystem mounted on compute (`slurmd`) and login (`sackd`) nodes and used by
  a running job.
- Apptainer on `sackd` and `slurmd` (`juju-info`), providing the OCI runtime
  (`oci-runtime`) to `slurmctld` for containerized jobs.
- Identity consistent **across nodes**: SSSD on `slurmctld`, `slurmd`, and `sackd`, and
  OpenSSH on the login node, agreeing well enough for job submission and file ownership.
- Authentik feeding SSSD (`ldap`), including LDAPS and CA certificate transfer
  (`receive-ca-cert`).
- `slurmctld` -> COS for observability, and -> `smtp-integrator` for job mail where in
  scope (see UHPC006).

### B.2 Campaign model

#### B.2.1 The weakest-link rule

A campaign may start only when **every required component** has a revision at `candidate`
or better on a compatible track. One component still at `beta` blocks the campaign, and so
blocks `stable` for every other component.

For a multi-charm component the rule applies to the set as a whole: `sssd` at `candidate`
with `openssh` at `beta` means identity is at `beta`. For the filesystem flavours it
applies per flavour and only to flavours pinned into the manifest, so a flavour still at
`beta` is left out rather than blocking the campaign. A flavour cannot be pinned unless
the `filesystem-client` revision it was validated with is also at `candidate`.

#### B.2.2 Pooling at candidate and campaign trigger

Promotion to `candidate` triggers nothing; it makes a revision eligible to be pinned into
the next manifest. A campaign starts only on **explicit declaration by the product
manager**, never automatically when the last component lands at `candidate`, so the
candidates can be batched into one campaign and campaigns aligned to a release cadence.

On declaring a campaign the product manager confirms the weakest-link rule holds, freezes
the manifest, and records the campaign identifier, start date, and target product release.

#### B.2.3 The campaign manifest

The manifest is the revision-pinned record of what is under test, frozen at campaign start
and published as the product version matrix on success.

- Every charm of every required component is pinned to an exact **revision**, not a
  channel. A channel can move underneath a campaign; a revision cannot.
- A multi-charm component is pinned as a **set**: the revisions recorded are the ones that
  cleared its component gates together, and they are promoted together. Because
  `filesystem-client` is shared, one client revision serves every flavour in the manifest.
- All constituents target a compatible Ubuntu base and the same Juju version(s).
- External integrations are pinned at the version validated during the campaign.
- Changing any pinned revision invalidates the campaign (B.3.7).

```
Campaign ID: __________   Started: __________   Target product release: __________
Ubuntu base: __________   Juju version(s) validated: __________
Product manager: __________

Required components (all must be candidate or better)
Component   Charm                 Track        Revision     Candidate since
slurm       slurmctld             __________   __________   __________
            slurmd                __________   __________   __________
            slurmdbd              __________   __________   __________
            sackd                 __________   __________   __________
            slurmrestd            __________   __________   __________
identity    sssd                  __________   __________   __________
            openssh               __________   __________   __________
apptainer   apptainer             __________   __________   __________

Filesystem flavours pinned for this campaign (at least one required)
Flavour   In scope   Charm                 Track        Revision     Candidate since
cephfs    yes/no     cephfs-server-proxy   __________   __________   __________
lustre    yes/no     lustre-server-proxy   __________   __________   __________
                     lustre-server         __________   __________   __________

filesystem-client (shared by every flavour above; one revision per campaign)
          filesystem-client       __________   __________   __________

External integrations (pinned, not weakest-link)
mysql              __________   __________
cos                __________   __________   (Kubernetes; cross-model)
authentik-server   __________   __________   (Kubernetes; cross-model)
smtp-integrator    __________   __________   (in scope: yes/no)

Phase outcomes
Phase 1 assembly and smoke        pass/fail  __________
Phase 2 functional and compat     pass/fail  __________
Phase 3 upgrade and scale         pass/fail  __________
   -> charm stable eligibility unlocked on Phase 3 pass
Phase 4 sustained load and chaos  pass/fail  __________  (start: ____  end: ____)
   -> product stable eligibility unlocked on Phase 4 pass
```

The `slurm-charms` monorepo publishes all five charms to `<track>/edge` on every
merge, but each charm receives its own Charmhub revision and is promoted
independently above `edge`; record each charm's revision individually.

#### B.2.4 What the campaign does not re-prove

The campaign is additive; re-running Part A evidence would inflate its runtime without
improving signal. Already proven at charm or component tier, and so out of scope:

- Unit tests, static checks, per-charm action and relation coverage.
- Intra-component relations and the end-to-end component journey, including Slurm job
  scheduling.
- Per-charm CVE/dependency scans.
- Per-charm upgrade/rollback and charm-level scale.

### B.3 Campaign phases

Legend as in A.4. Phases run in order, and a failed phase stops the campaign (B.3.7).

#### B.3.1 Entry criteria

- [CI/MAN] Weakest-link rule satisfied (B.2.1).
- [MAN] Campaign declared by the product manager (B.2.2).
- [CI/MAN] Manifest frozen with exact revisions, Ubuntu base, and Juju version(s) (B.2.3).
- [CI/MAN] Each pinned revision's Part A `candidate` evidence is on record and green.
- [MAN] Campaign environment available, including the Kubernetes substrate for COS and
  Authentik and enough compute nodes for the release's target scale.

#### B.3.2 Phase 1: assembly and smoke

Prove the pinned set assembles, and fail fast and cheaply if it does not.

- [CI] Full product deploys from the manifest and reaches `active/idle`: the Slurm charms
  + `mysql` + `filesystem-client` with the backend of each pinned flavour + identity
  (`sssd` + `openssh`) + Apptainer on the target base, with COS and Authentik cross-model
  on Kubernetes.
- [CI] Every cross-component relation in B.1.2 settles, both sides healthy, relation data
  present.
- [CI] Assembly smoke: a batch job submitted on the assembled stack completes. This checks
  that assembly did not break the journey proven at A.4.2; it does not re-validate
  scheduling.
- [CI] No component reports `blocked` or `error`, and no unit restarts, during assembly.

#### B.3.3 Phase 2: end-to-end functional and compatibility

Prove the assembled stack delivers a real HPC user journey, and that separately released
components agree on their interfaces.

- [CI] **Primary HPC user journey** *(target, `pytest-jubilant-bdd` +
  `charmed-hpc-benchmarks`)*, run as one continuous scenario:
  1. provision a user in the external directory (Authentik),
  2. the user resolves consistently on login **and compute** nodes via SSSD, with the same
     UID, GID, and group membership on every node,
  3. the user logs in to the login node over SSH via OpenSSH using directory credentials,
  4. the user's home and project directories are served by the parallel filesystem (CephFS
     or Lustre) and are writable from the login node,
  5. the user submits a **representative multi-node HPC job** that reads and writes the
     parallel filesystem,
  6. the job completes with correct output, and files are owned by the directory-backed
     identity on every node that touched them,
  7. the run is visible in accounting (`sacct` via `slurmdbd`/`mysql`), attributed to that
     user,
  8. cluster and job state are queryable through `slurmrestd` as that user.
- [CI] **Containerized variant**: the same job runs inside an Apptainer container with the
  parallel filesystem visible from within it *(target)*.
- [CI] **Additional journeys** *(target)*: an interactive job from an SSH shell; a job
  submitted via `slurmrestd` rather than the CLI; job notification mail via
  `smtp-integrator`, when in scope, using a local capture server (e.g. `aiosmtpd`, as in
  the `slurm-charms` mail tests). Validation against a real external mail server is
  manual (see UHPC006).
- [CI] **Cross-component reliability / HA**: with the full stack live and the primary
  journey's job in flight, `slurmctld` leader failover preserves the job, which completes
  with continuous access to the parallel filesystem and directory-backed identity.
  (Per-component `slurmctld` failover recovery is covered by the reliability gate in
  A.4.2; this gate adds the cross-component dimension of a job in flight across the wider
  stack.)
- [CI] **Interface compatibility matrix**: each relation interface version offered by a
  pinned revision is accepted by the partner component's pinned revision, with no silent
  break and no deprecated-interface fallbacks in use.
- [CI] **Integrated observability**: `slurmctld` -> COS produces metrics, alert rules, and
  dashboards at appropriate intervals; Loki receives cluster logs; an induced fault fires
  the expected alert.
- [CI/MAN] **Composed-set security check**: no critical/high issues that appear only when
  the components are deployed together, such as dependency version conflicts across the
  set, credentials exposed over cross-component relations, or network surfaces opened by
  the composed topology. (Per-charm CVE/dependency scans are inherited from Part A; this
  gate covers only what a single charm's scan cannot see.)

#### B.3.4 Phase 3: upgrade, rollback, and scale

Prove the set can be adopted and operated, not just deployed clean.

- [CI] **Cross-component upgrade** in the supported order *(target)*: refresh from the
  previous product `stable` release to the manifest, one component at a time, asserting
  the cluster stays functional (jobs schedule and complete, mounts and identity survive)
  after each step.
- [CI] **Rollback** verified from the manifest back to the previous product `stable`
  release *(target)*.
- [CI] **Product-scale behaviour** *(target, via `charmed-hpc-benchmarks`)*:
  - multi-node scale-out of `slurmd` to the release's target node count, and scale-in,
    with the parallel filesystem and identity following the new nodes,
  - `slurmctld` **HA failover under load**: with steady multi-node job submission,
    failover preserves in-flight and queued jobs (the B.3.3 job-survival check repeated at
    scale),
  - **performance baseline** recorded (scheduling throughput, job turnaround, parallel
    filesystem throughput) within the agreed regression budget.

**On passing Phase 3, each required constituent revision in the manifest becomes eligible
for promotion to `stable` under A.4.4.** Constituent charms do not wait for the
sustained-load window.

#### B.3.5 Phase 4: sustained load and chaos (product only)

Surface failures that only appear over time or under fault: leaks, unbounded state growth,
log and database growth, credential expiry, scheduler drift, and recovery behaviour a clean
deployment never exercises. Phase 2 proves one planned failover; this phase proves
repeated, unscheduled faults over days.

This is the project's **single sustained-load clock**. There is no charm-level or
component-level sustained-load requirement, and Phase 4 is not a gate for charm promotion.

- [MAN] **Sustained-load reliability run >= 7 days** (proposed default) on the assembled
  stack from the frozen manifest, with continuous multi-node job submission throughout.
- [CI] **Chaos / fault injection** runs *during* the sustained-load window rather than in a
  separate quiet phase, so faults land while the cluster is under real load *(target)*.
  Inject, at minimum: machine and unit loss, including the `slurmctld` leader and `slurmd`
  compute nodes; workload process kills; Juju agent restarts; network partition, loss, and
  latency between components; disk pressure and a full disk; storage backend outage; and
  identity provider unavailability.
- [CI/MAN] After each injected fault the cluster **recovers without manual intervention**:
  applications return to `active/idle`, in-flight jobs either complete or fail cleanly and
  are accounted as such, queued jobs are not lost, no data or accounting records are
  corrupted, mounts and identity recover on the affected nodes, and no duplicate
  `slurmctld` leader persists.
- [CI/MAN] Every injected fault is **observable**: logged with a timestamp, with the
  expected alert firing and clearing. A fault the monitoring cannot see is an observability
  defect, not a pass.
- [CI/MAN] Zero regressions over the window: no memory or disk leaks, no unit or workload
  restarts beyond those deliberately injected, no status flaps, no accounting database
  growth outside the expected envelope, no degradation of the Phase 3 performance baseline.
- [MAN] No new critical/high defects raised against any pinned revision during the window.

A charm promoted to `stable` on Phase 3 evidence while Phase 4 is still running remains
subject to B.3.7: a sustained-load or chaos failure attributable to that charm is a
regression against a `stable` artifact and is handled as such.

#### B.3.6 Exit criteria and joint sign-off

- [CI/MAN] All four phases passed against the frozen manifest, with the exact revisions
  pinned at campaign start.
- [CI/MAN] Provenance: each pinned revision is reproducible from a tagged, signed commit
  and matches what ran in Phases 1-4.
- [MAN] Product documentation complete and published: deploy, integrate, operate, upgrade,
  and a supported upgrade path from the previous product `stable`.
- [MAN] Product release notes published, including the frozen version matrix.
- [MAN] Final security sign-off for the composed deployment (no unresolved critical/high
  across the assembled set).
- [MAN] Documented rollback plan for the whole product.
- [MAN] Approval recorded by the product manager and each component maintainer.

The product is then promoted to `stable` and the frozen manifest published as the
product release. Any required constituent revision not yet promoted under A.4.4 is
promoted now, so the published matrix refers to `stable` artifacts.

#### B.3.7 Failure handling and re-validation

When a phase fails:

1. [MAN] The product manager records the failure and attributes it to a component, to the
   composition itself, or to the campaign environment.
2. An environment-attributed failure is fixed and the phase re-run; the manifest is
   unchanged and the campaign continues.
3. A component- or composition-attributed failure is fixed in the owning repository. The
   fix produces a **new revision** that **re-enters the ladder at `edge` and re-clears
   every Part A gate through `beta` and `candidate`** (A.4.1 - A.4.3), component gates
   included. No fix skips ahead, however small: a campaign failure is one the lower tiers
   already missed once.
4. [MAN] The manifest is **amended** to pin the new revision. An amended manifest is a new
   campaign generation, and the previous generation's phase results do not automatically
   carry over.
5. [MAN] The product manager sets the **re-validation scope**:
   - Phase 1 always re-runs, since the assembled set changed.
   - Phases 2 and 3 re-run for every surface the change could affect, with the reasoning
     for anything carried forward recorded.
   - Phase 4 **restarts** by default. The product manager may carry a prior sustained-load
     window forward only for a change that cannot affect long-run behaviour, and must
     record that justification in the release notes.

A revision already promoted to `stable` on Phase 3 evidence and then implicated in a
sustained-load failure is handled as a `stable` regression: the fix follows B.4, and the
product release is blocked until the amended manifest clears its re-validation scope.

### B.4 Expedited re-validation for urgent fixes

A critical security fix or a regression against a `stable` artifact cannot wait for the
next full campaign. The re-validation required is scoped to the **blast radius** of the
change, not to the severity of the bug.

Eligibility: the fix addresses a critical/high security vulnerability or a regression in a
`stable` artifact, contains no feature work, and is approved for the expedited path by the
product manager.

| Tier | When it applies | Required re-validation |
|------|-----------------|------------------------|
| **Tier 1: charm-local** | The fix is confined to one charm and changes nothing another component observes: no relation data, interface, shared library, or workload behaviour another component depends on | Part A gates only, including component gates (A.4.2). **No campaign**, and the charm promotes to `stable` directly. For a multi-charm component the whole set is re-validated and re-promoted together, even when only one charm changed |
| **Tier 2: cross-cutting** | The fix touches a surface other components depend on, or a component many others depend on, such as a Slurm vulnerability affecting `slurmctld`, `slurmd`, `sackd`, and `slurmrestd` and therefore every journey through them | **Campaign Phases 1-3** against an amended manifest, scoped by the product manager to the affected surfaces. **Phase 4 is waived.** Both the charms and the product may be re-released |
| **Tier 3: structural** | The fix changes topology, a relation interface version, an upgrade path, or long-run behaviour (resource usage, state growth, credential lifetime) | **Full campaign, including Phase 4.** No expedited path |

Rules for all expedited releases:

- [CI] The fix re-clears the Part A ladder from `edge` through `candidate` as in B.3.7.
  This path shortens campaign re-validation only; it never bypasses edge/beta/candidate
  testing.
- [MAN] The product manager records the tier, the blast-radius reasoning, and the waived
  gates, and amends the published version matrix so it refers to the artifacts users are
  actually running.
- [MAN] A waived sustained-load window is disclosed in the product release notes.
- [MAN] The revision is carried into the **next scheduled campaign**, where it runs the
  full sustained-load window. An expedited release is a shortcut on timing, not a
  permanent exemption.

### B.5 Automation vs. manual sign-off (campaign)

Same posture as A.5: automate the deterministic cross-component checks; reserve humans
for the long reliability window, scale, and the final go/no-go. Rows here are the
cross-component gates only; charm and component gates are inherited from Part A.

| Gate class                                | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Exit |
|-------------------------------------------|:-------:|:-------:|:-------:|:-------:|:----:|
| Manifest frozen with pinned revisions     | CI+MAN  | -       | -       | -       | CI+MAN |
| Full-stack deploy + relations settle      | CI      | -       | -       | -       | -    |
| Assembly smoke job                        | CI      | -       | -       | -       | -    |
| Primary HPC user journey (acceptance)     | -       | CI      | -       | -       | -    |
| External IdP (Authentik)                  | -       | CI      | -       | -       | -    |
| External mail (SMTP, when in scope)       | -       | CI      | -       | -       | -    |
| Cross-component reliability / HA          | -       | CI      | CI      | -       | -    |
| Interface-compatibility matrix            | -       | CI      | -       | -       | -    |
| Integrated observability (COS)            | -       | CI      | -       | CI+MAN  | -    |
| Composed-set security                     | -       | CI+MAN  | -       | -       | MAN  |
| Cross-component upgrade / rollback        | -       | -       | CI      | -       | -    |
| Performance (product scale, baseline)     | -       | -       | CI+MAN  | -       | -    |
| Reliability (sustained load) / chaos      | -       | -       | -       | CI+MAN  | -    |
| Product docs + release notes              | -       | -       | -       | -       | MAN  |
| Published version matrix + provenance     | -       | -       | -       | -       | CI+MAN |
| Final promotion approval                  | -       | -       | -       | -       | MAN  |

Phase 3 unlocks `stable` eligibility for constituent charms (A.4.4); Phase 4 and the exit
sign-off unlock `stable` for the product. Starting a campaign and promoting the product
are deliberate actions by the product manager, never automatic side effects, and the exit
sign-off also requires the maintainers of every required component (see B.1.1).

### B.6 Operational expectations (product level)

| Area          | OO001 type  | Expectation (proposed default) |
|---------------|-------------|--------------------------------|
| Scale         | performance | Validated `slurmd` scale-out and scale-in at the target node count for the release (Phase 3) |
| HA / failover | reliability | `slurmctld` leader failover with in-flight/queued jobs preserved (Phase 2 clean, Phase 3 under load) |
| Sustained load | reliability | A single >= 7 day run at Phase 4 with continuous job submission and chaos injected under load (duration is a proposed default); no leaks, restarts, or status flaps |
| Performance   | performance | Baseline captured via `charmed-hpc-benchmarks`; regression budget agreed by maintainers |
| Observability | component   | Metrics, alerts, dashboards, and logs verified through COS, including an induced fault firing the expected alert |
| Security      | security    | No unresolved critical/high across any constituent artifact or dependency, plus the composed-set findings signed off |


## References

- [Charmhub track + risk channel release model](https://juju.is/docs/juju/channel)
- [Charmed HPC contributing guide](https://github.com/canonical/hpc-team/blob/main/CONTRIBUTING.md)
- OO001, *Test plan format for OpenStack organization products*, defines the test
  plan types referenced in A.3 and B.6.
- CC008 (internal Google doc) defines the artifact / component / product hierarchy
  referenced in A.1.2; the same charm / component / product naming is used publicly
  for the [Observability Terraform modules](https://canonical.com/observability/docs/track-3.0/explanation/operations/terraform-module-versioning/).
