---
name: web-image-performance
description: Diagnose and fix slow, missing, broken, oversized, or burst-loaded website images, including CDN and Next.js optimizer issues. Use for image-loading regressions, responsive delivery, lazy loading, prefetch behavior, browser network failures, or image performance guardrails.
argument-hint: "[page-or-component] [mode:audit|fix|verify]"
---

# Web Image Performance

Use this workflow when images fail to appear, arrive slowly, transfer more data than their rendered size needs, or trigger large request bursts. Work from browser evidence and preserve existing visual behavior.

## Modes

- `mode:audit` (default): diagnose and report evidence without changing files.
- `mode:fix`: diagnose, implement the smallest effective fix, and verify it.
- `mode:verify`: inspect an existing fix for correct request behavior, image sizing, and regressions.

## Workflow

1. Read repository instructions and inspect `git status` before editing. Preserve the user's existing changes.
2. Reproduce the affected page in the requested browser at the relevant viewport. Inspect failed image requests, exact URL, status, initiator, response headers, transfer size, and browser console. Check `currentSrc`, `naturalWidth`, `loading`, and rendered dimensions for the actual image elements.
3. Trace one to three likely causes and validate the most likely first:
   - The source asset or URL is missing, redirected, or denied.
   - The framework image optimizer fails, times out, or is not configured for the host/quality/width.
   - Request scheduling creates a burst, sends oversized originals, or loads off-screen images too early.
   - The image loaded but is hidden, zero-sized, covered, undecoded, or waiting behind a broken loading state.
4. Search all relevant delivery paths: framework image components, raw `<img>` and `<picture>`, CSS backgrounds, imperative `new Image()` calls, preload links, list/grid loops, and image data sources. Inspect optimizer configuration and source dimensions before changing delivery.
5. Fix the measured cause with the smallest scoped change:
   - Never prefetch every image in a collection on mount. Load near-viewport content lazily and fetch hover/focus previews only after intent.
   - Prefer the framework image optimizer for large remote masters. Set accurate `sizes`, dimensions or a stable `fill` container, and quality/width values allowed by the repo configuration.
   - Keep direct delivery only for assets already measured as small and correctly sized, or where optimization is known to break the asset. Do not remove `unoptimized` or add it globally without checking real source and delivered dimensions.
   - Reserve priority/preload for the actual above-the-fold LCP image. Keep below-the-fold imagery lazy.
   - Preserve crop, aspect ratio, blur placeholders, and crossfades. A failed or delayed `onLoad` handler must not permanently hide a usable image.
   - Do not assume CDN transformations, cache behavior, or host availability; verify the exact endpoint and response first.
6. Add a regression test for the behavior that failed, especially request scheduling for large lists. Keep it scoped and assert observable requests rather than implementation wording where practical.
7. Verify a cold browser load and the relevant interaction on desktop and mobile. Confirm visible images finish loading, failed requests are reported by exact URL/status, off-screen items do not trigger a mass fetch, and delivered dimensions fit the rendered slot. Run the repository's typecheck, lint, build, and targeted test commands when available.
8. Report the cause, files changed, browser evidence, checks run, unresolved failures, and any measurement that could not be collected. A successful `HEAD` request alone does not prove the browser's image `GET`, optimizer route, decode, or paint succeeded.

## Guardrails

- Prefer a narrow root-cause fix over global CDN, cache, or image configuration changes.
- Treat optimizer errors and origin errors as separate request paths; inspect both before changing host settings.
- Do not upload assets, change CDN settings, publish, or deploy unless the user explicitly asked for that action.
- If network tooling is unavailable, continue with source/config inspection and the available browser, then state the missing measurement plainly.
