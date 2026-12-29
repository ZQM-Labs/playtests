<!-- markdownlint-disable MD033 MD012 -->

# Playtests — ZQM Labs

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Labs — Z's Quests & Mischief</strong><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">GitHub</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

The **ZQM Labs game playtesting protocol and results archive** documents how location-based scavenger hunts are evaluated before release. It provides repeatable test procedures and session reports with direct identifiers removed or generalized, covering play flow, puzzles, device behavior, event operations, and observed failures. Context and quotations can still be identifying in combination; review consent and residual disclosure risk before publication. Use the records as version-specific evidence, not as a guarantee that every venue, device, language, or future release has been tested.

## Repository role and status

**Status:** Active, public. Playtest protocol and results record for ZQM Labs games.

**What this repository is:** The standard playtest protocol (`protocols/`) and the anonymized, per-session results reports (`results/`) for ZQM Labs kits.

**What it contributes:** This is the estate's release-evidence record: the quest-player and quest-packs release contracts require dated playtest evidence for the exact versions under review, and those records live here. Organizer field failures from organizer-toolkit runs are also recorded here.

## Contents

| Path | What it is |
|---|---|
| [`protocols/playtest-protocol.md`](protocols/playtest-protocol.md) | The standard playtest: roles, run-of-show, timing sheet, what to observe. |
| [`results/`](results/) | Session reports with direct identifiers removed or generalized; assess residual disclosure risk before sharing. |
| [`protocols/daily-geo-mystery.md`](protocols/daily-geo-mystery.md) | Separate acceptance protocol for the experimental single-clue browser game; not the Wisp route test. |
| [`results/_daily-geo-mystery-template.md`](results/_daily-geo-mystery-template.md) | Blank test evidence form; **no executed session is implied**. |

## Why public

A game you've only played yourself is a draft. Publishing our playtest
discipline — and its honest results — is how organizers trust that a ZQM kit
works on event night. We print the warts too.

## Contributing results

Ran a ZQM kit? Copy [`results/_template.md`](results/_template.md), fill it
in,
and send it to <zqmcomputing@gmail.com>. Anonymized excerpts may be published
here.

## Test for communities, not just completion

A successful run means more than finishing all stops. Playtests should help
establish whether different communities can understand, access, adapt, and
enjoy the experience safely.

When possible, record:

- **Context:** broad venue type and group format; do not include participant
  names or precise home locations.
- **Access:** mobility, vision, hearing, reading, language, sensory, and
  non-GPS alternatives that were needed.
- **Cultural fit:** confusing or inappropriate references, assumptions about
  local customs, and content that needs adaptation.
- **Reliability:** startup errors, missing art, offline behavior, saved
  progress, sign-code flow, and device/browser differences.
- **Community agency:** whether hosts could adapt the event and participants
  felt included rather than treated as a generic audience.
- **Evidence:** separate observed outcomes from guesses; include steps to
  reproduce technical failures.

### Contribution and privacy

Use the existing result template and remove names, contact details, faces,
exact home addresses, and other identifying details. Get explicit permission
before submitting quotations or photos. Submit findings through the documented
contact route or an issue in this repository. A report may be reviewed before
publication; submitting it does not guarantee acceptance or publication.

Do not claim a language, region, accessibility accommodation, or device
configuration is supported based on a single successful run. Record the tested
scope and limitations.

<!-- ZQM-FOOTER-START -->
<!-- markdownlint-disable MD033 -->
---

<p align="center">
  <em>Play more. Plan less.</em><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a> •
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-FOOTER-END -->

## Versioned release evidence

Every release-relevant report should identify the exact player commit/release, quest-pack release/tag, device/browser, operating system, and test date. If any version is unknown, mark it **unknown** rather than guessing.

Separate evidence into three categories:

1. **Automated:** CI jobs, validator output, browser tests, and reproducible logs.
2. **Device-tested:** startup, offline/reload, progress persistence, QR/manual entry, language behavior, and failure recovery on named device/browser combinations.
3. **Field-tested:** actual route, printed signs, GPS conditions, permissions, safe placement, and accessible alternatives.

For each failure, include minimal reproduction steps, expected versus actual behavior, severity, and whether it blocks release. Keep participant identities, exact home locations, contact details, and unapproved photos out of reports. A successful test proves only the configuration and scope actually tested; it does not establish universal support.

## Wisp's Lost Lanterns status decision

Use this repository to establish release evidence, not to infer release status from a planned date, demo URL, passing CI, or a catalog label. Before describing Wisp's Lost Lanterns as field-approved, link the dated report(s) for the exact player and pack versions and confirm that route/QR/GPS behavior, offline recovery, content/language scope, venue permissions, safety, and accessible alternatives were actually tested. Checkout/payment/confirmation/fulfillment must have its own end-to-end evidence and is not covered by a playtest alone. The currently filed public report is for the separate *Wisp's Warm-Up (Sample Edition)* and records **Pass with fixes**; its follow-up says the fixes have not yet been retested. It is not evidence that Wisp's Lost Lanterns has passed field testing. Until exact-version records are located and reviewed, Lost Lanterns release and field-readiness status remain **unverified**.

## Related repos

- [quest-player](https://github.com/ZQM-Labs/quest-player) — the player PWA
- quest-analytics — team analytics + tracking backend (private repo)
- [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) — quest pack spec, validator, and generator
- [quest-packs](https://github.com/ZQM-Labs/quest-packs) — ready-to-play quest packs
- [organizer-toolkit](https://github.com/ZQM-Labs/organizer-toolkit) — setup checklists, print specs, FAQ
- [zqmlabs-site](https://github.com/ZQM-Labs/zqmlabs-site) — the public website

## License

MIT — see [LICENSE](LICENSE).

## Installation

Clone the repository — there is no build step. The only dependencies
are for building the documentation site:

```bash
git clone https://github.com/ZQM-Labs/playtests.git
cd playtests
pip install -r requirements.txt
```

## Usage

Pick a quest to test, run a session with real players following the
protocol in this repo, and record what happened with the results
template. What stumped people matters more than whether they finished —
see [Test for communities, not just completion](#test-for-communities-not-just-completion).
