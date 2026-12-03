<!-- markdownlint-disable -->

# Hardening Report: trstringer--manual-approval/v1.13.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **trstringer--manual-approval/v1.13.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

Docker action references a mutable image tag instead of a SHA digest: `image: docker://ghcr.io/trstringer/manual-approval:1.13.0`. Pin it to a digest, e.g. `docker://ghcr.io/trstringer/manual-approval@sha256:<digest> # 1.13.0`.

Locations:

- `action.yaml:72`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index 22f4e3c..b759e8f 100644
--- a/action.yaml
+++ b/action.yaml
@@ -66,4 +66,4 @@ outputs:
     description: The status of the approval ("approved" or "denied")
 runs:
   using: docker
-  image: docker://ghcr.io/trstringer/manual-approval:1.13.0
+  image: docker://ghcr.io/trstringer/manual-approval:1.13.0@sha256:7cac2dde511346ae728d44e6a4c6385e5cd4b1a612e2158712448cfc4414b15b

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yaml to docker://ghcr.io/trstringer/manual-approval:1.13.0@sha256:7cac2dde511346ae728d44e6a4c6385e5cd4b1a612e2158712448cfc4414b15b. The digest came from a registry lookup and matches the previous harden's patch. The docker:// scheme and the inline tag are kept.

