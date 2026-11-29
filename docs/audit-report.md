# Accessibility Audit Report – India.gov.in

## Audit Overview
- Website: https://www.india.gov.in/
- Tool: Chrome Lighthouse
- Audit area: Accessibility
- Lighthouse version: 13.5.0
- Audit date: 29 November 2026

## WEB-001 – List Structure
- **Issue:** List items are not contained within appropriate list parent elements.
- **Evidence:** Lighthouse identified list structure problems in page and footer sections.
- **Severity:** Medium
- **User impact:** Screen-reader users may not understand the correct list structure.
- **Recommended fix:** Use appropriate `<ul>`, `<ol>` and `<li>` elements.
- **Status:** Open

## WEB-002 – Colour Contrast
- **Issue:** Some text does not provide sufficient contrast against its background.
- **Evidence:** Lighthouse reported insufficient colour contrast.
- **WCAG reference:** 1.4.3 Contrast (Minimum) – requires manual verification.
- **Severity:** Medium
- **User impact:** Users with low vision may find text difficult to read.
- **Recommended fix:** Adjust foreground and background colours to meet contrast requirements.
- **Status:** Open

## WEB-003 – ARIA Child Roles
- **Issue:** Some elements with ARIA roles are missing required parent-role relationships.
- **Evidence:** Lighthouse reported elements with roles that were not contained by required parent elements.
- **Severity:** Medium
- **User impact:** Assistive technologies may not interpret the interface structure correctly.
- **Recommended fix:** Correct the ARIA parent-child relationships or use appropriate native HTML elements.
- **Status:** Open

## WEB-004 – Page Landmarks
- **Issue:** Main and navigation landmarks were not detected in the DOM query.
- **Evidence:** `document.querySelectorAll('main, [role="main"]').length` returned 0; `document.querySelectorAll('nav, [role="navigation"]').length` returned 0. The skip-to-main-content control was tested and moved focus to the main content.
- **Severity:** Low
- **User impact:** Landmark navigation may be less convenient for assistive technology users.
- **Recommended fix:** Review and add appropriate semantic landmarks where needed.
- **Status:** Open – further verification required

## WEB-005 – Focusable Elements Inside Hidden Containers
- **Issue:** Focusable links were found inside elements marked `aria-hidden="true"`.
- **Evidence:** Lighthouse identified affected links in the trending section, service carousel and banner.
- **Severity:** Medium
- **User impact:** Keyboard users may focus links that screen readers cannot access.
- **Recommended fix:** Remove focusable elements from hidden containers or remove them from keyboard navigation while hidden.
- **Status:** Open

## Audit Summary
Five accessibility and semantic-structure findings were documented. These findings require developer review and remediation. Lighthouse results and DOM observations should not be treated as proof of a WCAG failure unless manually verified.
