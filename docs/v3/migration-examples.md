---
description: Real v2 ClusterReplicatedImageSet / ClusterImageSetMirror / ClusterImageSetAvailability resources rewritten to the v3 two-CRD spec, with a per-case fidelity assessment.
---

# v3 spec — worked migration examples

> [!NOTE]
> **v3 draft.** This page pressure-tests the [v3 design](../v3-design-decisions.md) against real,
> in-production v2 resources. The goal is twofold: **prove** the two-CRD model
> ([`ClusterImageRouter`](./clusterimagerouter.md) + [`ClusterImageCopier`](./clusterimagecopier.md))
> can express what people actually deploy today, and **assess** how easy and comprehensible the
> result is. Each case ends with an honest verdict; the [summary](#summary--what-these-examples-prove)
> collects the gaps this exercise surfaced.

## Reading guide

The v2 → v3 mechanical mapping is almost always the same three moves:

| v2 concept | v3 equivalent |
| --- | --- |
| An `upstreams[]` / `mirrors[]` entry (`registry` + `path`) | One `spec.alternatives[]` **prefix** (`registry/path`) |
| `priority` (lower = higher) ordering the entries | **List order** — most preferred first ([D2](../v3-design-decisions.md#d2--routing-ordered-list-absolute-order-)) |
| Per-upstream `imageFilter` (regex) | The prefix itself — it is both matcher and destination ([D4](../v3-design-decisions.md#d4--image-matching-prefix-swap-)) |
| `spec.priority` (signed, vs. original) | **List position** of the original / passthrough entry |
| Cross-CR priority (two CRs, same image) | `spec.priority` (cross-router tie-break only, [D3](../v3-design-decisions.md#d3--priority-cross-cr-only-)) |
| `ClusterImageSetMirror` (routing **+** copying) | A `ClusterImageRouter` **and** a `ClusterImageCopier` |
| `ClusterImageSetAvailability` (monitoring) | Router **status** — no separate kind ([D7](../v3-design-decisions.md#d7--monitoring-folded-into-router-status-)) |

The interesting cases are the ones where this table is *not* enough.

---

## 1. `docker-library` — clean, pure routing

A `ClusterReplicatedImageSet` mapping the same Docker official images across three registries.

**v2:**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterReplicatedImageSet
metadata:
  name: docker-library
spec:
  upstreams:
  - imageFilter:
      include:
      - /docker/library/.+
    path: /docker/library/
    priority: 10
    registry: public.ecr.aws
  - imageFilter:
      include:
      - /library/[^/]+
    path: /library/
    priority: 20
    registry: mirror.gcr.io
  - imageFilter:
      include:
      - /library/[^/]+
    path: /library/
    priority: 30
    registry: docker.io
```

**v3:**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterImageRouter
metadata:
  name: docker-library
spec:
  alternatives:
  - public.ecr.aws/docker/library/   # priority 10 → first
  - mirror.gcr.io/library/           # priority 20
  - docker.io/library/               # priority 30
```

A Pod requesting `docker.io/library/nginx:1.25` matches the third prefix (suffix `nginx:1.25`),
and routing tries `public.ecr.aws/docker/library/nginx:1.25` → `mirror.gcr.io/library/nginx:1.25`
→ `docker.io/library/nginx:1.25`, stopping at the first available one — regardless of which of the
three the Pod originally named.

**Verdict: ✅ ideal.** Twelve lines become three. The three per-upstream regexes were only there to
name each registry's path segment; the prefix already carries that, so they evaporate. This is the
case v3 was designed for.

---

## 2. `thanos` / `prometheus` — differing repo names

Two `ClusterReplicatedImageSet`s where the *repository name itself* differs between registries
(`thanos/thanos` vs `thanosio/thanos`), not just the org prefix.

**v2 (thanos + prometheus):**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterReplicatedImageSet
metadata:
  name: thanos
spec:
  upstreams:
  - imageFilter:
      include:
      - /thanos/thanos:.+
    path: /thanos/thanos
    priority: 10
    registry: quay.io
  - imageFilter:
      include:
      - /thanosio/thanos:.+
    path: /thanosio/thanos
    priority: 20
    registry: docker.io

---
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterReplicatedImageSet
metadata:
  name: prometheus
spec:
  upstreams:
  - imageFilter:
      include:
      - /prometheus/.*
    path: /prometheus/
    priority: 10
    registry: quay.io
  - imageFilter:
      include:
      - /prom/.+
    path: /prom/
    priority: 20
    registry: docker.io
```

**v3:**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterImageRouter
metadata:
  name: thanos
spec:
  alternatives:
  - quay.io/thanos/thanos       # whole-repository prefix — captured suffix is just ":tag"
  - docker.io/thanosio/thanos
---
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterImageRouter
metadata:
  name: prometheus
spec:
  alternatives:
  - quay.io/prometheus/   # org-level prefix — suffix is "<repo>:tag"
  - docker.io/prom/
```

**Verdict: ✅ works.**

---

## 3. `bitnami` — many locations, per-upstream excludes

A `ClusterReplicatedImageSet` spanning the bitnami relicensing move (`bitnami` → `bitnamilegacy`)
with a preferred ECR mirror, and excludes carving specific repos out of the legacy path.

**v2:**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterReplicatedImageSet
metadata:
  name: bitnami
spec:
  upstreams:
    - registry: docker.io
      priority: 9999
      imageFilter:
        include:
          - "/bitnami/.+"
      path: "/bitnami/"
    - registry: docker.io
      priority: 20
      imageFilter:
        include:
          - "/bitnamilegacy/.+"
        exclude:
          - "/bitnamilegacy/sealed-secrets.*:.+"
          - "/bitnamilegacy/charts-syncer:.+"
          - "/bitnamilegacy/minideb:.+"
      path: "/bitnamilegacy/"
    - registry: public.ecr.aws
      priority: 10
      imageFilter:
        include:
          - "/bitnami/.+"
      path: "/bitnami/"
```

**v3:**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterImageRouter
metadata:
  name: bitnami
spec:
  alternatives:
  - public.ecr.aws/bitnami/    # priority 10 → first
  - docker.io/bitnamilegacy/   # priority 20
  - docker.io/bitnami/         # priority 9999 → last
```

**Verdict: ✅ and the excludes just disappear.** This is a genuinely nice result. The v2 excludes
existed to stop kuik from wasting a lookup on `bitnamilegacy/sealed-secrets` (which was never moved
to legacy). Under v3's first-**available** model, an alternative that doesn't exist simply isn't
available — routing skips it and moves on. The exclude was a v2 optimization; v3's availability
check makes it unnecessary. The cost is exactly the "one extra HTTP call" the design already
accepted when it [dropped the `inactive` flag](../v3-design-decisions.md#q2--inactive--source-only-semantics--field-name-).

> [!NOTE]
> This "over-broad alternative self-corrects via availability" property is what makes v3 tolerant.
> It is the same reasoning that retires `inactive`: you do not need to *describe* what is absent, you
> just fail to find it.

---

## 4. `x509-certificate-exporter` — a **namespaced** resource

A namespaced `ReplicatedImageSet`: the monitoring team owns routing for one image in their own
namespace.

**v2:**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ReplicatedImageSet
metadata:
  name: x509-certificate-exporter
  namespace: monitoring
spec:
  upstreams:
  - imageFilter:
      include:
      - /enix/x509-certificate-exporter:.+
    path: /enix/
    priority: 10
    registry: quay.io
  - imageFilter:
      include:
      - /enix/x509-certificate-exporter:.+
    path: /enix/
    priority: 20
    registry: ghcr.io
  - imageFilter:
      include:
      - /enix/x509-certificate-exporter:.+
    path: /enix/
    priority: 30
    registry: docker.io
```

**v3 (cluster-scoped router + namespace filter):**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterImageRouter
metadata:
  name: x509-certificate-exporter
spec:
  filter:
    include:
    - namespace: monitoring
  alternatives:
  - quay.io/enix/x509-certificate-exporter     # full-repo prefix: pins this one image, not all of /enix/
  - ghcr.io/enix/x509-certificate-exporter
  - docker.io/enix/x509-certificate-exporter
```

**Verdict: 🟡 expressible, but with a real caveat.** v3.0 ships
[cluster-scoped kinds only](../v3-design-decisions.md#d8--scope-cluster-only-for-v3-namespaced-reserved-); the
namespaced `ReplicatedImageSet` has no direct peer. You reproduce its *effect* with a
`ClusterImageRouter` scoped by `spec.filter` to the `monitoring` namespace. Two consequences worth
stating plainly:

- **RBAC changes hands.** In v2 a namespace admin could own this object. In v3.0 only the platform
  team (cluster-admin-over-routing) can create it — the namespace self-service is lost until the
  reserved namespaced kind lands. For this one-image case that is usually fine; for a genuine
  multi-tenant ask it is the motivating example for the future namespaced router.
- Note the prefixes stop at the **full repository** (`.../enix/x509-certificate-exporter`), not at
  `.../enix/`. v2 restricted the upstream to a single image via `imageFilter`; in v3 that restriction
  is expressed by simply making the prefix more specific — same "prefix is the matcher" idea as
  case 2.

---

## 5. `enix-harbor-global` — global mirror + force-rewrite (the hard one)

The kuik-v1-style pull-through: mirror **everything** into one harbor namespace, prefer the mirror
over the source, exclude a couple of repos, and clean up after a week. This is a
`ClusterImageSetMirror`, so it is routing **and** copying — it becomes two v3 objects, and it is
where the model is stressed hardest.

**v2:**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterImageSetMirror
metadata:
  name: enix-harbor-global
spec:
  cleanup:
    enabled: true
    retention: 168h
  imageFilter:
    exclude:
    - .+/cloudnative-pg/(postgresql|cloudnative-pg):.+
    include:
    - .*
  mirrors:
  - credentialSecret:
      name: enix-harbor-global
      namespace: kuik-system
    path: /enix-k8s-mirror
    registry: harbor.enix.io
  priority: -10
```

**v3 — router (routing + prefer-mirror):**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterImageRouter
metadata:
  name: enix-harbor-global
spec:
  filter:
    exclude:
    - image: .+/cloudnative-pg/(postgresql|cloudnative-pg):.+   # 1:1 with the v2 imageFilter.exclude
  alternatives:
  - harbor.enix.io/enix-k8s-mirror/   # preferred; suffix = the WHOLE original ref, host included
  - ""                                # empty prefix = matches any image, at its original location
```

**v3 — copier (populates the harbor namespace):**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterImageCopier
metadata:
  name: enix-harbor-global
spec:
  destinationPrefix: harbor.enix.io/enix-k8s-mirror/
  pushSecret:
    name: enix-harbor-global
    namespace: kuik-system
```

**Verdict: 🟡 down to two genuine gaps.** The good news first: `priority: -10` ("prefer the mirror
over the original") maps *beautifully* to **list order** — harbor first, original last. This is
exactly the [D2](../v3-design-decisions.md#d2--routing-ordered-list-absolute-order-) motivating case,
and it validates dropping the signed per-CR priority. And the `cloudnative-pg` exclude now maps 1:1
via the [image-dimension filter (D9)](../v3-design-decisions.md#d9--image-dimension-filter-post-prefix-refinement-)
— see item 3. But making a *global* mirror work still forces two things the current draft does not yet
nail down:

1. **An empty-prefix (catch-all / passthrough) alternative is required — and it is not in the spec.**
   With no wildcards ([Q6](../v3-design-decisions.md#q6--glob-grammar-details-)), the only way for a
   router to match images across *every* source registry is an entry that is a prefix of everything:
   the empty string. It doubles as the swap **source** (the original location) and as the ultimate
   fallback. The v3 doc treats "keep the original image" as an *implicit* behavior when no alternative
   is available; here we need the original to be an *explicit, ordered* entry so harbor can be tried
   first and the source second. **The spec must decide whether an empty-prefix alternative is legal
   and what it means.**

2. **The source registry host must move into the destination path — a convention v3 hasn't defined.**
   `docker.io/library/nginx:1.25` mirrored globally becomes
   `harbor.enix.io/enix-k8s-mirror/docker.io/library/nginx:1.25`. That means the captured suffix for
   the empty-prefix entry is the *entire* original reference **including its host**, and the harbor
   prefix prepends to it. Every other example keeps the host outside the swapped part; the global
   mirror is the one pattern where the host is data. The prefix-swap rule in
   [D4](../v3-design-decisions.md#d4--image-matching-prefix-swap-) needs an explicit clause for this.

3. **Image-level `exclude` — RESOLVED by the image-dimension filter.** v2 excludes `cloudnative-pg`
   from the mirror. This is now the `spec.filter.exclude` `image` entry shown in the router above,
   introduced by [D9](../v3-design-decisions.md#d9--image-dimension-filter-post-prefix-refinement-):
   the prefix decides candidacy, the image filter refines scope. It is a **1:1 translation** of the v2
   `imageFilter.exclude`, including its cross-registry regex reach (`.+/cloudnative-pg/...`), because
   the filter tests the *original image reference* — no per-registry shadow routers needed. This
   matters here (unlike the bitnami excludes in case 3): without it the copier would copy
   cloudnative-pg into harbor and routing would prefer it.

4. **`cleanup.retention: 168h` → the copier / status GC.** Time-boxed cleanup of unused mirrored
   images maps onto the usage-driven copier plus the router-status
   [`UnusedImageExpiry`](../v3-design-decisions.md#d7--monitoring-folded-into-router-status-) GC. The
   concrete field name and default are still [Q5](../v3-design-decisions.md#q5--status-hot-path-details-);
   this example is a concrete argument that the copier (or its status) needs an explicit retention
   knob, not just an implicit GC.

---

## 6. `all` — monitor everything

A `ClusterImageSetAvailability` that watches availability of every image (minus the mirror
namespace) and expires unused entries after a week.

**v2:**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterImageSetAvailability
metadata:
  name: all
spec:
  imageFilter:
    exclude:
    - harbor.enix.io/mk8s-mirror/.+
    include:
    - .+
  unusedImageExpiry: 168h
```

**v3 — a no-op catch-all router whose only job is its status:**

```yaml
apiVersion: kuik.enix.io/v1alpha1
kind: ClusterImageRouter
metadata:
  name: monitor-all
spec:
  priority: 9999      # never wins routing; exists only to observe
  filter:
    exclude:
    - image: harbor.enix.io/mk8s-mirror/.+   # 1:1 with the v2 imageFilter.exclude (D9)
  alternatives:
  - ""                # empty prefix = every image, at its original location
```

**Verdict: 🟡 conceptually possible, practically awkward — the sharpest finding.** Because
[monitoring is folded into router status](../v3-design-decisions.md#d7--monitoring-folded-into-router-status-),
there is **no standalone monitor**: availability data only exists for images some router matches. To
reproduce "monitor all" you build a router that matches everything and routes nowhere — a single
empty-prefix alternative, so it can never change an image, but still records availability in
`.status`. `unusedImageExpiry: 168h` maps cleanly to the status GC, and the mirror-namespace
`exclude` maps 1:1 to the [image-dimension filter (D9)](../v3-design-decisions.md#d9--image-dimension-filter-post-prefix-refinement-).
Two frictions remain:

- It **depends on the same unspecified empty-prefix entry** as case 5 — monitor-all is impossible
  without it.
- **A catch-all monitor always *loses* routing — so does it ever observe anything?** `monitor-all`
  overlaps every other router on every image, and with its `priority: 9999` it loses every one of
  those overlaps (correctly — it must never change routing). The
  [most-specific / lowest-priority-wins](../v3-design-decisions.md#d3--priority-cross-cr-only-) rule
  cleanly *silences* those overlaps (no `ConflictingRouter` noise, because they are resolved by
  priority, not ambiguous). But it raises the real question: **does the webhook record an observed
  image into *every* matching router's status, or only the winner's?** If only the winner's, a
  perpetual-loser monitor observes *nothing* and the pattern is useless; if all matching routers
  record, monitor-all works but every image is now written into two statuses. This is an open
  [Q5](../v3-design-decisions.md#q5--status-hot-path-details-) hot-path decision that "monitor all"
  forces into the open.

This is the one example where the two-CRD collapse has a real ergonomic cost. It is worth deciding
whether "monitor images no router needs" is a use case v3 supports at all, or one it consciously
drops (consistent with "monitoring exists only to serve routing").

---

## Summary — what these examples prove

**The model holds for its core purpose.** Every pure-routing case (1, 2, 3, and the routing half of
5) is *shorter and clearer* in v3 than v2. The two mechanisms doing the work — **list order replaces
priority** and **the prefix replaces the regex** — are the right abstractions: they deleted the
per-upstream `imageFilter` regexes entirely (cases 1–4) and turned v2's cryptic signed
`priority: -10` into a self-evident "put the mirror first" (case 5). The availability-driven model
even made the bitnami excludes (case 3) *unnecessary*. On comprehensibility, v3 wins clearly for the
80% case.

**Gaps surfaced** (all in the "everything" and cross-scope cases). G3, the image-level exclude, was
closed during this exercise by adding the
[image-dimension filter (D9)](../v3-design-decisions.md#d9--image-dimension-filter-post-prefix-refinement-);
two high-severity gaps remain:

| # | Gap | Seen in | Severity |
| --- | --- | --- | --- |
| G1 | **Empty-prefix / catch-all alternative** is required to match across all registries, but is undefined in the spec. | 5, 6 | High — blocks global mirror & monitor-all |
| G2 | **Source host → destination path** convention (`harbor/…/docker.io/library/nginx`) for global mirrors is unspecified in the prefix-swap rule. | 5 | High — blocks global mirror |
| ~~G3~~ | ~~**No image-level `exclude`** on routers.~~ **Resolved:** [D9](../v3-design-decisions.md#d9--image-dimension-filter-post-prefix-refinement-) re-enables `spec.filter`'s `image` dimension as a post-prefix refinement — a 1:1 translation of v2's `imageFilter.exclude`, full cross-registry regex reach. | 5, 6 | ✅ Resolved |
| G4 | **Perpetual-loser monitor**: a catch-all monitor always loses routing, so "monitor all" only works if status is recorded in *every* matching router, not just the winner (open Q5). | 6 | Medium — needs a hot-path decision |

**Two smaller spec clarifications:**

- Confirm a **whole-repository prefix** (no trailing `/`, capturing only `:tag`) is legal and that
  the repo→tag `:` counts as a segment boundary (cases 2, 4).
- Give the copier an explicit **retention** knob to carry `cleanup.retention` (case 5), rather than
  leaning solely on the status GC ([Q5](../v3-design-decisions.md#q5--status-hot-path-details-)).

**The through-line:** v3 is excellent at *"these N registries hold the same images, prefer them in
this order"* — the case it was designed for and the majority of real config. It gets awkward exactly
at the *"do something to every image regardless of source"* patterns (global mirror, monitor-all).
Part of what made those hard — v2's registry-independent regex `imageFilter` for **exclusions** — is
now recovered by the [image-dimension filter (D9)](../v3-design-decisions.md#d9--image-dimension-filter-post-prefix-refinement-),
which cleanly separates *topology* (prefixes) from *scope* (the filter). What remains is the
**catch-all** itself: matching across every source registry needs an empty-prefix alternative (G1)
and, for a global pull-through, a convention for folding the source host into the destination path
(G2). Whether to bless that empty-prefix + host-embedding convention or to consciously scope global
pull-through out of v3 is the main design decision this exercise still raises.

## See also

- [ClusterImageRouter](./clusterimagerouter.md) — routing CRD reference.
- [ClusterImageCopier](./clusterimagecopier.md) — copying CRD reference.
- [v3 design decisions](../v3-design-decisions.md) — rationale and open questions.
