# CIN & LLPIN Checker

A static, browser-only bulk validator/decoder for Indian Corporate Identity Numbers (CINs) and LLP Identification Numbers (LLPINs).

## Run locally
Open `index.html` in a browser. No build step, dependencies, API key, or backend is required.

## Deploy free with GitHub Pages
1. Create a public GitHub repository, for example `cin-llpin-checker`.
2. Upload `index.html` (and this README if desired) to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. GitHub will provide the public site URL after deployment finishes.

## Validation scope
- CIN structure: `L/U` + 5 digits + 2-letter jurisdiction + 4-digit year + 3-letter ownership code + 6 digits.
- LLPIN structure: 3 letters + 4 digits (hyphen optional).
- Checks known jurisdiction and ownership-code tables, plus year bounds.
- Format validation is not an MCA registry lookup. It cannot confirm existence, active status, current listing status, or the authoritative legal particulars of an entity.

## References
- Ministry of Statistics and Programme Implementation, Annual Survey of Industries instruction manual: CIN field layout and ownership codes: https://des.delhi.gov.in/sites/default/files/DES/generic_multiple_files/asi_manual_2022-23.pdf
- MCA portal (official company/LLP services): https://www.mca.gov.in/
- MCA Find LLPIN: https://www.mca.gov.in/content/mca/global/en/mca/fo-llp-services/find-llpin.html
