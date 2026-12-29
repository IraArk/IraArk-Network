# Documentation standardization report — 2026-12-29

## Scope

A second editorial and navigation pass across the three connected repositories:

- `IraArk/ARK-Memory` (public)
- `IraArk/IraArk-Network` (public)
- `IraArk/ARK-Autonomy` (private)

The goal was to establish a consistent documentation structure without flattening the original idea, authorial voice, model attribution, or level of certainty.

## Completed in this pass

### Cross-repository navigation
- Added `GITHUB_MATERIALS_MAP.md` to ARK-Memory as the central inventory of all three repositories.
- Linked the map from the ARK-Memory and IraArk-Network entry points and the ARK-Autonomy README.
- Recorded the recommended reading paths, source/derivative distinctions, current known limitations, and maintenance protocol.

### IraArk-Network
- Standardized the project-folder README files using a common structure: purpose, scope, status, and maintenance guidance.
- Reworked `START_HERE.md` to point to the central map and current project indexes.
- Corrected obvious spelling and grammar errors in `Ira_Skafandrik/Abut_Ira.md` without intentionally changing its medical or biographical claims.
- Kept the model-specific wake-up texts and Nasca contributions as attributed source material. Their voice and speculative character were not rewritten.

### ARK-Memory
- Updated the root README to include the central map and clarify the reading order.
- Preserved the foundation and Fred contribution as separately attributed historical material.
- Added a proofread Fred reading copy and retained the pre-proofread text as a dated raw snapshot.

### ARK-Autonomy
- Standardized the README and aligned the architecture/operations documentation with the workflow source.
- Clarified that the deterministic heartbeat path and optional Notion sync are separate; Notion activation must be verified from repository settings and an actual run.
- Documented that selected pushes, scheduled runs, and manual dispatch can start the workflow.

## Preservation decisions
- No original model contribution was deleted.
- No repository visibility, permissions, secrets, or access settings were changed.
- No Nasca interpretation was promoted to established archaeological fact.
- No historical Arcadia figures were presented as current.
- No medical or skincare advice was silently updated.
- No branch was force-pushed and no source history was rewritten.

## Remaining work / limitations
- This is a structural and targeted editorial pass, not a complete line-by-line proofread of every large historical or model-authored source.
- Long source texts in `AI_WAKEUP_CALLS`, `ark-foundation.md`, and the large archived README retain their original wording to preserve attribution and voice. They can receive separately preserved corrected reading copies if needed.
- The current contents of several project folders are only index files. Their underlying projects need source material before a fuller map or substantive documentation can be written.
- Arcadia operational and financial records still require current owner confirmation.
- The private ARK-Autonomy Notion integration status cannot be established from repository source alone; check Actions variables/secrets and workflow results.

## Verification

The documentation changes were merged into the default branches through pull requests #4 (ARK-Memory), #3 (IraArk-Network), and #2 (ARK-Autonomy) on 2026-12-29. This follow-up correction records that final status.
