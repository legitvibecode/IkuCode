# IkuCode privacy design

## Status

This document defines project requirements. It is not a certification or proof that a released build is already telemetry-free. IkuCode is currently in early planning and does not yet ship an editor.

## First-party requirements

IkuCode must not add:
- Usage analytics, behavioral tracking, or advertising identifiers.
- Silent collection of project names, file paths, file contents, or search terms.
- Automatic uploads of crash dumps, logs, or diagnostics.
- Mandatory sign-in or an IkuCode cloud account.

No first-party telemetry endpoint should be present in a release build.

## Network transparency

Some capabilities may require network access, such as update checks, extension downloads, source-control remotes, or optional online services. These must be documented and, where practical, controllable by the user.

Third-party extensions can make their own network requests. IkuCode must clearly explain this boundary and provide controls where technically possible rather than promising control over unreviewed extensions.

## Upstream audit

Because IkuCode is planned to build on Code - OSS, every upstream update must be reviewed for:
- Telemetry and experimentation.
- Error and crash reporting.
- Update checks and download endpoints.
- Extension galleries and recommendations.
- Authentication and account integrations.
- Remote development and cloud-connected features.
- Diagnostics and logging.

Disabling a visible setting alone is not sufficient.

## Verification before release

Before describing a build as telemetry-free, maintainers should:
1. Record the exact upstream commit and patches.
2. Review source code and build output for telemetry and reporting paths.
3. Review first-party endpoints and network-capable dependencies.
4. Test network behavior in a clean environment.
5. Publish the audit scope, limitations, and reproducible build instructions.
6. Repeat the review for every upstream update and release.

## Reporting a privacy issue

Please report suspected privacy or unexpected network behavior through a GitHub issue. Do not include private project files, tokens, credentials, or personal data in a report.
