# Accessibility Baseline & Repository Architecture Audit

## Project Overview
An accessibility audit of India.gov.in and a foundation for an accessible, maintainable full-stack application.

## Objectives
- Perform Lighthouse accessibility testing.
- Conduct keyboard-only navigation testing.
- Document five accessibility findings.
- Establish a monorepo-style project structure.

## Website Audited
India.gov.in – National Portal of India

## Tools
- Chrome DevTools
- Lighthouse
- Git and GitHub
- HTML, CSS and JavaScript

## Repository Structure

```text
accessibility-baseline-audit/
├── client/
│   └── README.md
├── server/
│   └── README.md
├── docs/
│   ├── audit-report.md
│   └── architecture.md
├── tests/
│   └── README.md
└── README.md
```

## First Vertical Feature Slice
Accessible Government Service Listing.

- Client: Displays government services.
- Server: Provides service data through an API.
- Tests: Verify keyboard navigation and accessibility.

## Future Improvements
- Develop frontend components.
- Implement backend APIs.
- Add automated accessibility tests.
- Improve screen-reader support.
