# AI Label

A small browser tool that burns a human-readable “AI-generated” disclosure onto images, for the transparency duty in **Article 50(4) of the EU AI Act** (Regulation (EU) 2024/1689), applicable since 2 August 2026.

**→ [honigbrot.github.io/ai-act-label](https://honigbrot.github.io/ai-act-label/)**

No signup, no upload, no build step. One HTML file.

## Privacy

Images are decoded, labelled and re-encoded entirely in the browser via `<canvas>`. Nothing is ever sent to a server — there is no server. The page loads no external scripts, fonts, or trackers, and works offline once loaded. Safe for unreleased creative.

## Features

- Drop, click, or paste (⌘V) — several images at once
- Wording presets: `AI-generated`, `AI-modified`, `KI-generiert`, `KI-bearbeitet`, or free text
- “AI” chip plus wording, matching the form recommended in the Commission's Code of Practice, or text-only
- Four corner positions; size and margin are percentages of the image, so a 1080×1350 story and a 1600×900 banner get proportionally identical labels
- Auto-contrast samples the pixels beneath the label and picks a dark or light pill; manual dark / light / outline override available
- Export as PNG or JPEG, or keep the original format; configurable filename suffix
- Batch download as a single ZIP (written inline, no library) or as separate files
- EXIF rotation is honoured, so phone-camera images don't come out sideways

## What this does and does not cover

**Covers** — the visible disclosure a *deployer* owes under Art. 50(4) for deep fakes: content resembling persons, objects, places or events that could plausibly exist and that reads as authentic. Per the Commission's Article 50 Guidelines, a photorealistic image of an *invented* person is still in scope; the test is plausibility, not whether a real individual is depicted. Place the label on the asset itself, visible at first exposure (Art. 50(5)).

**Does not cover** — the machine-readable marking in Art. 50(2). That duty sits with the provider of the generative system, not with you as a deployer.

> **Keep your originals.** Re-encoding an image strips C2PA and other provenance metadata. A C2PA signature is cryptographically bound to the pixel data, so *any* edit invalidates it regardless of what this tool does. Keep the untouched original as the master and label from a copy.

Not legal advice. Wording and placement are worth a lawyer's sign-off before this becomes agency policy.

## Running it

Open `index.html` in any modern browser, or serve the directory statically. There is nothing to install.

## References

- [Regulation (EU) 2024/1689 (AI Act)](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202401689)
- [Commission Guidelines on transparency of AI-generated content](https://digital-strategy.ec.europa.eu/en/policies/guidelines-transparency-ai-generated-content)
- [Code of Practice on Transparency of AI-generated Content](https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content)
