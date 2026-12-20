# Andean Digital

A responsive profile card for Diego Andrés Valle Lopera, Senior Software Engineer in Medellín, Colombia. It presents Python, TypeScript, AI, React and Infra alongside an original SVG illustration inspired by the Aburrá Valley.

## Run locally

Open [index.html](index.html) in a modern browser. The page works offline without a server, build step or package installation.

- The theme follows the operating system until you choose light or dark. The browser remembers that choice when local storage is available.
- Select the portrait to view the uncropped photo. Close it with Escape, the close button or a click outside the image.
- **Download CV** saves Diego’s résumé as `CV_Diego_Valle.pdf`, including when offline.

## Implementation

The HTML file includes CSS, JavaScript, SVGs, fonts, both photo sizes and the PDF (about 2.8 MB total). Only distribute `index.html` for the working card. The original `profile.jpg` contains GPS metadata and is unnecessary at runtime.

The download link embeds a Base64 copy of `CV_Diego_Valle.pdf`. When updating the CV, replace the PDF data in the link’s `href` in `index.html` as well. Changing the source PDF alone leaves the embedded copy unchanged.

CSS handles responsive layout and reduced motion. A native dialog keeps keyboard interaction inside the viewer. If the thumbnail fails, the DV monogram remains visible. If either image fails, the viewer is disabled.

## Test results

The final automated run used headless Chrome with networking disabled.

| Check | Result |
| --- | --- |
| Both themes at 320, 375, 768, 1024 and 1440 px | No horizontal overflow. The 320 px layout also passed with 200% text. |
| System theme, manual switching and reload | Passed for both saved preferences. |
| Keyboard and viewer | Visible focus, opening, Escape, scroll lock and focus restoration passed. |
| Photos | Both images loaded and the thumbnail fallback worked. |
| CV download | Keyboard activation in dark mode and a simulated click in light mode saved files byte-for-byte identical to the source PDF. |
| Offline execution | No HTTP requests or console errors recorded. |
| Accessibility | axe-core reported no violations at 320 and 1440 px in either theme or in the tested open dialog. Separate contrast calculations resolved two incomplete checks. The coordinates measured 5.82:1 or higher and the TS icon lettering measured 4.53:1. |

Firefox, Safari, physical mobile devices, and screen readers remain unverified. Automated checks alone cannot establish full accessibility conformance.
