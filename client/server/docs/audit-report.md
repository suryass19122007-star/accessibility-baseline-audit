# Accessibility Audit Report

## Website
India.gov.in – National Portal of India

## Audit Method
- Lighthouse Accessibility Audit
- Keyboard-only navigation testing
- Chrome DevTools inspection

## Findings

### WEB-001 – List Structure
Lighthouse detected list items outside valid list containers.

### WEB-002 – Colour Contrast
Lighthouse detected insufficient foreground and background colour contrast.

### WEB-003 – ARIA Child Roles
Lighthouse detected ARIA roles outside their required parent elements.

### WEB-004 – Page Structure
DOM inspection returned MAIN: 0 and NAV: 0. Skip link navigation was successful. Further verification required.

### WEB-005 – ARIA Hidden Focusable Descendants
Lighthouse detected focusable links inside aria-hidden="true" containers.

## Conclusion
Five accessibility findings were documented for further investigation and remediation.
