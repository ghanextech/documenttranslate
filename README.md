# DocumentTranslate

> Extract and translate document text while keeping the original visible.

**An open-source utility by [Ghanex Tech](https://github.com/ghanextech).** Built in the open so developers, students, designers, and users can contribute.

![Project status](https://img.shields.io/badge/status-project%20scaffold-blue) ![License](https://img.shields.io/badge/license-Apache--2.0-green) ![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen)

## What is DocumentTranslate?

A text-first document translation utility with OCR for scanned pages and side-by-side review.

This repository starts with the product definition, technical direction, and contributor documentation. **It is a project scaffold, not a finished application.** Features below are planned until code, tests, and release notes demonstrate otherwise.

## The problem we want to solve

People receive documents in languages they do not read. Scanned pages make ordinary copy-and-paste translation impossible.

## The idea

Extract text from supported PDFs and images, translate it into a selected language, and display original and translated sections together for human review.

## Who can use it?

- Students and researchers
- Small businesses working across languages
- Community and nonprofit organizations

## Planned MVP

The first useful version should focus on these user-visible capabilities:

- [ ] Import a text PDF or scanned image.
- [ ] Run OCR when a page has no selectable text.
- [ ] Translate into a selected language using a configured provider.
- [ ] Show original and translated text side by side.
- [ ] Flag layout, OCR, and terminology limitations.

## Proposed technology stack

The stack is a starting proposal. Contributors may suggest alternatives through an issue before a large dependency or architecture change.

| Technology | Purpose |
|---|---|
| Python + FastAPI | document pipeline |
| PyMuPDF | PDF text extraction and rendering |
| Tesseract OCR | scanned page recognition |
| Argos Translate / LibreTranslate adapter | optional local translation |
| React + TypeScript | review UI |

## Suggested repository structure

```text
documenttranslate/
├── docs/                 # Product, architecture, roadmap, and development docs
├── tests/                # Automated tests and safe fixtures
├── .github/              # Issue and pull request templates
├── README.md
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
├── SECURITY.md
├── SUPPORT.md
├── PRIVACY.md
└── LICENSE
```

The application source folders will be added with the first implementation PR; see [Development setup](docs/DEVELOPMENT.md).

## Getting started

1. Read [the project brief](docs/PROJECT_BRIEF.md) to understand scope and acceptance criteria.
2. Read [CONTRIBUTING.md](CONTRIBUTING.md) before making changes.
3. Check open issues and choose an issue labelled `good first issue` or `help wanted`.
4. Follow [Development setup](docs/DEVELOPMENT.md). The scaffold does not yet contain a runnable application, so implementation PRs should add the relevant package manifests and tests.

## How can anyone contribute?

You do not need to be an employee of Ghanex Tech. Contributions are welcome from beginners and experienced contributors, including:

- **Developers:** implement features, fix bugs, improve performance, write tests, and review code.
- **Designers:** improve usability, responsive layouts, accessibility, and icons.
- **Technical writers:** improve setup guides, examples, troubleshooting, and translations.
- **Testers and users:** report reproducible issues, test edge cases, and suggest useful workflows.
- **Domain contributors:** review requirements, file-format behaviour, privacy, and accessibility.

Start with an issue or discussion for larger changes. Small documentation corrections can usually be submitted directly as a pull request.

## Roadmap

- [ ] **Milestone 1:** Text PDF extraction and side-by-side translation
- [ ] **Milestone 2:** OCR for scanned documents
- [ ] **Milestone 3:** Local translation packs and layout-aware exports

Track detailed tasks in [docs/ROADMAP.md](docs/ROADMAP.md). Roadmap items are proposals, not delivery promises.

## Privacy and safety

Documents can contain legal, financial, or personal data. Prefer local OCR and translation. If a remote provider is used, show the provider and obtain consent. Clearly state that translations are not certified.

Read [PRIVACY.md](PRIVACY.md) and [SECURITY.md](SECURITY.md) before submitting data-handling or security-sensitive changes.

## Project documentation

- [Project brief and requirements](docs/PROJECT_BRIEF.md)
- [Architecture proposal](docs/ARCHITECTURE.md)
- [Development setup](docs/DEVELOPMENT.md)
- [Roadmap](docs/ROADMAP.md)
- [Contributing guide](CONTRIBUTING.md)
- [Code of conduct](CODE_OF_CONDUCT.md)
- [Security policy](SECURITY.md)
- [Privacy notes](PRIVACY.md)
- [Support](SUPPORT.md)

## License

Licensed under the [Apache License 2.0](LICENSE). Contributions are submitted under the same license unless a separate written agreement says otherwise.

## Repository topics

`document-translation, ocr, language-tools, ai, open-source`

---

Maintained in the open by [Ghanex Tech](https://github.com/ghanextech). Suggestions and contributions are welcome.
