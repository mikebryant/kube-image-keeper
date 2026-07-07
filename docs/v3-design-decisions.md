# kuik v3 — CRD redesign: decisions & open questions

> [!NOTE]
> Working design doc. Nothing here is final: the meeting minutes explicitly reserve time to
> validate the direction and to let Solvik contribute before we commit. Legend below marks how
> settled each item is.
>
> - ✅ **Decided** — agreed in discussion, unlikely to change.
> - 🟡 **Provisional** — leaning this way, but pending team / Solvik validation.
> - ❓ **Open** — still to answer (see the open-questions section).

## Guiding principles

These frame every decision below and should be the tie-breaker when a question is ambiguous.

- **Mission**: maximize the availability of Pod images **strictly within the Kubernetes cluster kuik
  runs on**. kuik is **not** a general-purpose image-movement tool. The docs were updated to state
  this firmly.
- **Routing is the base feature; copying and monitoring exist only to serve routing.** Copying
  improves availability *for routing*; monitoring provides the availability data *routing needs*.
- **Docs-first**: write the CRD docs with concrete examples before writing Go.
- **Three technical pillars** (historically planned as a 2.5 code split): routing, copying,
  monitoring. v3 realizes the split — but see D1: monitoring collapses into routing's status rather
  than becoming its own kind.

## The model

