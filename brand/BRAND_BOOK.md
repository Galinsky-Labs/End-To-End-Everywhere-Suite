# End-to-End Everywhere Suite — Brand Book

Version 1.0 · 28 November 2026 · Owner: Galinsky Labs · Made to the [Brand Forge Standard](https://github.com/Galinsky-Labs/Brand-Forge/blob/main/STANDARD.md)

Files: [`brand.json`](brand.json) (tokens) · [`logo/`](logo/) (SVG) · [`RESEARCH.md`](RESEARCH.md) (sources and evidence)

> **Strategic insight.** Every encrypted product says "private"; almost none says what is *not* yet protected, and the people the Suite serves today (developers, contributors and curious technical individuals) have learned to distrust that gap. The Suite already has a five-word truth, **"Encryption belongs at the endpoints"**, and a README that refuses green-lock overclaims. So the brand should feel like a well-made everyday object, not a vault: warm petrol glaze on linen, a friendly rounded display face, and a voice that puts each limitation in the same sentence as the feature it limits. It is family to E2EESA (the Standard draws the boundary; the Suite carries the Capsule) but it speaks to people, not committees. **Private by design. Honest about the rest.**

### Family note

The Suite is one of two public End-to-End Everywhere projects. **E2EESA, the Standard,** defines invariants, profiles and conformance rules ([its brand book](https://github.com/Galinsky-Labs/End-To-End-Everywhere-Security-Architecture-Standard/blob/main/brand/BRAND_BOOK.md)). **The Suite** implements them as software people can run. They share family DNA:

| Shared | E2EESA | Suite (this book) |
|---|---|---|
| Endpoint pair: two 15-unit discs joined by a 4-unit path, on a 64-unit grid, 8-unit container stroke | Held in **square brackets**: the boundary of a claim | Held in a **capsule**: the portable encrypted object |
| Family Indigo `#1F2F5C` | Primary | Secondary |
| Warm paper grounds | Paper `#F6F3EA` | Linen `#FBF6EF` |
| Warm accent on the path | Brass `#A8791E` | Saffron `#F2B441` |
| Source Sans 3 (text) + Source Code Pro (code) | Display: **Source Serif 4** (authority) | Display: **Figtree** (approachability) |
| Imagery: a cube on cloth/paper, two endpoints joined by a bar, window light | Indigo enamel and brass, cool north light | Petrol glaze, porcelain and saffron enamel, warm morning light |

The Standard always reads as the reference; the Suite always reads as the tool. When both appear together, the Suite layout hosts a short line, "Built against E2EESA", in Family Indigo, never an E2EESA badge or seal.

---

## 1. Brand essence

### Purpose · Mission · Vision
- **Purpose.** Put encryption where it belongs: on the devices of the people who own the data.
- **Mission.** Build one open, reusable cryptographic core, a portable encrypted envelope (the E2E Capsule) and honest tools on top of it, so that developers and, later, everyday people can use end-to-end encryption without inventing cryptography or trusting a server with plaintext.
- **Vision.** End-to-end encryption that is as ordinary as a sealed envelope, in every app people already use, with its limits printed on the outside.

### Positioning
For **developers and technically curious people** who **want end-to-end encryption in ordinary tools without inventing their own cryptography**, the End-to-End Everywhere Suite is the **open-source implementation layer** (a Rust core, portable encrypted Capsules, a local CLI and an SDK preview) that **keeps plaintext on the endpoints and lets services carry only ciphertext**. Unlike **polished apps that wrap their limits in a green padlock**, it **shows every limitation in plain words and builds against the published E2EESA profiles.**

### Promise
**Your plaintext stays on your endpoints, and we will always tell you what is not yet protected.**

The promise has two halves on purpose. The first is the architecture (`README.md`: "Endpoints decrypt; services coordinate, store, and transport ciphertext"). The second is the behaviour that makes the first believable (`README.md`: "No green-lock overclaims"; `SECURITY.md`: "Known security boundaries").

### Values (what each means in practice)
| Value | In practice |
|---|---|
| **Endpoints first** | Copy and diagrams always start on the person's own device. A relay, queue or store is drawn *outside* the plaintext boundary and labelled "carries ciphertext". |
| **Candour** | Every feature ships with its limit in the same paragraph and the same type size. Footnotes are not allowed to hold limitations. The status chip "Pre-alpha" stays visible on every surface until a release gate says otherwise. |
| **Explicit trust** | "Imported" and "verified" are different words, different chips and different colours. Nothing turns a contact trusted except a person comparing fingerprints. |
| **Care in defaults** | The safe path is the default button. A downgrade (password-only restore, armor, URI handoff) is a named, visible choice with a one-line reason. |
| **Built in the open** | Apache-2.0 source, public threat model and release gates. Every claim on a page links to the doc that backs it. |

### Personality — archetype, traits, "this, not that"
**Archetype:** the **Everyperson**, with a **Caregiver's** protectiveness. The Suite talks like a capable friend who builds things in their own workshop: on your level, practical, and quietly watching out for you. It is not a guru (that is the Standard's Sage) and not a hero who fights hackers.

| Trait | This | Not that |
|---|---|---|
| Friendly | "Compare these 64 characters with Bob, by phone or in person." | "Perform out-of-band fingerprint verification." / "Easy peasy!" |
| Protective | "Copy this anchor somewhere separate now. Without it, an older backup could be restored without warning." | "WARNING: ROLLBACK RISK." / "You should have known." |
| Plain-spoken | Explains "anchor" the first time it appears. | Jargon without a gloss; or baby talk. |
| Candid | "Not yet available: apps, network delivery, forward-secret messaging." | "Coming soon!" or silence. |
| Practical | Shows the exact command. | Mission statements without a next step. |
| Warm | Linen, glaze, morning light; a rounded display face. | Mascots, emoji confetti, cute error pages. |

---

## 2. Audiences

Personas are illustrative composites built from the research, not real users. The Suite has no published user base, and none is claimed.

### Persona 1 — Priya, Rust developer adding encryption to a note-taking app
- **Goal:** add end-to-end encrypted sync to a small app without choosing primitives herself.
- **Pains:** crypto libraries that hand her footguns; docs that oversell; not knowing which guarantees she can repeat to her own users.
- **Context:** editor and terminal, `docs/application-sdk.md` in a browser tab, `cargo test` running.
- **The brand must make her feel:** *equipped and safe to build on it, knowing exactly where the edges are.* Exact API names in mono, limits stated next to each call, no marketing in docs.

### Persona 2 — Marcus, open-source contributor and security reviewer
- **Goal:** understand the threat model and find something worth fixing or reviewing.
- **Pains:** projects whose website claims more than the code; review status quietly rounded up.
- **Context:** `docs/threat-model.md` beside the source; GitHub issues; long reading sessions.
- **The brand must make him feel:** *respected and welcome to push back.* Visible "pending" states, links from every claim to source, no implied endorsements.

### Persona 3 — Ana, privacy-curious technical individual
- **Goal:** build the CLI and exchange a signed, encrypted note and file with a friend over email.
- **Pains:** past PGP experiences; not knowing whether she did the fingerprint step "right"; fear of losing access.
- **Context:** a laptop at home, a phone call with her friend to compare fingerprints.
- **The brand must make her feel:** *looked after, not tested.* Step-by-step wording, one action per message, reassurance that nothing was trusted until she said so.

**Future audiences** (everyday people, IT teams, organizations) are named in the README but not served by any current surface. The brand's warmth is chosen so it can grow to them; until apps exist, the book does not market to them.

---

## 3. Messaging

### Tagline
**Encryption belongs at the endpoints.**
It is already the headline of the Suite's site, so it keeps continuity. It states the architecture rather than an adjective ("secure", "private"), and it reads naturally aloud as one breath. It also contains the brand's stance: plaintext belongs to the person, not to the service.

**Alternates**
1. **Private by design. Honest about the rest.** The brand promise in seven words, and the one line no competitor in the scan could say. Use on the landing page under the headline, in talks and social bios. Avoid it in API docs, where it reads as marketing.
2. **Everyday end-to-end encryption, built in the open.** Leads with the Everyperson ambition and the open-source fact. Use for the GitHub description, package metadata and community posts. Weaker as a headline because it is long and "everyday" overstates today's CLI-only reality; pair it with the pre-alpha chip.

### Pitches
- **10 words:** Open-source tools that keep your plaintext on your own devices.
- **30 words:** The End-to-End Everywhere Suite is an open-source Rust foundation for everyday end-to-end encryption: portable encrypted Capsules, verified contacts, a local CLI and an SDK preview. Pre-alpha, and honest about what is not yet protected.
- **100 words:** Most "private" products ask you to trust their servers. The End-to-End Everywhere Suite starts from the other end: your device encrypts, your contact's device decrypts, and anything in between only carries ciphertext. Today it is a pre-alpha, open-source Rust foundation: text and file encryption in portable Capsules, a contact book that refuses unverified or changed keys, an encrypted local vault, backup and recovery, a command-line tool and an early SDK for developers. Apps, network delivery and forward-secret messaging are not built yet, and the project says so on every page. It is built against E2EESA, the open End-to-End Everywhere security standard.

### Key messages by audience
| Audience | Message | Proof in the repository |
|---|---|---|
| Developers | "Add end-to-end encryption without picking primitives." | `docs/architecture.md` ("Application layers may not bypass the core runtime"); `docs/application-sdk.md` |
| Contributors and reviewers | "Every limit is written down; come and test it." | `SECURITY.md` "Known security boundaries"; `docs/threat-model.md`; `docs/release-gates.md` |
| Curious individuals | "Nothing is trusted until you compare fingerprints." | `docs/contact-lifecycle.md`; CLI: "Importing a public `e2ec:v1:` card never verifies it" (`docs/cli.md`) |
| Everyone | "Encrypt here, carry it anywhere." | Binary, ASCII-armored and `e2ed:v1:` URI deliveries (`docs/cli.md`) |
| Family / standards community | "Built against E2EESA, with status recorded honestly." | `docs/e2eesa-binding.md`; `security/e2eesa-status.json` |

### Proof points (all verifiable; use exactly)
- **Pre-alpha.** "Interfaces and cryptographic profiles are not yet stable." (`README.md`)
- **Open source, Apache-2.0**, Rust workspace of **15 crates**.
- Text and chunked-file encryption; authenticated **multi-recipient** Capsules; optional **signer verification**.
- Encrypted contact book that **blocks unverified, changed and revoked** contacts.
- **Receive-once receipts** committed before plaintext is returned; **local backup and recovery** under an independent anchor.
- Local CLI `e2ee`: binary, **ASCII-armored** (email-friendly) and small **URI** deliveries; Rust **SDK preview**.
- **43** design documents in `docs/`, including a public threat model and release gates.

**Never claim:** an app, a hosted or network service, users or customers, an audit, independent review, certification or E2EESA conformance, forward secrecy, replay protection, "production-ready", or protection for "sensitive personal, medical, legal, or business communications" (`SECURITY.md`).

### Boilerplate
> **About the End-to-End Everywhere Suite.** The End-to-End Everywhere Suite is an open-source (Apache-2.0) implementation of end-to-end encryption, maintained by Galinsky Labs. Its principle is simple: endpoints decrypt; services only coordinate, store and carry ciphertext. The pre-alpha Rust foundation includes portable encrypted Capsules for text and files, a verified-contact model, an encrypted local vault with backup and recovery, a local command-line tool and an SDK preview. Apps, network delivery and forward-secret messaging are not yet available, and the code has not been independently audited. The Suite is built against E2EESA, the open End-to-End Everywhere Security Architecture Standard. Source: github.com/Galinsky-Labs/End-To-End-Everywhere-Suite.

### Naming conventions
- **Product name:** End-to-End Everywhere Suite (hyphens, lowercase "to"). The repository writes "End-To-End"; new copy uses "End-to-End". Short form in prose: **the Suite** (capital S). Never "E2EE" as the product name: E2EE is a generic term.
- **Command and crates:** `e2ee` (the CLI) and `e2ee-*` crates, always in Source Code Pro.
- **Core nouns** (capitalised only where shown): **Capsule** (E2E Capsule) · vault · contact card · fingerprint · anchor · receipt · delivery · endpoint.
- **Feature names:** plain sentence-case nouns that say what happens: "Signed attachments", "Receive-once receipts", "Local backup and recovery", "Email-friendly deliveries". No invented brand words; never prefix with "Secure", "Safe", "Shield" or "Lock".
- **Status words:** Pre-alpha · In source · Preview · Experimental · Not yet available. Never "Beta", "Coming soon" or "Launching".
- **Family:** "E2EESA" or "the Standard"; relation: "built against E2EESA", never "E2EESA certified/compliant".

---

## 4. Voice and tone

### Principles
1. **Start on the person's device.** Say what happens locally first, then what leaves.
2. **Put the limit in the same sentence.** "Saved to a new private file. Protect the file yourself; this tool doesn't encrypt it at rest."
3. **Give the next step.** Name the command, button or person ("compare with Bob").
4. **Everyday words first.** Define a term of art at first use; keep sentences short (aim for Flesch–Kincaid grade 7–8 in UI and site copy; docs may go higher).
5. **Never round up.** Pre-alpha is pre-alpha. Pending review is pending.

### Tone by context
| Context | Tone | Example |
|---|---|---|
| Onboarding | Warm, step-by-step, second person | "Let's create your identity. It lives only on this computer, protected by a passphrase you choose." |
| Error | Calm, specific, nothing blamed, a way forward | "These passphrases don't match. Nothing was created. Try again." |
| Trust decision | Slow, explicit, protective | "Compare all 64 characters with Bob by phone or in person. Only then choose Verify." |
| Success | Understated, scoped | "Verified text saved to a new private file. Only you can open it here." |
| Legal / status | Literal and complete | "Pre-alpha. Not independently audited. Do not use for sensitive personal, medical, legal or business communications." |
| Social | Curious, concrete, one idea per post | "If the server can read it, it isn't end-to-end. Here's what the Suite keeps on your device, and what it doesn't protect yet." |

### Use / avoid
| Use | Avoid |
|---|---|
| on your device; endpoint | in the cloud (for plaintext) |
| verified contact; compare the fingerprint | trusted automatically; auto-verify |
| not yet protected; not yet available | coming soon; seamless |
| pre-alpha; preview; experimental | beta; production-ready |
| fails closed; refuses | blocks hackers; stops attacks |
| anchor (with a gloss) | magic token |
| ciphertext (with a gloss in UI) | scrambled gibberish |
| built against E2EESA | E2EESA certified; compliant |
| private file (0600) | secure file |
| military-grade, unbreakable, bank-level, 100% secure, hack-proof, zero-knowledge (as a slogan), trusted by: **never** | |

### Style rules
- Sentence case for headings, buttons and menu items. Status chips in title case, one or two words.
- Contractions are welcome in UI and site copy ("doesn't", "you'll"); not in `SECURITY.md` or legal notices.
- Oxford comma. Numerals for counts. ISO dates (2026-11-28) in technical material; "28 November 2026" in prose.
- Code, commands, file paths, fingerprints, anchors and IDs in Source Code Pro. Fingerprints are grouped in fours for reading aloud.
- One action per message. If a message needs two actions, number them.
- Exclamation marks: none in security messages; at most one per page elsewhere.
- Terminal output: plain text first, colour optional, and `NO_COLOR` respected.

### Before → after (real copy from this repository)
| # | Where | Before (verbatim) | After | Why |
|---|---|---|---|---|
| 1 | `crates/e2ee-cli` stderr | "Password-only local protection; no independent identity pin or rollback protection." | "Protected by your passphrase only. Without a separate anchor, an older backup could be restored without warning. Use `--anchor` to prevent that." | Same facts; says what could happen and what to do. |
| 2 | `desktop/notes_contacts.py` | "Import does not trust a contact. Compare the full fingerprint through a separate channel." | "Imported, not verified. Compare all 64 fingerprint characters with this person by phone or in person, then choose Verify." | "Separate channel" becomes concrete examples; next step named. |
| 3 | `crates/e2ee-cli` | "Receipt committed. Retain the new anchor even if plaintext output fails." | "Receipt saved. Copy the new anchor to your trusted place now, even if the file below didn't open." | Everyday verbs (saved, copy); keeps the protective instruction. |
| 4 | `desktop/notes_contacts.py` | "Transcript mismatch. Stop enrollment; no trust changed." | "These codes don't match. Stop pairing here. Nothing was trusted." | Short, calm, reassuring about the state. |
| 5 | `desktop/vault.py` | "Passphrases did not match. Identity was not created." | "The two passphrases are different. Nothing was created. Try again." | No blame, a next step. |
| 6 | `crates/e2ee-cli` | "Restored the same local identity. This does not enroll a new device or invalidate retained copies." | "Restored your identity on this computer. It's the same identity, not a new device, and older copies you kept still work." | Turns two negatives into what the person needs to know. |
| 7 | `site/public/index.html` intro | "An open-source implementation effort for private messages, files, contacts, and eventually familiar applications. Its Rust core and local command-line workflows are in active development." | "Open-source tools that keep your messages, files and contacts readable only on your own devices. Today: a Rust core and a command-line tool. Apps come later." | Leads with the benefit; stage stated plainly. |
| 8 | `site/public/index.html` header | "E2EE EVERYWHERE" (all caps wordmark) | Logo lockup "End-to-End Everywhere Suite" (`logo/logo.svg`) | The generic acronym can't be owned; the full name and mark can. |
| 9 | `site/public/index.html` | "Build status isn't the same as security assurance." | "A passing build isn't a security guarantee." | Shorter and concrete; avoids "green" as shorthand for safe. |

---

## 5. Logo

### Concept
**The endpoint pair in a capsule.** Two solid Petrol discs (the endpoints) joined by a short Saffron path, held inside a rounded capsule ring. The capsule is the E2E Capsule: a portable container that carries ciphertext between endpoints. The endpoint pair is the exact geometry of E2EESA's mark; only the container changes. The Standard *bounds* a claim with brackets; the Suite *carries* data in a capsule. The rounded form also signals the Everyperson character: friendly, holdable, everyday.

### Construction (64-unit grid; see `logo/mark.svg`)
- **Capsule ring:** 8-unit stroke on a centreline rounded rectangle from (20, 16) to (44, 48) with end radius 16. Outer edge x 4–60, y 12–52; inner opening x 8–56, y 20–44. At 16px the ring edges fall on whole pixels (2px stroke).
- **Endpoints:** discs r = 7.5 at (22.5, 32) and (41.5, 32), Petrol. Identical to E2EESA.
- **Path:** 4-unit bar from x = 23 to 41, Saffron, drawn beneath the discs so only the 4-unit gap between them shows. The path is the only accent in the mark.
- **Lockup** (`logo/logo.svg`, 421 × 64 units): mark + "End-to-End Everywhere" in Ink and "Suite" in Petrol, Figtree Bold at 25 units, tracking −0.005em, kerned with HarfBuzz and converted to outlines (no font needed to render). Text starts at x = 78 (a 14-unit gap = the ring's outer-to-disc distance); baseline 40.75 so cap height centres on the mark.

### Clear space
Minimum clear space on every side = **12 units of the 64-unit mark** (the capsule's outer-edge-to-disc distance rounded up, about 19% of mark height). For a 64px-tall lockup: 12px.

### Minimum size
- **Mark:** 16px. Render-checked with Playwright (Chromium) at 16, 24, 32 and 128px on Linen and Night, in light and dark colour schemes; at 16px the ring, both endpoints and the gap read clearly.
- **Lockup:** 28px tall on screen (the wordmark is about 7px cap height there). Below 28px, use the mark alone with the name set in live text beside it.

### Colour versions
| Version | Use | File |
|---|---|---|
| Full colour, light | Default on Linen, Porcelain, white | `logo/logo.svg`, `logo/mark.svg` |
| Full colour, dark | Automatic via `prefers-color-scheme: dark` inside the SVGs: Lagoon ring, discs and "Suite", Saffron path, Oat wordmark | same files |
| Single colour | Print, embossing, one-colour merch, any background via `currentColor` | `logo/logo-mono.svg` |

Note: the automatic dark variant follows the *operating system* setting. On a page whose theme differs from the OS (a dark page on a light OS), inline the SVG with your own theme classes or use `logo-mono.svg` with `color` set.

**Graphic contrast (computed, WCAG 1.4.11 needs 3:1):** Petrol ring on Linen 6.02:1; Lagoon on Night 9.16:1; Saffron path against the Petrol discs it joins 3.51:1; Saffron on Night 9.55:1. Saffron against Linen is only 1.72:1, so the mark is designed to be recognised by its Petrol ring and endpoints; the Saffron path is a secondary detail and never carries meaning alone.

### Placement
Top-left in app headers, docs and the site; centred only on title slides, covers and the social avatar. Align the capsule's outer left edge with the text column, not the disc.

### Misuse (do / don't)
| Do | Don't |
|---|---|
| Use the supplied outlined SVGs | Retype the wordmark or set it in another font |
| Keep the path Saffron (or the mono colour) | Recolour the path green, or add a padlock, shield, key or tick |
| Keep the capsule rounded | Square the capsule (that is E2EESA's bracket language) |
| Keep both endpoints the same colour and size | Make one endpoint "the server" or a different colour |
| Use mono on photos with a quiet area | Place the colour mark on busy imagery |
| Keep proportions | Stretch, rotate, outline, add glow, gradient or drop shadow |
| Write "Built against E2EESA" as text | Combine the two marks into one badge or seal |

---

## 6. Colour

All values computed with a script (sRGB → HSL and OKLCH; WCAG 2.2 relative luminance). The script and its output were checked before publishing; values below are copied from that output.

### Palette
| Name | Role | HEX | RGB | HSL | OKLCH |
|---|---|---|---|---|---|
| Petrol | primary: mark, links, primary buttons, focus | `#11677A` | rgb(17, 103, 122) | hsl(191 76% 27%) | oklch(47.6% 0.080 217) |
| Petrol Deep | primary hover/pressed; AAA link text | `#0D5263` | rgb(13, 82, 99) | hsl(192 77% 22%) | oklch(40.7% 0.069 219) |
| Petrol Mist | primary tint: selected rows, info panels | `#E3F0F1` | rgb(227, 240, 241) | hsl(184 33% 92%) | oklch(94.6% 0.014 202) |
| Family Indigo | secondary: marketing headings, family references | `#1F2F5C` | rgb(31, 47, 92) | hsl(224 50% 24%) | oklch(31.7% 0.083 267) |
| Saffron | accent: mark path, highlights, accent fills with Ink text; never text on light | `#F2B441` | rgb(242, 180, 65) | hsl(39 87% 60%) | oklch(80.8% 0.145 79) |
| Saffron Mist | accent tint: "not yet protected" notices, pending chips | `#FCEFD2` | rgb(252, 239, 210) | hsl(41 88% 91%) | oklch(95.5% 0.040 87) |
| Linen | background | `#FBF6EF` | rgb(251, 246, 239) | hsl(35 60% 96%) | oklch(97.5% 0.011 77) |
| Porcelain | surface: cards, inputs, code | `#FFFFFF` | rgb(255, 255, 255) | hsl(0 0% 100%) | oklch(100% 0 none) |
| Ink | text | `#1C2333` | rgb(28, 35, 51) | hsl(222 29% 15%) | oklch(25.7% 0.032 266) |
| Slate | muted text, input borders | `#5A6070` | rgb(90, 96, 112) | hsl(224 11% 40%) | oklch(49.0% 0.027 269) |
| Seam | hairlines (decorative) | `#E4DCCD` | rgb(228, 220, 205) | hsl(39 30% 85%) | oklch(89.7% 0.022 83) |
| Terracotta | illustration and data only | `#C8643E` | rgb(200, 100, 62) | hsl(17 56% 51%) | oklch(61.5% 0.138 41) |

**Why these colours.** Petrol (a deep blue-green) sits between the category's claimed blues (Signal), greens (Element, Threema), purples (Proton) and reds (Tuta) (RESEARCH §3). It is calm like a glaze, not neon. Saffron adds warmth and the "everyday" note; Linen keeps the family's warm paper ground. Family Indigo ties the Suite to E2EESA.

### Proportions
**60 / 25 / 10 / 5:** Linen and Porcelain 60% · Ink text 25% · Petrol 10% (mark, links, primary buttons, focus) · Saffron and Family Indigo together 5% (the mark's path, one highlight per view, marketing headings). Saffron is a spice: if it covers more than a button and a rule on a screen, remove some.

### Semantic colours
Each must always come with a text label and an icon shape (never colour alone).

| Name | Meaning in the Suite | HEX | RGB | HSL | OKLCH | Icon |
|---|---|---|---|---|---|---|
| Verified | success; contact verified; signature and context match | `#2B6E45` | rgb(43, 110, 69) | hsl(143 44% 30%) | oklch(48.4% 0.095 154) | filled circle with tick |
| Caution | warning; imported but not verified; password-only mode; pre-alpha; not yet protected | `#8F4A00` | rgb(143, 74, 0) | hsl(31 100% 28%) | oklch(48.5% 0.117 57) | triangle |
| Blocked | danger; changed or revoked key; failed signature; refused (fails closed) | `#A61B29` | rgb(166, 27, 41) | hsl(354 72% 38%) | oklch(47.0% 0.172 23) | octagon with bar |
| Note | info; explanations, "what this does not protect" | `#2F5DA8` | rgb(47, 93, 168) | hsl(217 56% 42%) | oklch(48.6% 0.131 260) | circle with "i" shape |

The project-status chip ("Pre-alpha") is always **Caution** on Saffron Mist, never Verified.

### Light / dark
Light is the default: the brand is warm and domestic. Dark is a deep harbour night, not neon; Saffron stays the same in both.

| Token | Light | Dark |
|---|---|---|
| background | Linen `#FBF6EF` | Night `#0F1A22` |
| surface | Porcelain `#FFFFFF` | Night Surface `#172630` |
| text | Ink `#1C2333` | Oat `#F1ECE3` |
| text_muted | Slate `#5A6070` | Harbour Grey `#A7B4BC` |
| primary | Petrol `#11677A` | Lagoon `#7CC6D6` |
| secondary | Family Indigo `#1F2F5C` | Indigo Light `#A9B8E8` |
| accent | Saffron `#F2B441` | Saffron `#F2B441` |
| success / warning / danger / info | `#2B6E45` / `#8F4A00` / `#A61B29` / `#2F5DA8` | `#7FC49A` / `#E8A85C` / `#F08A8A` / `#8FB2F0` |
| rule | Seam `#E4DCCD` | Night Seam `#2A3C48` |

Dark values (HEX · RGB · HSL · OKLCH):

| Name | HEX | RGB | HSL | OKLCH |
|---|---|---|---|---|
| Night | `#0F1A22` | rgb(15, 26, 34) | hsl(205 39% 10%) | oklch(21.1% 0.022 241) |
| Night Surface | `#172630` | rgb(23, 38, 48) | hsl(204 35% 14%) | oklch(26.0% 0.028 238) |
| Oat | `#F1ECE3` | rgb(241, 236, 227) | hsl(39 33% 92%) | oklch(94.5% 0.013 82) |
| Harbour Grey | `#A7B4BC` | rgb(167, 180, 188) | hsl(203 14% 70%) | oklch(76.2% 0.019 235) |
| Lagoon | `#7CC6D6` | rgb(124, 198, 214) | hsl(191 52% 66%) | oklch(78.4% 0.077 213) |
| Indigo Light | `#A9B8E8` | rgb(169, 184, 232) | hsl(226 58% 79%) | oklch(78.8% 0.071 271) |
| Night Seam | `#2A3C48` | rgb(42, 60, 72) | hsl(204 26% 22%) | oklch(34.6% 0.031 238) |
| Verified Light | `#7FC49A` | rgb(127, 196, 154) | hsl(143 37% 63%) | oklch(76.3% 0.093 157) |
| Caution Light | `#E8A85C` | rgb(232, 168, 92) | hsl(33 75% 64%) | oklch(77.7% 0.120 69) |
| Blocked Light | `#F08A8A` | rgb(240, 138, 138) | hsl(0 77% 74%) | oklch(74.3% 0.125 20) |
| Note Light | `#8FB2F0` | rgb(143, 178, 240) | hsl(218 76% 75%) | oklch(76.1% 0.098 262) |

### Contrast (WCAG 2.2): every recommended pair
| Text | Background | Ratio | Grade |
|---|---|---|---|
| Ink `#1C2333` | Linen `#FBF6EF` | 14.60:1 | AAA |
| Ink `#1C2333` | Porcelain `#FFFFFF` | 15.70:1 | AAA |
| Ink `#1C2333` | Petrol Mist `#E3F0F1` | 13.46:1 | AAA |
| Ink `#1C2333` | Saffron Mist `#FCEFD2` | 13.77:1 | AAA |
| Ink `#1C2333` (accent button text) | Saffron `#F2B441` | 8.51:1 | AAA |
| Slate `#5A6070` | Linen `#FBF6EF` | 5.84:1 | AA |
| Slate `#5A6070` | Porcelain `#FFFFFF` | 6.28:1 | AA |
| Petrol `#11677A` (links) | Linen `#FBF6EF` | 6.02:1 | AA |
| Petrol `#11677A` | Porcelain `#FFFFFF` | 6.47:1 | AA |
| Petrol `#11677A` | Petrol Mist `#E3F0F1` | 5.55:1 | AA |
| Petrol Deep `#0D5263` | Linen `#FBF6EF` | 8.12:1 | AAA |
| Petrol Deep `#0D5263` | Porcelain `#FFFFFF` | 8.73:1 | AAA |
| Porcelain `#FFFFFF` (button text) | Petrol `#11677A` | 6.47:1 | AA |
| Porcelain `#FFFFFF` (button text, hover) | Petrol Deep `#0D5263` | 8.73:1 | AAA |
| Family Indigo `#1F2F5C` | Linen `#FBF6EF` | 12.06:1 | AAA |
| Family Indigo `#1F2F5C` | Porcelain `#FFFFFF` | 12.97:1 | AAA |
| Porcelain `#FFFFFF` | Family Indigo `#1F2F5C` | 12.97:1 | AAA |
| Saffron `#F2B441` | Family Indigo `#1F2F5C` | 7.03:1 | AAA |
| Verified `#2B6E45` | Linen `#FBF6EF` | 5.71:1 | AA |
| Verified `#2B6E45` | Porcelain `#FFFFFF` | 6.14:1 | AA |
| Caution `#8F4A00` | Linen `#FBF6EF` | 6.21:1 | AA |
| Caution `#8F4A00` | Porcelain `#FFFFFF` | 6.67:1 | AA |
| Caution `#8F4A00` | Saffron Mist `#FCEFD2` | 5.85:1 | AA |
| Blocked `#A61B29` | Linen `#FBF6EF` | 6.95:1 | AA |
| Blocked `#A61B29` | Porcelain `#FFFFFF` | 7.47:1 | AAA |
| Note `#2F5DA8` | Linen `#FBF6EF` | 6.01:1 | AA |
| Note `#2F5DA8` | Porcelain `#FFFFFF` | 6.46:1 | AA |
| Oat `#F1ECE3` | Night `#0F1A22` | 14.98:1 | AAA |
| Oat `#F1ECE3` | Night Surface `#172630` | 13.16:1 | AAA |
| Harbour Grey `#A7B4BC` | Night `#0F1A22` | 8.31:1 | AAA |
| Harbour Grey `#A7B4BC` | Night Surface `#172630` | 7.30:1 | AAA |
| Lagoon `#7CC6D6` | Night `#0F1A22` | 9.16:1 | AAA |
| Lagoon `#7CC6D6` | Night Surface `#172630` | 8.04:1 | AAA |
| Night `#0F1A22` (button text) | Lagoon `#7CC6D6` | 9.16:1 | AAA |
| Night `#0F1A22` (accent button text) | Saffron `#F2B441` | 9.55:1 | AAA |
| Saffron `#F2B441` | Night `#0F1A22` | 9.55:1 | AAA |
| Saffron `#F2B441` | Night Surface `#172630` | 8.39:1 | AAA |
| Indigo Light `#A9B8E8` | Night `#0F1A22` | 8.99:1 | AAA |
| Verified Light `#7FC49A` | Night `#0F1A22` | 8.62:1 | AAA |
| Verified Light `#7FC49A` | Night Surface `#172630` | 7.57:1 | AAA |
| Caution Light `#E8A85C` | Night `#0F1A22` | 8.55:1 | AAA |
| Caution Light `#E8A85C` | Night Surface `#172630` | 7.51:1 | AAA |
| Blocked Light `#F08A8A` | Night `#0F1A22` | 7.31:1 | AAA |
| Blocked Light `#F08A8A` | Night Surface `#172630` | 6.42:1 | AA |
| Note Light `#8FB2F0` | Night `#0F1A22` | 8.22:1 | AAA |
| Note Light `#8FB2F0` | Night Surface `#172630` | 7.22:1 | AAA |

**Not for text:** Saffron on Linen 1.72:1 and Terracotta on Linen 3.65:1 (graphics only); Seam on Linen 1.27:1 and Night Seam on Night 1.54:1 are decorative hairlines. A border that is the *only* boundary of a control (inputs, checkboxes) uses Slate (6.28:1 on Porcelain).

### Colour-vision notes
- The palette is a lightness ladder (Ink 26% → Petrol 48% → Saffron 81% → Linen 98% OKLCH L), so the UI survives greyscale.
- **Verified and Blocked have near-identical lightness** (48.4% vs 47.0%) and, under deuteranopia simulation (Machado 2009), differ by only ΔE ×100 = 4.4 in OKLab. They **must** be separated by icon shape and word ("Verified", "Blocked"), never colour.
- Data palette (§10) checked by the same simulation: minimum pairwise OKLab ΔE ×100 = 15.6 normal, 11.7 deuteranopia, 9.5 protanopia, 14.6 tritanopia. The weakest pair under protanopia is Petrol vs. Plum `#8C6BB1`: do not place them next to each other.
- Dark mode: Saffron and Lagoon have nearly equal luminance (1.04:1); never use them as an adjacent pair that must be told apart.

---

## 7. Typography

### Families and licences
| Role | Family | Weights | Licence | Source |
|---|---|---|---|---|
| Display / headings | **Figtree** | 600, 700 | SIL Open Font License 1.1 | Google Fonts; self-host via Fontsource `@fontsource/figtree` |
| Text / UI | **Source Sans 3** | 400, 600, 700 | SIL Open Font License 1.1 | Google Fonts; github.com/adobe-fonts/source-sans |
| Code, commands, fingerprints | **Source Code Pro** | 400, 600 | SIL Open Font License 1.1 | Google Fonts; github.com/adobe-fonts/source-code-pro |

### Why they fit
- **Figtree** is "a clean yet friendly geometric sans serif" for web and mobile apps ([Google Fonts](https://fonts.google.com/specimen/Figtree/about)). Its round bowls echo the capsule, and it reads as approachable product, not institution: the Everyperson's voice. It is the deliberate counterpart to E2EESA's Source Serif 4.
- **Source Sans 3** is shared with E2EESA: family DNA, long-form legibility, and good small-size UI rendering for the Tk desktop and docs.
- **Source Code Pro** (shared) distinguishes `0/O` and `1/l/I`; this matters for 64-character fingerprints and 140-character anchors that people read aloud to each other.
- All three are self-hostable. This matters because the Suite's site sets a strict Content Security Policy (`default-src 'none'; style-src 'self'`): fonts must be served from the same origin, not a third-party CDN, and the policy needs `font-src 'self'` added before any web font will load (today `font-src` falls back to `default-src 'none'`).

### Scale (base 17px; ratio about 1.25, rounded)
| Token | px | rem | Line height | Weight | Tracking | Family |
|---|---|---|---|---|---|---|
| display | 52 | 3.25 | 1.08 | 700 | −0.02em | Figtree |
| h1 | 38 | 2.375 | 1.15 | 700 | −0.015em | Figtree |
| h2 | 28 | 1.75 | 1.22 | 700 | −0.01em | Figtree |
| h3 | 21 | 1.3125 | 1.3 | 600 | −0.005em | Figtree |
| body-lg | 19 | 1.1875 | 1.55 | 400 | 0 | Source Sans 3 |
| body | 17 | 1.0625 | 1.6 | 400 | 0 | Source Sans 3 |
| small | 14 | 0.875 | 1.5 | 400 | 0.005em | Source Sans 3 |
| label | 13 | 0.8125 | 1.35 | 600 | 0.06em | Source Sans 3 |
| code | 15 | 0.9375 | 1.55 | 400 | 0 | Source Code Pro |

### Weights and tracking
- Figtree 700 for display to h2, 600 for h3. Never 800+: the Suite is friendly, not loud.
- Labels and chips in Source Sans 3 SemiBold, **sentence or title case with 0.06em tracking**. The current site's all-caps, 0.14em-tracked eyebrows read as "security tech"; use caps only for the single "PRE-ALPHA" status chip if space is tight.
- Fingerprints in Source Code Pro 600, grouped in fours with a thin space, e.g. `3F9A 0C21 …`.

### Responsive rules
- Below 640px: display 36px, h1 30px, h2 24px; body stays 17px.
- Reading width 64–72 characters (`max-width: 68ch`).
- Code blocks scroll horizontally; never wrap a fingerprint or anchor mid-group, and never shrink code below 14px.

### Fallbacks and language coverage
- Display: `'Figtree', ui-rounded, 'Segoe UI', -apple-system, Roboto, Arial, sans-serif`
- Text: `'Source Sans 3', 'Source Sans Pro', -apple-system, 'Segoe UI', Roboto, Arial, sans-serif`
- Mono: `'Source Code Pro', ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`
- Coverage: Figtree covers Latin (including extended Latin); Source Sans 3 adds Greek and Cyrillic. For Greek, Cyrillic or other scripts, set headings in Source Sans 3 Bold rather than mixing fallback glyphs into Figtree; for CJK, fall back to Noto Sans CJK (OFL).
- Tk desktop surfaces: use the installed system UI font if the brand fonts are not bundled; do not ship a font the app cannot load offline.

---

## 8. Layout and UI

### Grid
- Site and docs: 12-column grid, 24px gutters, max content width 1120px; reading column 68ch.
- App surfaces (future desktop/mobile): 8px baseline; single column on phones; two-pane (list + detail) at ≥ 900px.
- Margins: 16px mobile, 32px tablet, 48px desktop.

### Spacing
4-point base: **4, 8, 12, 16, 24, 32, 48, 64, 96**. Section spacing 64px (desktop) / 48px (mobile); card padding 24px; control padding 12 × 16px.

### Radius
**10px** on cards, inputs and buttons; **999px** (full pill) on status chips, echoing the capsule; 6px on code blocks. E2EESA uses 4px; the difference is deliberate (Standard square, Suite rounded).

### Elevation
Soft and warm, like objects on a desk. Two levels only:
- Raised (cards): `0 1px 2px rgba(28, 35, 51, 0.06), 0 4px 12px rgba(28, 35, 51, 0.06)`
- Overlay (menus, dialogs): `0 12px 32px rgba(28, 35, 51, 0.16)`
In dark mode, replace shadows with a 1px Night Seam border.

### Icons
2px stroke, round caps and joins, 24px grid, 2px corner radius, drawn in Ink or Petrol. Everyday objects: envelope, file, person, two people, device, arrow between two dots (delivery), eye-off (hidden plaintext), undo (restore). **No padlocks, shields, keys, keyholes or "secure" ticks.** "Verified" uses a tick inside a circle *next to a word*, never a tick on a lock.

### Components
- **Buttons:** primary = Petrol fill, Porcelain text, 10px radius, 44px min height; hover Petrol Deep. Secondary = 1.5px Petrol outline. Accent (rare, one per view, e.g. "Get the CLI") = Saffron fill with Ink text. Labels are verbs ("Create identity", "Compare fingerprint", "Seal file").
- **Status chips:** pill, icon + word + colour: `[▲ Pre-alpha]` Caution on Saffron Mist; `[✓ Verified]` Verified; `[▲ Not verified]` Caution; `[⬣ Blocked]` Blocked.
- **"Not yet protected" panel:** Saffron Mist background, 4px Saffron left rule, Ink text, heading "What this doesn't protect yet". Required next to every feature description that has a known limit (e.g. forward secrecy, replay protection, local plaintext files).
- **Fingerprint block:** Porcelain card, Source Code Pro 600 at 18px, groups of four in a 4 × 4 grid, a "Copy" button and the instruction "Compare all 64 characters with [name] by phone or in person."
- **Anchor block:** same treatment, labelled "Anchor (keep this somewhere separate)" with a one-line gloss: "This code lets the Suite notice if an older backup is restored."
- **Forms:** visible labels above fields; 1.5px Slate borders; 3px Petrol focus ring, 2px offset; passphrase fields never show strength as a coloured bar alone (add words).
- **Cards:** Porcelain on Linen, 24px padding, kicker label (e.g. "In source", "Not yet available") as a chip, not a caps eyebrow.
- **Data tables:** 1px Seam rows, no zebra, header in label style, numbers right-aligned with tabular figures.
- **Charts:** see §10.
- **Terminal output (CLI):** plain words first; optional colour mapped to semantic tokens (Verified, Caution, Blocked) only when stdout is a TTY and `NO_COLOR` is unset; never print plaintext or passphrases (matches `docs/cli.md`).

### Motion
Gentle and functional. Enter: 150–240ms, `cubic-bezier(0.2, 0.8, 0.2, 1)`; exit: 120ms ease-in. Use for disclosure, dialogs and the moment a contact changes from "Not verified" to "Verified" (a single 200ms fade of the chip, no confetti). No looping animation, no parallax, no "encrypting…" theatre with scrambling characters. `prefers-reduced-motion: reduce` removes transitions.

---

## 9. Imagery

### Direction
**Warm tactile 3D still life: glazed petrol ceramic, cream porcelain and saffron enamel on linen, morning window light.** Objects you could find on a maker's desk at home, arranged to show the Suite's idea: two endpoints, joined, carried in something well made. The pictures say "made with care for your everyday life", never "under attack".

### Subjects
Paired objects that belong together (two pebbles, two cups, two halves); glazed ceramics, porcelain, enamel and clay; small containers that carry something carefully (a lidded dish, a capsule-shaped tin); linen and pale oak. People appear only as hands at work, in diverse skin tones and ages, never as faces in "security" poses.

### Composition
One hero object, centred, three-quarter view; at least 35% negative space; level horizon; the cube sits on cloth so it reads as a sibling of E2EESA's cube on paper.

### Light and grade
Warm late-morning window light from the left; soft contact shadows; a slight inner glow in the glaze. Grade warm and airy: creams lifted, blacks soft (no crushed shadows), colours held to Petrol, Linen, Saffron, Terracotta and Family Indigo.

### Texture
Glossy glaze with gentle pooling at edges; smooth porcelain; enamel with a faint orange-peel; linen weave; open-grain oak. No chrome, no glass-and-neon, no holograms.

### Avoid
Padlocks, shields, green "secure" locks, keys and keyholes, vault doors and safes, hooded hackers, matrix rain, binary, glowing circuits, dark neon, phones or laptops showing fake chat screens, certification seals or "audited" badges, readable text, fake fingerprints.

### Image-generation art direction (prompt)
> Soft 3D studio still life: a rounded cube of glossy petrol-teal glazed ceramic (#11677A) with gently eased edges, sitting on warm linen cloth (#FBF6EF) on a pale oak desk. Two smooth cream porcelain pebbles rest in shallow hollows on its top face, joined by a short saffron-yellow enamel bar (#F2B441); a small terracotta clay dish (#C8643E) sits nearby. Contemporary home-workshop feel: tactile, friendly, handmade. Warm late-morning window light from the left, soft contact shadows, slight glow within the glaze. Three-quarter view, centred subject, airy negative space, gentle shallow depth of field. No text, letters, numbers, logos, screens, padlocks, keys, hooded figures, neon or circuit patterns.

(105 words. Family relation: E2EESA's prompt uses the same cube-on-surface composition, two endpoints joined by a bar and window light, but in indigo enamel, brass and cool north light.)

### Negative list
text, letters, numbers, watermark, logo, padlock, lock, shield, key, keyhole, vault door, safe, hooded figure, hacker, matrix code, binary, circuit board, neon, cyberpunk, hologram, screen, monitor, phone, laptop, chat bubbles, seal, badge, rosette, chrome, lens flare, dark background, faces.

---

## 10. Data visualisation

The Suite does not yet show user data. Charts appear in engineering material: CI and performance results (`docs/ci-performance.md`), roadmap and stage progress (`docs/roadmap.json`), and E2EESA status (implementation, testing and independent review recorded separately in `security/e2eesa-status.json`).

- **Categorical (in order):** `#11677A` Petrol · `#F2B441` Saffron · `#C8643E` Terracotta · `#1F2F5C` Family Indigo · `#7FA7C9` Harbour Blue · `#8C6BB1` Plum. Minimum ΔE ×100: 15.6 normal, 11.7 deuteranopia, 9.5 protanopia, 14.6 tritanopia. Keep Petrol and Plum apart.
- **Sequential (Petrol ramp):** `#E3F0F1` → `#A9D0D7` → `#6FA9B5` → `#3A8494` → `#11677A` → `#0B4553` (OKLCH L 94.6% → 36.2%, monotonic).
- **Status:** use semantic colours *with* icons and words: done ✓ Verified, in progress ▲ Caution, failed ⬣ Blocked, not started = Slate outline with "—". **Independent review is always shown as its own row** and stays "Pending" (Caution) until real attestations exist; never merge it into an overall "complete" percentage.
- **Rules:** direct labels over legends; Source Sans 3 tabular figures; axes and gridlines 1px Seam; no 3D charts, no gauges or "security scores"; every chart has a one-sentence text summary and a link to the source file.

---

## 11. Applications

| Application | Spec |
|---|---|
| **Site header** | 64px tall, Linen background, 1px Seam bottom border. Lockup at 32px tall left; right: "Pre-alpha" chip (Caution on Saffron Mist) and a "Source ↗" link in Petrol. Replaces the current "E2EE EVERYWHERE" caps wordmark. |
| **App header (Tk desktop prototypes, future apps)** | 48px, Porcelain, mark at 24px + window title "End-to-End Everywhere Suite · File vault" in Source Sans 3 SemiBold; "Pre-alpha" chip right. Keep "(pre-alpha)" in the OS window title, as the current code does. |
| **Landing hero** | Linen. Chip "Pre-alpha · open source" above the headline. Display headline in Figtree 700: "Encryption belongs at the endpoints." Subline body-lg: "Private by design. Honest about the rest." Intro (from §4 rewrite 7). Buttons: primary "Read the CLI guide", secondary "Explore the source". Right column: the still life (§9). Directly below the buttons: the "What this doesn't protect yet" panel, not a footnote. |
| **Social avatar** | Mark only on Linen, centred in a circle crop at 72% of diameter. |
| **Social banner (1500 × 500)** | Linen; lockup left at 96px tall; right half: the still life; no text in the image (tagline goes in the bio). |
| **OG / share card (1200 × 630)** | Linen; 64px margins; mark top-left at 64px; page title in Figtree 700 at 60px, Ink, max 3 lines; chip "Pre-alpha" in Caution on Saffron Mist; footer "End-to-End Everywhere Suite · github.com/Galinsky-Labs" in Slate 22px; 8px Saffron rule along the bottom 25% of the width only. |
| **GitHub social preview (1280 × 640)** | Same as OG card with the 10-word pitch as the title. |
| **Favicon / app icon** | `mark.svg` at 16/32px; 180px Apple touch icon and 512px PWA icon: mark on a Linen rounded square with 14% padding. |
| **Email header** | 600px wide, Linen band 72px tall, lockup at 32px left, 1px Seam beneath; plain-text alternative always included. |
| **Slides (title)** | 16:9 Linen; chip top-left; title Figtree 700 at 60pt; mark bottom-right at 48px; a 6px Saffron rule, 96px long, above the title. Content slides: Source Sans 3 28pt, one idea per slide; every capability slide carries a "Not yet" line. |
| **CLI** | `e2ee --help` and messages follow §4: plain sentences, one action each; optional colour via semantic tokens only on TTY; `NO_COLOR` honoured. Fingerprints printed in groups of four. |
| **ASCII-armored deliveries** | Keep the existing frame exactly (`-----BEGIN E2E DELIVERY-----`). In docs, show armor in a Porcelain code block captioned "This is ciphertext. It's safe to paste into an email body as long as the whole block stays intact." |
| **Fingerprint comparison card (printable)** | A6 card, Linen, mark top-left, "Compare these 64 characters with [name]" and a 4 × 4 grid in Source Code Pro 600 at 14pt; reverse: "Only choose Verify after every group matches." |
| **README badge** | Text, not a seal: "Pre-alpha · built against E2EESA · not audited" in the chip style. |
| **Talk / meetup sticker** | 2-inch die-cut capsule shape, Petrol ring on Linen with Saffron path; no text. |

---

## 12. Accessibility and inclusion

- **Target:** WCAG 2.2 AA everywhere; AAA for body text (Ink on Linen 14.60:1). Muted Slate (5.84:1) is for secondary text only.
- **Plain language:** UI and site copy at about grade 7–8; every security term (endpoint, ciphertext, fingerprint, anchor, Capsule) glossed at first use per page.
- **Focus:** 3px Petrol (light) / Lagoon (dark) outline, 2px offset, on every interactive element; never removed. The current site's `:focus-visible` outline pattern stays.
- **Targets:** 44 × 44px for touch; at least 24 × 24px with spacing for dense controls (WCAG 2.5.8).
- **Status:** never colour alone; icon + word ("Verified", "Not verified", "Blocked").
- **Terminal:** meaning never depends on colour; respect `NO_COLOR`; prompts work with screen readers (no spinners that redraw lines without a final text status).
- **Fingerprint comparison:** offer reading aloud in groups of four and a copyable form; never rely on colour-coded "match" bars alone.
- **Motion:** honour `prefers-reduced-motion`; no flashing.
- **Media:** captions on any video; text equivalents for diagrams; still-life images get empty `alt=""` when decorative.
- **Inclusive language:** "allowlist/denylist"; "the sender", "the recipient" rather than gendered pronouns; adversaries described by capability, never by nationality or group. Personas use varied names and contexts.
- **Imagery:** object still lifes by default; hands, when used, show varied skin tones, ages and abilities.

---

## 13. Governance

- **Owner:** Galinsky Labs. Brand decisions for the Suite are made by the Suite's maintainers, coordinated with the E2EESA maintainers for shared family DNA (endpoint-pair geometry and 8-unit stroke, Family Indigo, Source Sans 3 / Source Code Pro, naming, the "built against E2EESA" wording).
- **Requesting changes:** open a pull request that edits `brand/` with a one-paragraph rationale tied to `RESEARCH.md`. Changes to shared DNA need approval in both repositories.
- **Versioning:** this book is v1.0 (`brand.json` `version`). Patch (1.0.x) for corrections; minor (1.x) for new applications or tokens; major (2.0) for logo or palette changes. Product status copy ("Pre-alpha") changes only when `docs/release-gates.md` says the stage has changed.
- **File locations:** `brand/BRAND_BOOK.md` (source of truth), `brand/brand.json` (tokens, validated against the Brand Forge schema), `brand/logo/` (SVG masters with outlined text: `logo.svg`, `mark.svg`, `logo-mono.svg`), `brand/RESEARCH.md`.
- **Validation:** `npx -y ajv-cli validate --spec=draft2020 -s <brand-forge>/schema/brand.schema.json -d brand/brand.json`.
- **Open items for maintainers** (not changed by this brand work, which touched only `brand/`):
  1. `README.md`, `SECURITY.md` and `site/public/index.html` (and CI config, `security/` records and several docs) still link to an older, non-Galinsky-Labs GitHub owner. Update them to `github.com/Galinsky-Labs/End-To-End-Everywhere-Suite` and the Galinsky-Labs E2EESA repository.
  2. The public site (`site/public/`) uses a dark navy and mint palette with system fonts and an all-caps "E2EE EVERYWHERE" wordmark. Migrating it to this book's tokens, self-hosted fonts (which needs `font-src 'self'` added to its Content Security Policy) and the lockup is a separate, reviewed change.
  3. Name casing varies ("End-To-End" in the repo); adopt "End-to-End Everywhere Suite" in new copy.
  4. A formal trademark clearance search (USPTO and EUIPO) has not been done; "Everywhere" is crowded in encryption marks (RESEARCH §4).
