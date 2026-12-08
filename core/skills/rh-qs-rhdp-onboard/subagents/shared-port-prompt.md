---
description: Implement and locally test an approved Shared FSC port.
---

# Implement an approved Shared FSC configuration

Inputs are the resolved repository and active, validated onboarding spec. Read the [Shared FSC contract](../references/shared-fsc.md). Work in the quickstart checkout. The Showroom author owns root `site.yml`, `ui-config.yml`, and `content/`.

Create or adapt the Helm entry point `deploy/rhdp/`. Use the existing charts and images and confine RHDP-specific behavior to the wrapper and its values where possible. Apply the approved source and standard chart changes. Surface additional changes in those areas to the orchestrator before editing. Use order-supplied Git URL and revision for same-repository child Applications. Derive the numbered seat identities from the order count. Namespace or otherwise isolate writable state, identities, routes and permissions per learner. Check names in shared external systems too. Provision shared services once. Re-syncing the chart should converge without erasing learner state or creating duplicate resources. Keep fixtures synthetic and committed values credential-free.

Add repeatable Helm render tests through the repo's normal test entry point. Use `user.count` as the sole seat input alongside the other required synthetic catalog values. With `user.count=1`, assert that only `user1` gets seat resources. With `user.count=2`, assert that both `user1` and `user2` get their own resources, RBAC subjects and URLs. Check shared resources render once and inspect child chart outputs for ownership, configured dependencies and the ordered revision.

When a hook waits for a token, service or other prerequisite, identify what makes it ready and which Argo CD Application owns each side. Assert the effective hook phases and waves in the rendered manifests, including any Helm hooks mapped by Argo CD. Within one Application, compare phases first and waves within each phase. Across Applications, check the readiness condition that lets the consumer proceed. Include the observable completion of the dependent job in the operator pilot. Run the render tests and ordinary deployment regression checks through Factory-permitted Helm and Makefile operations. Ensure a failed assertion makes the test target fail.

Return the changed paths, exact commands and results, order settings, and actual seat URLs, projects, login and attribute substitutions. Flag differences from the approved inputs immediately so the orchestrator can coordinate guide updates. For rebuilt images, give the build and publication steps and the chart values that select them. Identify any checks that still require an ordered environment.
