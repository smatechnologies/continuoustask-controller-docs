# Sources

The source repository these docs are written from, and the releases they have been checked
against. The Classic docs refresh in smatechnologies/landing-page (`automation/run-refresh.sh`)
reads this file, and the refresh (`automation/refresh-prompt.md` there) writes it. Nothing here is
published: the site mirrors `docs/`, `static/` and `sidebars.js` only.

## Source repository

- **Product:** ContinuousTask Controller
- **Repo:** https://github.com/Continuous-GHE/IntegrationFramework (private), folder `ContinuousTask/`
- **Integration branch:** `main`. Code there is not documented until a release contains it.
- **A release is** the head of the source's `main` branch: this product ships from that branch and nothing tags it. Its version is the one the product reports there.
- **Clone:** the automation's own, at `~/src/classic-sources/IntegrationFramework` unless `REFRESH_SOURCE`
  says otherwise. Cloned without a checkout and never written to. Never a developer's working clone.

## Release ledger

Every release listed here has been handled: documented by the refresh, or already covered by the
docs when the automation was installed. A release in the source that is **not** listed is a new
release, and the next run documents it. The refresh adds each version it documents, newest first.
**Never remove one**: the run would document that release again.

<!-- release-ledger:start -->
26.0.3
<!-- release-ledger:end -->

## Baseline (2026-12-18)

The automation was installed on 2026-12-18. The newest release in the release notes is **2.1.0**. Releases up to it are in the ledger.

**Released but not yet in the release notes.** These are left out of the ledger, so the first run
documents them, oldest first. The refresh removes each line once it is documented.

*None. All catch-up releases are documented.*

The pages were **not** re-verified against the latest release at install. A full check does
that, and runs only when someone asks for it (`run-refresh.sh --repo <name> --full`).

**Setup note:** No release-notes page: main is the released code until there is one, and a --full or --backfill run writes it from the commit history. Change to "notes" once it is published.

## Upcoming on `main`

Rewritten by each weekly full check: doc-impacting changes on `main` that no release
contains yet. Early warning for writers, not documentation.

2026-12-18: none. `main` is the release signal, so its head (26.0.3) is the latest release and nothing on `main` is unreleased.

## Delta history

Newest first. One entry per release documented: the release, its previous release, the pages
changed and the tickets behind them, and the tickets judged to have no doc impact.

- 2026-12-18 — **26.0.3** (b33d2a4a207f). Previous: 26.0.2, as set by the version bump on 2026-09-02 (03d8e5d); no ref marks 26.0.2 as a release. Pages: `docs/continuous-task.md` (Client Certificate now required; heartbeat presents the client certificate and follows Validate Server Certificate), `docs/release-notes.md` (new "ACS Continuous Task 26.0.3" section). Tickets: CON-1990 (HTTPS, client certificate, Certificate Password, Validate Server Certificate; already described on the agent page, checked against the code), CON-3088 (client certificate required for every call, including the heartbeat; error text on failed tasks). No doc impact: the version bump in CON-3088.

## Coverage

What the released product has that no page documents yet. Rewritten by each coverage check (weekly full check, or `--backfill`).

_No coverage check has run yet._

## Full-check history

Newest first. One line per weekly full check, even when nothing was wrong.

*None yet.*
