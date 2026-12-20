# IkuCode architecture

## Direction

IkuCode is intended to be a downstream distribution of Microsoft's open-source Code - OSS workbench, not a new editor engine. The initial implementation should preserve upstream editor capabilities while adding a clearly separated IkuCode product layer.

This repository is currently a project shell. The upstream source has not yet been imported or pinned, and no editor build is available.

## Proposed layers

1. **Upstream workbench** — editor, language services, extension host, terminal, source control, and platform integration inherited from a pinned Code - OSS revision.
2. **IkuCode product configuration** — product identity, default settings, branding, update configuration, and distribution metadata.
3. **Privacy controls** — explicit defaults and controls for network-connected features, with an auditable inventory of endpoints and data flows.
4. **Customization** — themes, icon themes, workbench layout, keybindings, and user-facing appearance settings.
5. **Build and release** — reproducible build instructions, dependency/license inventory, automated checks, and signed release artifacts where feasible.

## Repository strategy

Do not copy selected upstream files into this small repository and call it a complete editor. First choose a specific Code - OSS revision, inspect its license and build requirements, then decide whether to maintain a fork or a documented downstream patch set. Keep upstream changes traceable.

## Privacy boundary

Privacy work must be performed against the actual upstream source and packaged application. A list of desired settings is not proof of zero telemetry. Maintain an endpoint inventory that records the feature, destination, purpose, whether it is first-party/upstream/third-party, and the user control available.

## Decisions still required

- Exact upstream commit and update cadence
- Distribution and extension gallery strategy
- Update hosting and update opt-in/default behavior
- Which online integrations are included, disabled, or omitted
- Supported Windows versions and build environment
