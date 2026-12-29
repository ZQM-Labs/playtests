<!-- markdownlint-disable MD033 MD012 -->

# Playtests — versioned field evidence and acceptance records for ZQM Labs games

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

## Purpose and scope

The protocol and anonymized results archive for version-specific ZQM Labs game testing. Reports are scoped evidence, not universal compatibility claims.

## Status

**Status:** Active, public. Playtest protocol and results record for ZQM Labs games.

**What this repository is:** The standard playtest protocol (`protocols/`) and the anonymized, per-session results reports (`results/`) for ZQM Labs kits.

**What it contributes:** This is the estate's release-evidence record: the quest-player and quest-packs release contracts require dated playtest evidence for the exact versions under review, and those records live here. Organizer field failures from organizer-toolkit runs are also recorded here.

## Quickstart

## Quickstart

Start with [the playtest protocol](protocols/playtest-protocol.md), then use the [session report template](results/_template.md) for an actual test. Record the exact player commit/release, quest-pack release/tag, device/browser, operating system, venue context, and test date. Separate automated, device-tested, and field-tested evidence. The blank daily-geo-mystery template does not imply an executed session; the daily geography puzzle is a separate experimental format, not the Wisp route test.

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


## Validation

The repository's CI workflow runs documentation and repository checks; it does not conduct playtests, validate a route, or establish device/venue acceptance. A report is evidence only for the versions, devices, route, and conditions actually recorded. Automated CI, a successful demo, or a planned release date does not substitute for field evidence. Use the exact release gates documented in the versioned evidence section.

## Coordinate reference systems and spatial semantics

Playtest reports may describe route and checkpoint behavior, but this repository is not a route-authority database. Avoid publishing exact participant/home locations. When a report needs spatial context, use a broad venue type or generalized location unless precise coordinates are essential and explicitly approved. Record the tested GPS conditions and device behavior without implying that one route/device result generalizes to all venues.

## Data provenance and licensing

Session reports should identify the tested player and quest-pack versions and distinguish direct observations from inference. Direct identifiers should be removed or generalized, but quotations and contextual details can still identify people in combination. Obtain explicit permission before publishing quotations or photos, review residual disclosure risk, and keep names, contact details, faces, exact home addresses, and unapproved participant data out of reports. Repository code and documentation are MIT-licensed; contributed participant material remains subject to consent and applicable rights.

## Performance and operational limits

A successful session does not establish universal support for every device, browser, language, accessibility need, route, or venue. Do not infer language, region, accessibility accommodation, or device compatibility from one successful run. Record failure reproduction steps, expected/actual behavior, severity, and release impact. Checkout/payment/confirmation/fulfillment requires separate end-to-end evidence and is not covered by a playtest alone.

## Security and privacy

Treat playtest reports as potentially sensitive even after direct identifiers are removed. Limit access to raw submissions, minimize retained detail, obtain consent for media/quotes, and review reports before publication. Never store active access codes, private kit files, payment credentials, or participant contact data in public results. Keep the distinction between public protocol/templates and approved anonymized results.

## Relationships

- **Player runtime:** [quest-player](https://github.com/ZQM-Labs/quest-player) provides the build/commit under test.
- **Content release:** [quest-packs](https://github.com/ZQM-Labs/quest-packs) provides the exact edition/tag and [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) the format validator.
- **Host operations:** [organizer-toolkit](https://github.com/ZQM-Labs/organizer-toolkit) documents setup, QR printing, and day-of procedures; field failures should be recorded here.

## Maintenance

Maintained independently by ZQM Labs as the versioned playtest protocol/results archive. Keep reports tied to immutable player/pack identifiers and dates. The documentation CI checks repository content but does not validate field outcomes. Review anonymization, consent, and residual disclosure risk before every publication.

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



## Coordinate reference systems and spatial semantics

Playtest reports may describe route and checkpoint behavior, but this repository is not a route-authority database. Avoid publishing exact participant/home locations. When a report needs spatial context, use a broad venue type or generalized location unless precise coordinates are essential and explicitly approved. Record tested GPS conditions and device behavior without implying that one route/device result generalizes to all venues.

## Data provenance and licensing

Session reports should identify the tested player and quest-pack versions and distinguish direct observations from inference. Direct identifiers should be removed or generalized, but quotations and contextual details can still identify people in combination. Obtain explicit permission before publishing quotations or photos, review residual disclosure risk, and keep names, contact details, faces, exact home addresses, and unapproved participant data out of reports. Repository code and documentation are MIT-licensed; contributed participant material remains subject to consent and applicable rights.

## Performance and operational limits

A successful session does not establish universal support for every device, browser, language, accessibility need, route, or venue. Do not infer language, region, accessibility accommodation, or device compatibility from one successful run. Record failure reproduction steps, expected/actual behavior, severity, and release impact. Checkout/payment/confirmation/fulfillment requires separate end-to-end evidence and is not covered by a playtest alone.

## Security and privacy

Treat playtest reports as potentially sensitive even after direct identifiers are removed. Limit access to raw submissions, minimize retained detail, obtain consent for media/quotes, and review reports before publication. Never store active access codes, private kit files, payment credentials, or participant contact data in public results. Keep the distinction between public protocol/templates and approved anonymized results.

## Relationships

- **Player runtime:** [quest-player](https://github.com/ZQM-Labs/quest-player) provides the build/commit under test.
- **Content release:** [quest-packs](https://github.com/ZQM-Labs/quest-packs) provides the exact edition/tag and [quest-authoring](https://github.com/ZQM-Labs/quest-authoring) the format validator.
- **Host operations:** [organizer-toolkit](https://github.com/ZQM-Labs/organizer-toolkit) documents setup, QR printing, and day-of procedures; field failures should be recorded here.

## Maintenance

Maintained independently by ZQM Labs as the versioned playtest protocol/results archive. Keep reports tied to immutable player/pack identifiers and dates. The documentation CI checks repository content but does not validate field outcomes. Review anonymization, consent, and residual disclosure risk before every publication.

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
