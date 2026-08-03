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

## Video

The tool does not re-encode video — that belongs in your editor or in ffmpeg, not in a browser tab. Instead, **Video overlay → Download label PNG** exports a transparent full-frame PNG with the pill positioned exactly as configured, so stills and video carry an identical label.

Pick the frame size, download the PNG, then:

```
ffmpeg -i source.mp4 -i ai-label-1920x1080.png \
  -filter_complex "overlay=0:0" \
  -c:a copy -c:v libx264 -crf 18 -preset medium -pix_fmt yuv420p \
  labelled.mp4
```

`-c:a copy` leaves the audio stream untouched, so only the video is re-encoded and only once. The overlay persists for the full duration, which is what a non-artistic ad needs.

With contrast on **Auto**, the PNG export uses the outline pill — a translucent dark pill with a white ring and white text — because there are no pixels underneath to sample and that variant stays legible over moving footage.

### Video and audio have their own rules

The Code of Practice asks for more than a single label on a frame:

| Content | Expected disclosure |
|---|---|
| Deepfake video, not real-time | Disclaimer at the start **or** the icon in a fixed position throughout |
| Deepfake video, real-time | Icon non-intrusively throughout, plus an opening disclaimer |
| Artistic / satirical / fictional video | Icon for a sufficient duration; for a film, a note in opening and closing credits is normally enough — no permanent on-screen display |
| Deepfake audio under 30 s | Short spoken disclaimer, plain language, at the beginning |
| Deepfake audio over 30 s | Same, repeated at intervals throughout |
| Images | Icon consistently at any exposure, in a fixed place |

An advertisement is not “evidently artistic”, so the relaxed film-credits treatment does not apply to it.

**An AI voiceover is a separate obligation.** If the narration is synthetic, the spoken disclaimer is owed on top of the visual label — a burned-in pill does not discharge it.

> The “AI” mark is an **interim** icon. The Commission has a permanent design in development, so expect to re-export once it lands.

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
