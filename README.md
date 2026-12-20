# IkuCode

**Your code. Your privacy. Your rules.**

IkuCode is a planned, privacy-first and deeply customizable code editor. The current technical direction is to build on the open-source [Code - OSS](https://github.com/microsoft/vscode) project.

> **Development status: early planning.** This repository does not contain a distributable editor yet. The privacy and feature statements below describe project requirements, not already-audited guarantees.

## Project goals

- **Privacy by default:** no IkuCode-operated telemetry, analytics, advertising, or mandatory account.
- **Transparent networking:** document network-connected features and give users control wherever practical.
- **Deep customization:** themes, icons, layouts, keybindings, and editor behavior.
- **Open development:** public source, documented decisions, and community contributions.
- **A capable editor:** build on the Code - OSS ecosystem instead of reinventing the editor engine.

## Privacy commitments

IkuCode will not intentionally collect or transmit editor usage data, project names, file contents, search queries, or diagnostics to IkuCode-operated services.

A zero-telemetry promise must cover more than a UI setting. Before a release, we must audit inherited upstream code, update services, extension behavior, crash reporting, marketplace integrations, and build configuration. Third-party extensions can make their own network requests; IkuCode must clearly document this boundary.

Read the [Privacy Design](docs/PRIVACY.md) for requirements and the planned verification process.

## Planned customization

- Theme and icon-theme support
- Workbench layout and panel placement
- Keyboard shortcuts and command customization
- Fonts, editor appearance, and motion preferences
- Clear settings for optional network-connected features

## Technology direction

- Base: Code - OSS
- Initial target: Windows
- Upstream compatibility: tracked and documented
- Build and release automation: planned

The exact upstream revision, build process, and dependency policy will be documented before publishing binaries.

## Contributing

Contributions, bug reports, and thoughtful feature proposals are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

IkuCode-authored materials are provided under the MIT License unless a file states otherwise. Code - OSS and bundled third-party components retain their own licenses and notices. See [LICENSE](LICENSE) and the relevant upstream notices.

---

IkuCode is not affiliated with or endorsed by Microsoft.
