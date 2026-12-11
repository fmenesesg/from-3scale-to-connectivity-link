# Feature: rhcl-rhbk-ocp422-slim

## Objective
Slim this workshop App-of-Apps to **RHCL + RHBK (+ Service Mesh + GitOps)** for **OpenShift 4.22**, **1 user**, with **kuadrant-console**, and **no 3scale / showroom / migration UIs**.

## Specs
- **S1**: Disable `3scale-operator`, `workshop-registration`, `showroom`, and migration helmApps (apishift, migration-toolkit remain disabled).
- **S2**: Keep enabled: namespaces, openshift-gitops, operators (slim), servicemeshoperator3, rhbk, rhcl-operator, oauth-users, kuadrant-console.
- **S3**: `userCount: 1`.
- **S4**: Target versions for OCP 4.22 — RHCL `stable` (1.5), RHBK channel `stable-v26.6`, operators channel `stable-4.22`, OSSM via `servicemeshoperator3` `stable`.
- **S5**: RHBK Keycloak CRs use `k8s.keycloak.org/v2beta1` (26.6).
- **S6**: Operators chart must not install RHDH, Pipelines, DevSpaces, image-puller, otel, tempo by default.
- **S7**: Console links must not advertise 3scale / ApiShift / Migration Toolkit / Mailpit.
- **S8**: Brief README note of slim profile + version matrix.

## Out of scope
Developer portal Phase B; dns-prober; rewriting showroom content modules; deleting 3scale chart files from git.

## Route
Delegated writer. Delivery: ask-on-risk. Branch: `feat/rhcl-rhbk-ocp422-slim`.

## Tasks
- [x] T1 S1–S3 values.yaml app toggles + userCount
- [x] T2 S4–S6 operators feature flags + RHBK/RHCL channels + namespaces slim
- [x] T3 S5 rhbk apiVersion v2beta1 + subscription stable-v26.6
- [x] T4 S7 console-links slim
- [x] T5 S8 README + helm template smoke + commit
