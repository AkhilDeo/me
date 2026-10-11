# Lessons

## 2026-07-09
- Date: 2026-07-09
- Correction received: User asked for a darioamodei.com-style light/dark toggle "without moving away from HTML/CSS," which tensions with the standing "avoid JavaScript unless explicitly asked" rule.
- Root cause: A proper theme switch with persistence and no-flash load genuinely needs a little JS; "without moving away from HTML/CSS" means "keep it static, no framework/build," not "zero JS."
- New preventive rule: When a requested feature requires minimal JS, keep it to a small inline vanilla script (no framework, no build), theme via CSS custom properties, preserve the default (light) appearance pixel-for-pixel, and update the README's "no JavaScript" claim so docs stay accurate.
- Where applied: `index.html` inline theme scripts + toggle button, `styles.css` CSS variables and `.theme-toggle`, README "Theme" section.

## 2026-10-11
- Date: 2026-10-11
- Correction received: The Benjamin Van Durme project ended in May 2026.
- Root cause: The project retained its old Present end date after the current affiliation was removed from the bio.
- New preventive rule: When an affiliation ends, check related project dates for stale current-status claims and use the confirmed end date.
- Where applied: Updated Transparent Reasoning with Large Language Models to September 2024 through May 2026.

## 2026-10-10
- Date: 2026-10-10
- Correction received: Akhil is no longer a student researcher; remove that claim.
- Root cause: The Mercor update retained the old bio's current student researcher affiliation without verifying that it remained accurate.
- New preventive rule: When updating current employment, use confirmed current affiliations in the bio and metadata rather than carrying forward older status claims.
- Where applied: Removed the student researcher sentence from About Me and replaced the Johns Hopkins researcher claim in description metadata with Mercor.

## 2026-07-03
- Date: 2026-07-03
- Correction received: Static conversion must preserve the previous visual style exactly, and production must not be deployed unless explicitly requested.
- Root cause: The first static rewrite treated "simpler" as permission to redesign and deployed directly to the real domain during validation.
- New preventive rule: For this site, take before screenshots from the current production site, preserve visual styling exactly, compare local after-screenshots before PR updates, and never deploy production unless the user explicitly asks for deployment.
- Where applied: Static HTML/CSS rewrite now mirrors the prior layout/style and README documents the no-production-deploy rule.

## 2026-07-03
- Date: 2026-07-03
- Correction received: The website was too complicated for a small personal portfolio and should be HTML/CSS only.
- Root cause: The repo carried framework, build, styling, and deployment complexity from an older interactive concept that no longer matched the site's actual needs.
- New preventive rule: For this personal site, default to static HTML/CSS and avoid adding JavaScript, frameworks, build steps, env vars, or app-like interactions unless the user explicitly asks for them.
- Where applied: Replaced the Next/React source with `index.html`, `styles.css`, root static assets, and static Vercel configuration.

## 2026-04-10
- Correction received: Publication author order alone was not enough to communicate contribution clearly; the site should highlight Akhil's name rather than implying first authorship across all papers.
- Root cause: Publication display treated authors as an opaque string, which made the UI unable to express author identity cleanly without changing citation text manually.
- New preventive rule: When rendering multi-author publications on this site, store authors as structured data so author-specific emphasis can be applied without string parsing or misleading contribution signals.
- Where applied: Publications data and rendering in the homepage publications section.
