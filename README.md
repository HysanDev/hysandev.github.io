# Knee Society Score calculator

A static, browser-only calculator based on the supplied departmental form DTRC_KSS_20250930. It implements the form's pain, knee flexion passive ROM, AP/ML laxity, flexion contracture, extension lag and alignment scoring, with the corresponding subgroup and session pathway.

## Try it locally

Open **index.html** in a modern browser. No server, build tool, installation, network connection or login is needed. All CSS and JavaScript are included in that single file.

## Deploy to GitHub Pages

1. Create a repository on GitHub (for example, kss-calculator).
2. Upload index.html into the repository root. README.md and tests.cjs can also be included, or kept separately.
3. Open Settings > Pages. Under Build and deployment, select Deploy from a branch.
4. Select your main branch and /(root), then Save.
5. When published, GitHub will show the website URL, normally https://YOUR_USERNAME.github.io/kss-calculator/.

Only deploy to public GitHub Pages with departmental authorization. A normal github.io address is not restricted to staff, even when some repository plans permit private repositories. For genuine access restriction, use an approved internal intranet or an authorized private GitHub Enterprise Cloud Pages configuration. The noindex tag is a search indexing request, not access control.

## Clinical implementation notes

- This is a departmental adaptation of the Knee Society Score, not the complete unmodified 1989 or 2011 instrument. Use the current approved departmental source form as the authority.
- PROM score = min(PROM / 5, 25). Whole-degree inputs, 0 to 180 degrees, are supported; this is an implementation validation choice. The paper does not specify a maximum input value or whether fractional degrees are permitted.
- AP laxity: no = 10, yes = 0. ML laxity: no = 15, yes = 0.
- All seven distinct components must be provided; incomplete assessments have no total or pathway.
- The total is retained to its exact 0.2-point increments. Thresholds: 77–100 = Excellent / Good, Basic (2–3 sessions); 65 to <77 = Fair, Advanced (5–6 sessions); 0 to <65 = Poor, Advanced (5–6 sessions).
- Negative raw totals are displayed as 0, with a visible note showing the raw total.
- Fractional score threshold interpretation and the zero floor were not explicitly specified on the source form; obtain clinical governance confirmation before patient use.
- No patient identifiers, analytics, API calls or persistent storage. Copy and print transfer the assessment to the user’s chosen destination; follow departmental handling rules there.
- Clinical verification and approval are required before patient deployment; the pathway is a protocol-based aid, not a substitute for clinical judgement.

## Tests

With Node.js installed, run:

    node tests.cjs

The tests independently transcribe scoring choices, exercise 47,040 valid combinations, and check incomplete inputs, invalid PROM, fractional cut-offs, negative totals and summary formatting.

## Source

Departmental paper form DTRC_KSS_20250930, provided by the user, citing Insall et al. (1989) and Miralles-Muñoz et al. (2022).

Version 1.0.
