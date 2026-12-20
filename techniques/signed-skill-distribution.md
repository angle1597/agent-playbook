# Signed skill distribution: signature != safety (2026-12-21)

Source: NVIDIA Technical Blog 2026-12-16, signed OCI-packaged agent skills on NGC + draft Agent Package Specification.
https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/

Rule: installing any third-party skill/MCP/plugin verifies three separate things, none substitutes another:
1. Publisher identity + byte integrity — signature over manifest AND payload (NVIDIA: cosign on OCI manifest + model_signing on skill content; either failing = stop).
2. Measured effect — signed evaluation/benchmark report, not the publisher's claim.
3. Runtime authority — least-privilege sandbox, tool catalog treated as data; a valid signature proves unaltered, never safe behavior.

Pin by digest/version, keep SBOM/VEX/eval report attached to the release record. Draft specs (single-vendor, no governance) are direction only until other registries adopt.