🟡 After the discussion, v3 lands on **two CRDs** (down from v2's five), arranged as a
desired-state / observed-state / reconciler triad:

| Piece | Role |
| --- | --- |
| **Router `spec`** | *Desired topology* — the ordered set of equivalent alternative locations for a set of images, with filters and priority. |
| **Router `status`** | *Observed reality* — which images have actually been seen, their availability per alternative, and freshness (last-checked time). **This status is the monitor.** |
| **Copier** | *Reconciler* — for an image the Router wants available at an active target but `status` says is missing, copy it there from an available alternative. Driven by Router status ⇒ inherently usage-driven. |

Dependency direction: **the Copier references/selects the Router; the Router knows nothing about
Copiers.** Delete every Copier and routing still works (with fewer available alternatives).

Typical flow:

1. Pod is admitted; webhook matches it against Routers.
2. Webhook builds the ordered `alternatives` list and picks the first *available* one (reading
   cached availability; recording observed images + availability into Router status off the hot
   path).
3. If the preferred (active) alternative is unavailable, the Copier — watching Router status — copies
   that image there from an available alternative. Next admission gets the fast path.
4. The Pod's original image is always the ultimate fallback; a not-yet-ready copy never blocks a Pod.

## Decisions

### D1 — CRD set & responsibilities 🟡

- **Two CRDs**: a routing CRD (routing + monitoring-via-status) and a copying CRD (Copier).
- **No separate Monitor CRD.** Availability monitoring is a property of the routing CRD's status
  (see D7). Rationale: routing already needs availability data on the hot path; the Copier needs the
  same data to know what to copy; so the data has exactly one natural home.
- Replaces v2's five kinds (CISM / ISM / CRIS / RIS / CISA).

### D2 — Routing: ordered list, absolute order ✅

- `spec.alternatives` is an **ordered list**. Implemented as a plain atomic CRD array — order is
  preserved by default; we must **not** mark it `x-kubernetes-list-type: map`/`set` (those apply
  merge/reordering semantics).
- **List order is absolute.** The Pod's requested image gets **no** special priority. The list is
  platform policy; the webhook tries alternatives top-to-bottom and uses the first available one.
  - Motivating use case: *"prefer the local harbor over docker.io even when the Pod pins docker.io"*
    (rate-limit avoidance). Only absolute order can express this.
  - "Maximize availability" = *find an available copy*, not *find the most-available copy*; order
    encodes the platform's preference **among** available copies.
- This **removes the signed negative/zero/positive per-CR priority-vs-original mechanism** from v2 —
  position in the list now carries that meaning.

### D3 — Priority (cross-CR only) 🟡

- **Drop intra-CR / per-entry priority entirely.** List order replaces it (D2).
- **Keep a single per-CR priority** for the case where two Routers match the same image and we need
  to say which one wins.
- **Cross-CR interleaving at equal priority is not a supported use case.** You cannot express
  "A's entry 1 > B's entry 1 > A's entry 2". If you need interleaving, the entries belong in one
  Router. Different intents ⇒ different priorities.
- When two equal-priority Routers match the same image, resolution is a **deterministic tie-break**
  (proposed: `(kind, name)` lexical order) plus a status condition / event warning about the
  overlap. Deterministic, not user-controllable.

### D4 — Image matching: constrained glob substitution ✅

- **Globbing replaces regex** for image matching (simpler for the common case).
- Each `alternatives` entry is both a matcher and a destination template; a wildcard captures the
  repo path and is substituted across entries. Constrained to remove ambiguity:
  - **Exactly one trailing `**`**, capturing the repository path.
  - **Tag / digest is always preserved** and reattached to every alternative unchanged (we never
    remap tags across mirrors).
  - **Uniform wildcard shape across entries** (so the single capture maps 1:1 into each template).

Example — Pod requests `docker.io/jpetazzo/foo:v1`:

```yaml
alternatives:
- docker.io/jpetazzo/**               # matches, capture = "foo"
- ghcr.io/jpetazzo/**                 # → ghcr.io/jpetazzo/foo:v1
- harbor.enix.io/jpetazzo/mirrors/**  # → harbor.enix.io/jpetazzo/mirrors/foo:v1
```

### D5 — Field naming ✅

- `replicas` → **`alternatives`** (term already used in the codebase/docs).

### D6 — Copier: usage-driven, subordinate to Router ✅ (usage-driven) / 🟡 (inversion)

- ✅ The Copier **only copies images actually scheduled on the cluster that match the filters**.
- 🟡 **Inverted relationship** (supersedes the earlier "Router references a Copier" idea): the Router
  declares the desired topology (including locations that don't exist yet); the Copier is a reconciler
  that says *"when an image a Router wants at an active target isn't available, copy it there from an
  available alternative, using these push credentials."*
  - This makes the mission **structural, not documentary**: the Copier is driven by Router status,
    which only ever contains admitted (used) images — you *cannot* copy an unused image. It also fits
    globbing (you can't enumerate a glob's tag space to pre-copy).
  - It generalizes v2's existing stale-mirror cleanup (`NotFound` → clear `mirroredAt` → re-mirror),
    which is already "routing observes unavailability → copying reacts."
  - Answers the "just move gitlab→harbor, consume only harbor" question: **yes** for images the
    cluster actually uses; **no** for bulk pre-migration of unused images (that's the general-mover
    use case kuik disavows). Setting up a copy incidentally sets up redundancy — which is fine given
    the mission.

### D7 — Monitoring folded into Router status 🟡

- Availability lives in the **Router status** (observed images + per-alternative availability +
  freshness), not a separate CRD.
- **Freshness knob**: skip the active check when an image was monitored within a configurable window
  — the honest, observable version of today's in-memory 1s TTL cache. Default **conservative**
  (seconds), because stale availability routes confidently to a mirror that just died.
- **Status writes stay off the admission hot path**: the webhook reads a cache; a reconciler owns the
  status flush.
- **Bound status growth** with an `UnusedImageExpiry`-style GC (v2 CISA's one real addition over RIS
  survives the merge).

### D8 — Scope: cluster-only for v3, namespaced reserved 🟡

- v3.0 ships **cluster-scoped** kinds only (the namespaced use case is weak for copying/monitoring;
  filters already carry a namespace dimension).
- The routing kind is a **privileged, platform-team resource**; document it as effectively
  cluster-admin-over-routing.
- A **namespaced routing kind is reserved for later**, when a real multi-tenant ask lands — it is the
  *sound* way to get per-namespace RBAC (see open question Q6).

## Open questions

### Q1 — CRD naming ❓

- Routing kind: `ImageRouter` (mechanism, punchy) vs an intent name like `ImageAvailabilitySet` /
  `ImageAvailabilityGroup` / `ImageHighAvailability` (truer now that it owns routing + monitoring +
  drives copying). Copier kind: `ImageCopier` / `ImageCopy`.
- `Cluster` prefix or bare? Convention: cluster-scoped kinds with a (future) namespaced sibling take
  the `Cluster` prefix (`ClusterRole`/`Role`); inherently cluster-only kinds don't (`Node`,
  `StorageClass`). Since a namespaced router is plausible (D8), leaning toward keeping the prefix to
  reserve the bare name — but mixing prefixed/bare within one API group reads oddly.
- **This is the one item to put to the whole team rather than decide unilaterally.**

### Q2 — `inactive` / source-only semantics & field name ❓

- The `inactive` flag (issue #547) currently means "matched, but excluded from routing alternatives."
  The inverted model needs it to **also** mean "still eligible as a copy **source**" — otherwise a
  "harbor active, gitlab inactive" topology gives the Copier nowhere to copy *from*.
- Pick a name that conveys "not a routing target, but retained for matching and as a copy source"
  (`sourceOnly`? `routeTarget: false`? something clearer than `inactive`).

### Q3 — Cold-start / pinned-empty-target ❓

- Confirmed rule: the Pod's original image is always the ultimate fallback; a not-ready copy never
  blocks a Pod.
- Unresolved edge: a Pod that pins the *empty active target directly* (e.g. `harbor/...` when harbor
  is empty and the only other location is source-only) — that pull fails. Do we allow
  fallback-to-source-even-if-source-only as a last resort, or document it as unsupported?

### Q4 — Copier ↔ Router binding & credentials ❓

- Does a Copier reference **one** Router or **select many**? (A selector lets one "populate harbor
  from wherever" Copier serve several Routers; a 1:1 ref is simpler for RBAC.)
- Where do credentials live — push creds for the destination, pull creds for the sources?

### Q5 — Status hot-path details ❓

- Exact freshness default and units.
- Mechanism for the webhook→status handoff (in-memory cache + periodic reconciler flush?), and how it
  interacts with the existing `checkCache` / `alternativeCache`.
- Concrete GC field (name, default) for unused-image expiry.

### Q6 — Namespace RBAC / admission SAR ❓

- Decided *not* to rely on an admission-time SubjectAccessReview as the **primary** control: it is
  **unsound with selector targeting** — the validating webhook fires only on Router writes, but
  `namespaceSelector` matches a dynamic, unbounded set (relabeling a namespace later silently
  broadens scope with no re-admission). Sound SAR would require explicit namespace *names* (kills the
  selector) or a namespace-watching controller (more machinery than a namespaced CRD).
- A namespaced routing kind (Q1/D8) is sound *by construction*.
- Open: do we still want SAR as **defense-in-depth** for the cluster kind, and/or restrict the
  cluster kind's `namespaceSelector` to explicit names for non-admins?

### Q7 — Glob grammar details ❓

- Confirm `**` (repo path, multi-segment) vs a single-segment `*` token, and whether the constrained
  form allows `*` at all.
- Does the wildcard ever span the registry host? How is "any registry, this repo" expressed (if at
  all)?
- Case sensitivity; behavior on digest-pinned refs (`@sha256:...`) — carried over from v2's skip?

### Q8 — `imagePullPolicy` interaction ❓

- v2 has special handling: `Always` pulls the original first unless
  `routing.honorPrioritiesOnAlwaysImagePullPolicy`; `Never` is skipped unless
  `routing.rewriteOnNeverImagePullPolicy`. Does absolute-order routing (D2) change any of this, and
  do the config toggles carry over as-is?

### Q9 — Migration / back-compat from v2 ❓

- Is there a conversion path from the five v2 kinds (CISM/ISM/CRIS/RIS/CISA) to the two v3 kinds, or
  is v3 a clean break with a migration guide?
- Storage version / conversion webhook, or new API group/version?
