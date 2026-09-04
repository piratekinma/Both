# Template Security Audit

Date: 2026-09-04

## Scope

This audit covers the clean template release and the September 2026 homepage/About feature update prepared for the public portfolio template repository.

The release branch was created from the existing template repository history, then reusable code and generic placeholder content were added. It was not created by pushing the personal portfolio branch history.

## What Was Checked

- Personal-site names, old profile identifiers, old employer/school/location strings, personal email patterns, and phone/address-style strings.
- Secret-like strings such as API keys, access tokens, passwords, private keys, and certificate blocks.
- Risky file extensions such as PDF, DOCX, ENV, KEY, PEM, P12, PFX, PSD, AI, FIG, SKETCH, ZIP, HEIC, MOV, MP4, JPG, and JPEG.
- Large files over 1 MB.
- Stale old placeholder URLs from the original reference template.
- New client-website, selected-work, project-card, and achievement starter files.
- Missing local assets through `node tools/validate-content.js`.

## Results

- No personal portfolio files were included.
- No resume PDF was included.
- No personal profile photo was included.
- No personal photography originals were included.
- No risky binary/source files were found by extension scan.
- No files over 1 MB were found.
- No private keys or credential files were found.
- Secret keyword matches only appeared inside `README.md` and `SECURITY-CHECKLIST.md`, where those words are used as warnings for users.
- Public `subtlesayak` and `artofpilgrim` URLs appear only in documentation as the template repository, finished example, and source credit.
- The only email-like value is the intentional `your.email@example.com` placeholder.

## Validation

These checks passed:

```bash
node tools/validate-content.js
node --check JS/index.js
node --check JS/viewcontrols.js
node --check JS/achievements.js
git diff --check
```

## Remaining User Responsibility

People who use this template still need to audit their own files before publishing. The template includes `SECURITY-CHECKLIST.md` for that reason.
