# End-to-End Everywhere Suite — Brand research

Research behind [`BRAND_BOOK.md`](BRAND_BOOK.md) and [`brand.json`](brand.json). Compiled 28 November 2026 to the [Brand Forge Standard](https://github.com/Galinsky-Labs/Brand-Forge/blob/main/STANDARD.md). Web sources were found with web search. Several brand pages could not be opened directly from the research environment, so where a value comes from a search summary or a third-party aggregator rather than the company's own guidelines, it is labelled "third-party" or "not confirmed".

The Suite has one sibling brand, **E2EESA**, the End-to-End Everywhere Security Architecture Standard. Its research lives in [that repository's `brand/RESEARCH.md`](https://github.com/Galinsky-Labs/End-To-End-Everywhere-Security-Architecture-Standard/blob/main/brand/RESEARCH.md). It covers the padlock and stock-imagery evidence in depth; this document cites the same sources where they apply and adds the product-side research.

---

## 1. Product truth (from the repository)

**What it is.** "The implementation layer for making end-to-end encryption usable by individuals, organizations, IT teams, and application developers" (`README.md`). It is deliberately separate from E2EESA: "E2EESA defines security properties, profiles, and conformance rules; this repository implements products and reusable components against those profiles."

**Design principles, quoted from `README.md`:**
- "Endpoints decrypt; services coordinate, store, and transport ciphertext."
- "One cryptographic core, many user experiences."
- "Secure defaults with explicit downgrade behavior."
- "No green-lock overclaims: metadata and trust limitations remain visible."
- "Portable encrypted envelopes: applications can carry protected data without understanding its plaintext."
- "Usable by everyone: desktop, mobile, browser, CLI, SDK, and enterprise administration are first-class surfaces."

**What actually exists today** (counted from the checkout, 28 November 2026):

| Item | Fact | Source |
|---|---|---|
| Stage | "Pre-alpha. Interfaces and cryptographic profiles are not yet stable." | `README.md` |
| Code | Rust workspace of 15 crates (`e2ee-core`, `e2ee-capsule`, `e2ee-client`, `e2ee-cli`, `e2ee-sdk`, `e2ee-keystore`, `e2ee-recovery`, `e2ee-relay-server`, and others); Apache-2.0 | `crates/`, `Cargo.toml` |
| Encryption | Text and chunked-file encryption, authenticated multi-recipient envelopes ("E2E Capsules"), optional signer verification, portable signed or unsigned deliveries | `README.md`, `docs/multi-recipient-capsules.md` |
| Local state | Explicit software-vault fallback with password-based unlock; encrypted endpoint key persistence; private durable file adapter (Unix) | `docs/software-vault.md`, `docs/private-state-storage.md` |
| Trust | Encrypted contact book that blocks unverified, changed and revoked contacts and needs explicit fingerprint re-verification; two-sided device pairing receipts | `docs/contact-lifecycle.md`, `docs/device-pairing-revocation.md` |
| Recovery | Receive-once receipts committed before plaintext is returned; local encrypted backup and restore under an independent "anchor" | `docs/receive-once.md`, `docs/local-backup-recovery.md` |
| Surfaces | Local CLI binary `e2ee` (binary, ASCII-armored and small `e2ed:v1:` URI deliveries); Rust application SDK preview; optional Tk desktop file-vault and notes/contacts prototypes; experimental volatile relay queue | `docs/cli.md`, `docs/application-sdk.md`, `desktop/`, `docs/relay-queue-prototype.md` |
| Design docs | 43 Markdown documents in `docs/` including a threat model and release gates | `docs/` |
| Public site | Static, dark navy (`#0b1421`) with mint accent (`#8cf0cf`), system fonts; headline "Encryption belongs at *the endpoints.*"; status chip "PRE-ALPHA"; "A developer-ready foundation, not yet a consumer product" | `site/public/index.html`, `styles.css` |

**Stated limits (must travel with the brand).** From `SECURITY.md`: "Pre-alpha engineering project. No production security support promise… Do not use it to protect sensitive personal, medical, legal, or business communications." The signed Capsule workflow has "no forward-secret sessions, post-compromise recovery, or replay protection"; password-only archives "lack an independent rollback floor"; "A healthy CI or live documentation website does not attest that secure messaging infrastructure is deployed." Desktop/mobile apps, online relay services, sync and forward-secret messaging are "future work" (`site/public/index.html`). The E2EESA inventory "has not been reviewed for completeness and it is not an E2EESA 0.2 conformance assessment" (`README.md`).

**Single strongest benefit.** Plaintext stays on the endpoint, and the product says so precisely, including what is not yet covered. The site's own headline, "Encryption belongs at the endpoints", already states the architecture in five words, and the README's "No green-lock overclaims" is a rare, ownable stance in this category.

**Brand implication.** The brand may be warm and confident about *architecture, openness and honesty*. It may not imply an app, a hosted service, users, audits, certification or production readiness.

### Known repository inconsistency (noted, not fixed)
The repository now lives at `github.com/Galinsky-Labs/End-To-End-Everywhere-Suite`, but `README.md` (1 link), `SECURITY.md` (1 link) and `site/public/index.html` (4 links: "Explore the source", "See current build results", the architecture standard and the CLI instructions) still point to an older, non-Galinsky-Labs GitHub owner. The same old owner also appears in CI configuration, `security/` records, `.e2eesa/`, `.exechub/` and several docs. This brand work changed only `brand/`; updating these links is a separate maintainer change (see BRAND_BOOK §13).

---

## 2. Audiences, with evidence

The README names the eventual audience as "individuals, organizations, IT teams, and application developers". The *current* product (pre-alpha Rust code and a CLI) only serves the technical end of that list, so the brand addresses today's audience first and leaves room to grow.

### Primary (now): application developers
They want encryption in their product without becoming cryptographers. The SDK preview "owns archive transactions" and the architecture forbids apps from choosing primitives directly ("Application layers may not bypass the core runtime", `docs/architecture.md`).
- Rust is the language they meet here; it was the most admired language in Stack Overflow's 2024 survey of more than 65,000 developers, at 83%, for the second year running ([Stack Overflow blog, 2024 results](https://stackoverflow.blog/2024/07/24/developers-want-more-more-more-the-2024-results-from-stack-overflow-s-annual-developer-survey); [InfoWorld](https://www.infoworld.com/article/3699788/rust-most-admired-language-stack-overflow-survey-says.html)).
- The tools they already trust are small and explicit: `age` describes itself as "a simple, modern and secure file encryption tool, format, and Go library" with "small explicit keys, no config options, and UNIX-style composability" ([age README](https://github.com/FiloSottile/age)). That is the bar for developer-facing tone: short, exact, no theatre.
- **Values:** clear APIs, safe defaults, honest docs. **Fears:** footguns, silent downgrade, unmaintained crypto. **Context:** terminal and editor, docs in a browser tab, `cargo` output.

### Secondary (now): contributors and security reviewers
The repository invites scrutiny: a public threat model, release gates and an E2EESA binding. `AGENTS.md` records that independent human review is "deferred follow-up work" and must be kept "honestly pending".
- **Values:** traceability from claim to code; limits stated up front. **Fears:** marketing that outruns the code. **Context:** reading `docs/threat-model.md` beside the source.

### Tertiary (now): technically curious individuals
People who will build the CLI and exchange signed notes or files with a friend, by email (`--armor`) or a QR-friendly URI (`--uri`).
- Decades of usable-security research show why the brand must be gentle with them: in Whitten and Tygar's study, most participants could not sign and encrypt a message with PGP 5.0 within 90 minutes ([USENIX Security 1999](https://www.usenix.org/conference/8th-usenix-security-symposium/why-johnny-cant-encrypt-usability-evaluation-pgp-50)); a later study found modern PGP webmail tooling still largely unusable ([Ruoti et al., "Why Johnny Still, Still Can't Encrypt"](https://arxiv.org/pdf/1510.08555v1)). The Suite's fingerprint-comparison step is exactly where people fail, so copy must say *what to compare, with whom, and how*.
- **Values:** privacy without a lecture. **Fears:** getting it wrong and not knowing. **Context:** laptop at home, a phone call to compare fingerprints.

### Future (not yet served): everyday people, IT teams, organizations
Named in the README and roadmap but not built. Evidence of the need: Pew found 67% of Americans say they understand little or nothing about what companies do with their data ([Pew Research Center, 2023](https://www.pewresearch.org/internet/2023/10/18/how-americans-view-data-privacy/)). The brand's Everyperson warmth is chosen so it can scale to them later without a rebrand; the book does not market to them now.

### Accessibility and context notes
- Terminal output is a primary surface: meaning must never depend on ANSI colour; respect `NO_COLOR` ([no-color.org](https://no-color.org/)).
- Long hex fingerprints and 140-character anchors must be set in a monospace that distinguishes `0/O`, `1/l/I` and grouped for reading aloud.
- Colour-vision deficiency affects up to about 8% of men and 0.5% of women of Northern European descent ([NCBI review, 2025](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12385717/)); "verified / blocked" must never rely on green vs. red.

---

## 3. Category and competitors

| Product | What it is | Palette (as found) | Typography (as found) | Tone and positioning | Lesson for the Suite |
|---|---|---|---|---|---|
| **Signal** | Nonprofit E2EE messenger | Blue `#3A76F0` on white (third-party: [brand-atoms](https://brand-atoms.pages.dev/palettes/signal), [logos-world](https://logos-world.net/signal-logo/)); official assets at [signal.org/brand](https://signal.org/brand) | Inter (third-party, not confirmed) | "Speak Freely"; "Say 'hello' to privacy" ([signal.org](https://signal.org/); [trademarks](https://signal.org/brand/trademarks/)) | Warm, human, short. The benchmark for approachable. Blue is taken. |
| **Proton** | Encrypted mail, drive, VPN, calendar suite | Signature purple, refreshed "bolder" for light and dark; each product fades to its own accent ([Proton, "new visual universe"](https://proton.me/blog/new-visual-universe)) | ABC Arizona Sans / Flare (same source) | Privacy as a mass-market lifestyle; product names "Proton Mail" etc. | A *suite* can share one mark system across products. Purple is taken. |
| **Tresorit** | E2EE file sharing for business, Swiss Post majority-owned since 2021 | Not confirmed | Not confirmed | "Swiss secure cloud", "zero knowledge", "compliance by design" ([tresorit.com](https://tresorit.com/); [Wikipedia](https://Www.Wikipedia.org/wiki/Tresorit)); its own terms note some names are not E2EE ([terms](https://tresorit.com/terms-of-use)) | Enterprise, jurisdiction-led. Even premium vendors carry fine-print limits; the Suite puts them in the headline. |
| **Element / Matrix** | Open federated protocol and client | Green `#0DBD8B` "Niagara" (third-party: [Brandfetch](https://brandfetch.com/riot.im)); Matrix assets at [matrix.org/branding](https://matrix.org/branding) | Not confirmed | Open standard + product, sovereignty ([Element trademark policy](https://element.io/legal/trademark-policy)) | Closest structural analogue (protocol + implementation). Green-as-secure is the cliché to avoid. |
| **age** | Small file-encryption tool and format | Text-led; logo is a wireframe of St Peter's dome ([README](https://raw.githubusercontent.com/FiloSottile/age/main/README.md)) | Plain README | "Simple, modern and secure"; "small explicit keys" ([GitHub](https://github.com/FiloSottile/age)) | Developer trust comes from smallness and explicitness. Copy the restraint. |
| **Keybase** | Identity, E2EE chat and files; acquired by Zoom, May 2020 | Not confirmed | Not confirmed | Identity proofs, developer-friendly; future set by acquirer ([Zoom release](https://investors.zoom.us/news-releases/news-release-details/zoom-acquires-keybase-and-announces-goal-developing-most-broadly); [TechCrunch](https://techcrunch.com/2020/05/07/zoom-acquires-keybase-to-get-end-to-end-encryption-expertise/)) | An acquisition can change a product's direction overnight. Open source and plain status notes are part of the trust offer. |
| **Tuta** (formerly Tutanota) | Encrypted email, rebranded Nov 2023 | Red heritage (third-party, older identity: [1000logos](https://1000logos.net/tutanota-logo/amp/)) | Not confirmed | "Turn ON Privacy"; logo is a light switch ([Tuta new logo](https://tuta.com/blog/new-logo-announcement); [rebrand](https://tuta.com/blog/tuta-rebrand-turn-on-privacy)) | A friendly, everyday metaphor beats a padlock. Red is taken. |
| **Threema** | Swiss messenger, no phone number needed | Green (not confirmed in sources) | Not confirmed | Anonymous IDs, "100% Swiss made" ([Wikipedia](https://en.wikipedia.org/wiki/Threema); [Mozilla Privacy Not Included](https://foundation.mozilla.org/privacynotincluded/threema/)) | Jurisdiction and anonymity claims; Mozilla still cautions that anonymity is hard. Candour reads as credibility. |
| **Cryptomator** | Open-source client-side encryption for cloud folders | Not confirmed | Not confirmed | Encrypt on your device before upload; no account ([Help Net Security](https://www.helpnetsecurity.com/2024/08/28/cryptomator-open-source-cloud-storage-encryption/)) | The closest *job* match ("encrypt here, store anywhere"). Shows that "your device" framing works. |

**Patterns.** Blues (Signal), purples (Proton), greens (Element, Threema) and reds (Tuta) are all claimed. Positioning splits into *jurisdiction* (Swiss, European), *mass-market lifestyle* (Proton, Signal) and *developer minimalism* (age). Almost all lean on "secure", "private" or "zero knowledge" as adjectives.

**Category clichés to avoid.** Padlocks and green locks: Google research found 89% of surveyed users had misconceptions about the browser padlock ([Google Research](https://research.google/pubs/it-builds-trust-with-the-customers-exploring-user-perceptions-of-the-padlock-icon-in-browser-ui/)); the Suite's own README rejects "green-lock overclaims". Hooded hackers, matrix code and glowing circuits: the Hewlett Foundation funded an open challenge because such images mislead ([Hewlett Foundation](https://hewlett.org/?p=11406751); [OpenIDEO Cybersecurity Visuals](https://www.openideo.com/challenge-briefs/cybersecurity-visuals)). Dark neon: the current Suite site is navy with mint, which reads as generic "security tech" and is exactly the look the brief asks to move away from.

**Ownable gap.** *Warm, everyday and candid.* A petrol-teal and saffron palette on linen sits between the claimed blues, greens and purples; ceramic-and-linen imagery says "made by hand for your home", not "under attack"; and a voice that puts the limitation in the headline is something no competitor in the scan does.

---

## 4. Name, trademark and cultural checks

| Check | Finding | Action |
|---|---|---|
| **"End-to-End Everywhere"** exact phrase | Web search returned only generic E2EE material, with no product using the phrase ([search results incl. IBM, Wikipedia, IETF draft](https://datatracker.ietf.org/doc/draft-knodel-e2ee-definition/00/)). | Low web collision risk. |
| **Nearby marks** | Justia lists registered marks ENCRYPTION EVERYWHERE ([record](https://trademarks.justia.com/871/65/encryption-87165485.html)) and YOUR DATA. SECURED. EVERYWHERE. ([record](https://trademarks.justia.com/865/97/your-data-secured-86597200.html)), and an application for EVERYWHERE SECURITY ([record](https://trademarks.justia.com/978/25/everywhere-97825650.html)). "Suite" is commonly disclaimed (e.g. WORKSECURE SUITE, [record](https://trademarks.justia.com/901/20/worksecure-90120990.html)). No "End-to-End Everywhere" or "Everywhere Suite" record found. | "Everywhere" in encryption marks is crowded. Always use the full name, never "Encryption Everywhere" or "Everywhere Security" as shorthand. **A formal USPTO/EUIPO clearance search was not performed**; do one before any filing. |
| **EFF "HTTPS Everywhere"** | The "… Everywhere" pattern recalls EFF's extension, sunset in January 2023 ([EFF](https://www.eff.org/deeplinks/2021/09/https-actually-everywhere); [Wikipedia](https://en.wikipedia.org/wiki/HTTPS_Everywhere)). | A positive association; never use EFF marks or imply affiliation. |
| **Short forms** | "E2EE" is a generic term (end-to-end encryption) and cannot be owned; the CLI binary is `e2ee`, crates are `e2ee-*`. | Use "the Suite" as the short form in prose; reserve `e2ee` for the command and crate names. Never call the product "E2EE". |
| **Casing** | The repository writes "End-To-End"; E2EESA's book adopted "End-to-End Everywhere". | Use "End-to-End Everywhere Suite" in new copy. |
| **"Capsule"** | Generic English word; also used widely in pharma and travel. No security-product conflict found in this scan. | Use as a descriptive feature noun ("E2E Capsule", "Capsule"), not as a separate product name. |
| **Other languages** | "Suite" is French for "continuation/series", positive. No negative meanings found for "Everywhere" or "Capsule" translations. | None. |
| **Colour connotations** | Teal/petrol: calm, clean, trustworthy in Western markets; saffron: warmth, and in South Asia a sacred and sometimes political colour ([Wikipedia: colour symbolism](https://en.wikipedia.org/wiki/Color_symbolism)). | Use saffron as a small accent, never as a large field behind political or religious content. |
| **Sector rules** | No medical or financial claims. The binding rule is truthfulness: no claims of security, audit or certification beyond evidence (US FTC has acted against overstated security claims, e.g. its November 2020 settlement with Zoom over "end-to-end, 256-bit encryption" claims, [Federal Register](https://www.federalregister.gov/documents/2020/11/13/2020-25130/zoom-video-communications-inc-analysis-to-aid-public-comment); [TechCrunch](https://techcrunch.com/2020/11/09/zoom-ftc-deceptive-security-claims/)). Accessibility: WCAG 2.2 AA. | Built into voice rules and governance. |

---

## 5. Why ceramics, linen and saffron

The art direction (decided by the earlier session and kept here) swaps the Standard's archival brass-and-indigo still life for a home-workshop version of the same composition: a petrol glazed cube, two cream porcelain pebbles joined by a saffron enamel bar, on linen. The reasons, tied to the research:
- **Everyperson, not specialist.** The scan shows the category defaulting to tech-dark or corporate-blue. Glaze, porcelain and linen are everyday materials found in a kitchen, not a data centre.
- **Two endpoints, one carrier.** The two pebbles are the endpoints; the bar is the path; the cube is the Capsule. Same symbol as the logo, made tangible.
- **Family resemblance.** Same cube-on-cloth composition, same two-endpoints motif and same window light as E2EESA's prompt, so the two cube artworks in the Galinsky Labs portfolio read as siblings.

---

## 6. Strategic insight

Every encrypted product says "private"; almost none says what is *not* yet protected, and the people the Suite serves today (developers, contributors, curious technical individuals) have learned to distrust the difference. The Suite's architecture already has a five-word truth, **"Encryption belongs at the endpoints"**, and its README already refuses green-lock overclaims. So the brand should feel like a well-made everyday object, not a vault: warm petrol glaze on linen, a friendly rounded display face, and a voice that puts each limitation in the same sentence as the feature it limits. It is family to E2EESA (the Standard draws the boundary; the Suite carries the Capsule) but speaks to people, not committees. **Private by design. Honest about the rest.**

---

## Sources

- Repository: `README.md`, `SECURITY.md`, `AGENTS.md`, `Cargo.toml`, `docs/architecture.md`, `docs/threat-model.md`, `docs/cli.md`, `docs/application-sdk.md`, `docs/DEVELOPMENT_PLAN.md`, `docs/release-gates.md`, `site/public/index.html`, `site/public/styles.css`, `site/public/status.json`, `crates/e2ee-cli/src/*.rs`, `desktop/*.py`.
- Sibling brand: E2EESA `brand/BRAND_BOOK.md`, `brand/RESEARCH.md`, `brand.json`.
- Signal: https://signal.org/ · https://signal.org/brand · https://signal.org/brand/trademarks/ · https://brand-atoms.pages.dev/palettes/signal · https://logos-world.net/signal-logo/
- Proton: https://proton.me/blog/new-visual-universe
- Tresorit: https://tresorit.com/ · https://Www.Wikipedia.org/wiki/Tresorit · https://tresorit.com/terms-of-use
- Element / Matrix: https://brandfetch.com/riot.im · https://matrix.org/branding · https://element.io/legal/trademark-policy
- age: https://github.com/FiloSottile/age · https://raw.githubusercontent.com/FiloSottile/age/main/README.md
- Keybase: https://investors.zoom.us/news-releases/news-release-details/zoom-acquires-keybase-and-announces-goal-developing-most-broadly · https://techcrunch.com/2020/05/07/zoom-acquires-keybase-to-get-end-to-end-encryption-expertise/
- Tuta: https://tuta.com/blog/new-logo-announcement · https://tuta.com/blog/tuta-rebrand-turn-on-privacy · https://1000logos.net/tutanota-logo/amp/
- Threema: https://en.wikipedia.org/wiki/Threema · https://foundation.mozilla.org/privacynotincluded/threema/
- Cryptomator: https://www.helpnetsecurity.com/2024/08/28/cryptomator-open-source-cloud-storage-encryption/
- Usable security: https://www.usenix.org/conference/8th-usenix-security-symposium/why-johnny-cant-encrypt-usability-evaluation-pgp-50 · https://arxiv.org/pdf/1510.08555v1
- Developers: https://stackoverflow.blog/2024/07/24/developers-want-more-more-more-the-2024-results-from-stack-overflow-s-annual-developer-survey · https://www.infoworld.com/article/3699788/rust-most-admired-language-stack-overflow-survey-says.html
- Public attitudes: https://www.pewresearch.org/internet/2023/10/18/how-americans-view-data-privacy/
- Padlock and imagery: https://research.google/pubs/it-builds-trust-with-the-customers-exploring-user-perceptions-of-the-padlock-icon-in-browser-ui/ · https://hewlett.org/?p=11406751 · https://www.openideo.com/challenge-briefs/cybersecurity-visuals
- E2EE definition: https://datatracker.ietf.org/doc/draft-knodel-e2ee-definition/00/
- Trademarks: https://trademarks.justia.com/871/65/encryption-87165485.html · https://trademarks.justia.com/865/97/your-data-secured-86597200.html · https://trademarks.justia.com/978/25/everywhere-97825650.html · https://trademarks.justia.com/901/20/worksecure-90120990.html
- HTTPS Everywhere: https://www.eff.org/deeplinks/2021/09/https-actually-everywhere · https://en.wikipedia.org/wiki/HTTPS_Everywhere
- FTC and Zoom E2EE claims: https://www.federalregister.gov/documents/2020/11/13/2020-25130/zoom-video-communications-inc-analysis-to-aid-public-comment · https://techcrunch.com/2020/11/09/zoom-ftc-deceptive-security-claims/
- Accessibility: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12385717/ · https://no-color.org/
- Colour symbolism: https://en.wikipedia.org/wiki/Color_symbolism
- Fonts: Figtree https://fonts.google.com/specimen/Figtree/about · https://fontsource.org/fonts/figtree/about · Source Sans 3 / Source Code Pro (Adobe, OFL) https://github.com/adobe-fonts/source-sans · https://github.com/adobe-fonts/source-code-pro · OFL https://openfontlicense.org/
