<!-- markdownlint-disable -->

# Hardening Report: trstringer--manual-approval/v1.12.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **trstringer--manual-approval/v1.12.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

The Docker action's runs.image uses a mutable tag instead of a SHA256 digest: `image: docker://ghcr.io/trstringer/manual-approval:1.12.0`. Whoever controls that tag can point it at a different image, which is a supply-chain risk. Pin it to a digest instead, e.g. `docker://ghcr.io/trstringer/manual-approval@sha256:<digest> # 1.12.0`.

Locations:

- `action.yaml:58`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yaml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yaml b/action.yaml
index fdd28ae..42ef52c 100644
--- a/action.yaml
+++ b/action.yaml
@@ -57,4 +57,4 @@ outputs:
     description: The status of the approval ("approved" or "denied")
 runs:
   using: docker
-  image: docker://ghcr.io/trstringer/manual-approval:1.12.0
+  image: docker://ghcr.io/trstringer/manual-approval:1.12.0@sha256:59bd4cd8be925c77642bb6a2f32c359ab5568e74d5b47edb3eec26b750d4873c

```

Locations:

- `action.yaml`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, prior-fix

**Notes:**

Pinned runs.image in action.yaml to docker://ghcr.io/trstringer/manual-approval:1.12.0@sha256:59bd4cd8be925c77642bb6a2f32c359ab5568e74d5b47edb3eec26b750d4873c. The digest was resolved from the registry and matches the one the previous harden used. The docker:// scheme and the 1.12.0 tag are kept in the reference.

