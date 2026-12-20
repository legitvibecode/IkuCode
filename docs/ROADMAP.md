# IkuCode roadmap

This roadmap is directional. Items are not complete until implemented, tested, and documented.

## Phase 1 — Foundations
- [x] Create the public repository and project documentation.
- [x] Define privacy requirements and contribution rules.
- [ ] Select and pin the initial Code - OSS upstream revision.
- [ ] Document upstream license and trademark obligations.
- [ ] Establish a reproducible Windows development build.

## Phase 2 — Privacy baseline
- [ ] Inventory inherited telemetry, experimentation, crash reporting, and network endpoints.
- [ ] Define default-off behavior for optional online features.
- [ ] Audit update and extension distribution flows.
- [ ] Add automated checks for known telemetry configuration and endpoints.
- [ ] Publish a privacy audit with scope and limitations.

## Phase 3 — IkuCode experience
- [ ] Establish IkuCode visual identity and workbench theme.
- [ ] Design customization settings and layout controls.
- [ ] Add a clear Privacy Center.
- [ ] Document extension permissions and third-party network behavior.

## Phase 4 — Quality and releases
- [ ] Add CI for builds and tests.
- [ ] Create reproducible release packaging for Windows.
- [ ] Publish checksums and release notes.
- [ ] Establish a repeatable upstream update and privacy review process.

## Guiding rule

Do not mark privacy features complete based only on configuration. Verify source, packaged output, and runtime network behavior.
