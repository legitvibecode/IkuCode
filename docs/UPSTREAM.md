# Upstream policy

## Source project

IkuCode currently intends to build on [Code - OSS](https://github.com/microsoft/vscode), the MIT-licensed source-code distribution of Visual Studio Code. This does not mean every service or component associated with Microsoft's Visual Studio Code distribution is open source or available for reuse.

## Before importing upstream

Maintainers must:
1. Select and record an exact upstream commit SHA.
2. Read the upstream license and all applicable third-party notices.
3. Review product branding, trademarks, marketplace access, and service terms.
4. Record build prerequisites and supported platforms.
5. Identify telemetry, experimentation, update, authentication, and extension-related code paths.
6. Document every patch and its reason.

## Updating upstream

Each update should be a dedicated, reviewable change. Compare upstream changes, rerun tests, review dependency/license changes, and repeat the privacy audit. Do not silently overwrite IkuCode patches.

## Branding

IkuCode must use its own name, icons, product identifiers, and distribution metadata. Do not imply that IkuCode is an official Microsoft product or that Microsoft's trademarks endorse it.
