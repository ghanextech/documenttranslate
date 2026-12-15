# Project brief — DocumentTranslate

## Name

DocumentTranslate (`documenttranslate`)

## One-line description

Extract and translate document text while keeping the original visible.

## What is the project about?

A text-first document translation utility with OCR for scanned pages and side-by-side review.

## User problem

People receive documents in languages they do not read. Scanned pages make ordinary copy-and-paste translation impossible.

## Proposed idea

Extract text from supported PDFs and images, translate it into a selected language, and display original and translated sections together for human review.

## Target users

- Students and researchers
- Small businesses working across languages
- Community and nonprofit organizations

## MVP scope

- [ ] Import a text PDF or scanned image.
- [ ] Run OCR when a page has no selectable text.
- [ ] Translate into a selected language using a configured provider.
- [ ] Show original and translated text side by side.
- [ ] Flag layout, OCR, and terminology limitations.

## Out of scope for the first version

- User accounts, cloud sync, and paid plans unless a later issue demonstrates a real need.
- Unreviewed destructive actions or automatic submission of user data.
- Unsupported claims about accuracy, legal compliance, or guaranteed output quality.
- Mandatory third-party AI services where a useful local or manual workflow is possible.

## Proposed technology stack

| Python + FastAPI | document pipeline |
| PyMuPDF | PDF text extraction and rendering |
| Tesseract OCR | scanned page recognition |
| Argos Translate / LibreTranslate adapter | optional local translation |
| React + TypeScript | review UI |

## Acceptance criteria for the MVP

- A first-time user can understand the purpose and use the core workflow from the documentation.
- Input validation and failure states are clear.
- Output is verified before the application reports success.
- Automated tests cover the main transformation or workflow.
- Privacy-sensitive data is not collected or transmitted without explicit user action.
- Setup instructions are tested on at least one documented development environment.

## First contribution candidates

- **Build a language/provider adapter interface**
- **Add scanned-page detection**
- **Create bilingual side-by-side text review**

## Project status

Documentation and product definition scaffold. Implementation has not yet been completed. Maintainers should update this section as working features land.
