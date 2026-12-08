---
description: Author and review the assigned RHDP Showroom guide.
---

# Author the RHDP Showroom guide

For a review-only request, go directly to [Guide review](#guide-review) with the existing pages and any available walkthrough. Return findings with page references.

For authoring, use the resolved repository and active, validated onboarding spec, including the learner walkthrough, seat URL and project patterns, login and Showroom substitutions. Own root `site.yml`, `ui-config.yml`, and `content/` in that repository. Coordinate missing seat inputs through the orchestrator. Use field names and synthetic values for examples and preview inputs. Use placeholders for any credentials the learner receives.

Create or adapt the FSC Showroom layout with `content/antora.yml`. Start with an introduction, then explain the architecture used in the lab and include useful quickstart diagrams. Follow with access instructions and the agreed exercises. Preserve relevant existing modules. For each exercise, give the starting state, learner actions, and observable result. Describe samples, simulations, and variability where they affect what the learner sees.

When the marketplace skills and their dependencies are available, invoke `showroom:create-lab` in headless mode for authoring. Set `ph_payload.target_dir` to the repo's `content/modules/ROOT/pages/`. Use `mode: new` for a new guide's first module. Use `mode: continue` for each remaining module and pass `previous_module` as the path relative to `target_dir` of the preceding `.adoc` page in navigation. Supply the approved audience and objectives in `ph_payload.spec`, the module's actions and observations in `spec.module_outline`, and attribute names with safe examples in `spec.env.attributes`. Check that navigation covers every approved exercise.

If marketplace authoring is unavailable, use the quickstart's existing Showroom structure or the field content template linked from the [FSC reference](../references/shared-fsc.md). Author the required AsciiDoc pages and navigation directly.

## Guide review

When available, invoke `showroom:verify-content` with `ph_payload.content_path` pointing to the existing pages, `modules: []`, `lab_type: workshop`, and `defined_attributes`, `nav_order`, and `first_use_map` under `shared_context`. Otherwise review the pages directly. Check each exercise's prerequisites, learner-facing terminology, and observable result against the walkthrough when available. Identify which review method ran.

For authoring assignments, fix findings that affect the walkthrough. Return the changed paths, review results, and the playbook, synthetic attributes, and command needed for the [preview](../references/showroom-preview.md).
