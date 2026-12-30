# Changelog

Syncs from the Figma file **Ertah app 27** into this repo. Figma stays the source of truth.

## 0.5.0 · 2026-12-30 · Labelled bottom bar, new service icons, Home by subscription

- **Bottom bar:** the labelled bar is the one to build (`17:300`): 312×64, icon over a 10px label, active tab on an `action/primary-subtle` pill. The floating bar without labels is saved for later and not used on any screen. Its 4 icons are in `assets/icons/bottom-nav/`.
- **Service icons:** 14 SVGs in `assets/icons/service/`. 11 are redrawn, `mojaz` keeps its wordmark, `parking` is new. They are fills only, so tint them with a color filter. `jobcard` and `parking` still wait for design approval.
- **New token** `service/mojaz-subtle` → `ErtahColors.serviceMojazSubtle`, the background of the Mojaz icon tile. It is a required constructor argument, so code that builds its own `ErtahColors` must add it.
- **Home by subscription (in review, don't build yet):** new section `1040:3027` (HM-03, HM-04, HM-06). HM-05 is in the Home section `59:5296`. HM-01 is no longer on that page.
- **Notifications** moved in Figma to `1020:82469`; manifest and indexes updated.
- `figma_export.py icons` now also exports the bottom bar icons (manifest `iconFrames.bottom-nav`).
- New `design-system/components.md` with the specs.

0.4.0 was never merged. `ertah-app-v0.4.0_1.patch` describes a Home and Operations design that was undone on 2026-12-29. Don't apply it.

Known: 4 older manifest sections no longer exist in Figma (`30:3`, `38:954`, `164:15458`, `65:6466`), so `figma_export.py screens` stops at the first of them. They need a separate job card and phone input sync.

## 0.3.0 · 2026-11-18 · English (LTR)

- **Fonts per language.** Figma's Typography collection now has two modes: Arabic = IBM Plex Sans Arabic, English = Inter. `ErtahTypography` adds `fontFamilyArabic`, `fontFamilyEnglish`, `fontFamilyFor(locale)` and `forLocale(style, locale)`. `ErtahTheme.light/dark` take an optional `locale` (default `ar`). In English, Inter falls back to IBM Plex Sans Arabic for Arabic strings that stay Arabic (plates, "العربية", customer message previews).
- **Inter bundled** in `packages/ertah_design_system/fonts/` (OFL 1.1) and registered in the pubspec.
- **English screens indexed.** New page *Mobile App · English* (`189:17631`): 35 `EN · …` sections, one per Arabic section. Added to `figma-manifest.json` › `englishScreenSections`, `figma-index.md` and the new `screens-index.md`.
- **Design System section 13 · English (LTR)** (`192:1716`) added to the manifest and index. `Direction = RTL | LTR` is now on 69 component sets in Figma.
- `figma_export.py screens-en` exports the English screens to `design-system/screens-en/`.
- `design-system/README.md`: new *English / LTR* section (how to switch locale, direction, mirror-vs-keep rules).
- Open question (Figma): plate strings like "2124 أ-ب-أ" in LTR text render with mixed bidi order. Logged under *Known gaps*.

No changes to colors, spacing, radius or shadows.

## 0.2.0 · 2026-11-17

- **Font family:** DIN Next LT Arabic → IBM Plex Sans Arabic (open source, OFL 1.1). The font files are now in the repo and the pubspec `fonts:` block is active; the licensing gap is closed.
- **New Mobile App sections** added to the manifest and indexes: IFP check-in report (`162:14053`), IFP check-out & maintenance report (`176:19426`), Job card check-in/out reports (`164:15458`), E-invoicing B2B customer (`180:15819`), credit note (`181:16208`), phased onboarding update (`182:16614`) and link payment request (`183:17080`).
- **FigJam board** *Ertah App · Service Flows* (15 sections) added to the manifest under `figjamBoards`, with `design-system/flows.md`. The board doesn't cover the 7 new sections yet.
- `figma_export.py flows` exports each board section as PNG to `design-system/flows/`.
- New `design-system/screens-index.md` and this changelog.
- Design System section 10 renamed in Figma to *10 · Web app (desktop & mobile web)*; index updated.

Still open in Figma: `Micro/11 Bold` uses weight 400, `bg-overlay` is opaque, `service-einvoice` / `service-payments` / `service-jobcard` share `#1b68ff`, no dark-mode shadows.

## 0.1.0

- First export: tokens (primitives, semantic light/dark, typography, dimensions, effects), Flutter package `ertah_design_system`, Figma index and `figma_export.py icons|screens`.
