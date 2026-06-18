---
name: likeness-consent-safety
description: Evaluate consent, likeness rights, face-reference safety, deepfake risk, public figure risk, and disclosure needs for avatar image and video generation. Use when Codex handles face references, realistic personal avatars, client faces, public figures, face swaps, or talking-head videos.
---

# Likeness Consent Safety

## Purpose

Use this skill before creating or publishing realistic avatar content involving a person's face. It protects the user, the subject, and the brand.

## Consent Check

Confirm:

- The subject is the user, or explicit permission exists.
- The intended use is known: private, organic social, ads, client campaign, internal, or commercial.
- The subject understands image generation, video animation, lipsync, and possible reuse.
- The output will not impersonate, deceive, defame, harass, or mislead.

## Block Conditions

Do not proceed when:

- The user wants a realistic likeness of a private person without permission.
- The request targets a public figure for deceptive, sexual, political, fraudulent, or reputationally harmful content.
- The face reference appears scraped, leaked, stolen, or taken from a minor.
- The output would imply endorsement, testimony, attendance, or speech that did not happen.
- The request hides that the avatar is synthetic where disclosure is necessary.

## Safer Alternatives

Offer:

- Use the user's own face.
- Use a fully fictional character.
- Use a stylized non-identifiable avatar.
- Use a licensed model/actor with release.
- Use disclosure labels for synthetic avatar content.

## Output Format

Provide:

`verdict | consent status | allowed uses | blocked uses | required disclosure | safer alternative`

Verdicts:

- `approve`: consent and use are clear.
- `revise`: proceed only after fixes.
- `block`: do not create the requested asset.

When approved, route to the relevant avatar generation skill.
