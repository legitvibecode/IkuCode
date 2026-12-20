# Privacy audit checklist

This checklist is a release gate, not a statement that the checks have already passed.

## Source and configuration
- [ ] Record the exact Code - OSS upstream commit.
- [ ] Search source and configuration for telemetry, analytics, experimentation, crash reporting, and diagnostic upload code.
- [ ] Review product configuration and build-time flags.
- [ ] Review update, extension gallery, authentication, and remote-development integrations.
- [ ] Review dependencies and their network behavior.

## Runtime
- [ ] Test a clean install with default settings.
- [ ] Observe network requests during startup, idle use, editing, closing, and update checks.
- [ ] Repeat with optional online features disabled.
- [ ] Distinguish IkuCode, upstream, and third-party destinations.
- [ ] Verify that no project content or usage analytics are sent to IkuCode-operated services.

## Extensions
- [ ] Document that extensions may independently access the network.
- [ ] Explain extension source and trust boundaries.
- [ ] Test extension recommendations and gallery behavior.
- [ ] Avoid claiming that unreviewed extensions are telemetry-free.

## Release evidence
- [ ] Publish the audit date, build identifier, test environment, and scope.
- [ ] Publish known limitations and exceptions.
- [ ] Keep reproducible steps and relevant test artifacts.
- [ ] Repeat the audit for every upstream update and release.

**Release rule:** do not advertise a build as telemetry-free until the applicable checks have been completed and the evidence is published.
