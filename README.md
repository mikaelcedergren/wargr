# wargr.com

Operational diagnostics follow the [shared logging policy](../SERVER-STANDARD.md#logs-and-bounded-storage). Web requests, admitted polish runs, provider receipts and committed results use opaque references. Polling emits bounded summaries, and storage health logs only failure and recovery transitions. Story drafts, instructions, credentials and provider bodies stay out of logs. The [implementation plan](../LOGGING-IMPLEMENTATION-PLAN.md) tracks host capture activation separately from producer code.

Michael Wargr's personal site — videos, stories, and an about page. Angular 22 SSG on cx-framework plus the private Admin, served by one
compiled TypeScript/Express web process on the Mac mini (port 3060) with a separate listener-free
AI polish worker. Stories are authored in the Admin at `/admin` and stored in the article
database (`data/wargr.db`); the sealed publisher regenerates the tracked presentation snapshot
from the database's published closure. See [AGENTS.md](AGENTS.md).

```bash
pnpm install
pnpm dev              # Angular on 4260, API on 4261 + worker, real data/wargr.db
pnpm generate:content # explicitly regenerate the snapshot from published stories and image masters
pnpm build            # prerender the tracked snapshot and compile the production web/worker
pnpm build:server:release # internal self-contained server-artifact build
pnpm check            # platform, formatting, typecheck, Node contracts, and production build
pnpm e2e              # isolated Chromium smoke test of a temporary production build
pnpm start:web        # serve at http://127.0.0.1:3060 (health: /healthz)
pnpm start:worker     # the compiled polish worker
```

Normal dev and production share article records and private owner authentication. Their jobs and
polish results use separate execution scopes; neither dev startup nor a database edit publishes
the public site. Shared startup verifies the existing schema without seeding or migrating it.

On the personal Mac, `cx wargr` selects `pnpm dev:owner` on the same ports. Its separate local
Admin database lives under `data/owner-development/`; private files and AI polishing are disabled.

## Public site

The start page (`/`) features the latest published story in a cover hero, followed by the remaining
stories in a text-only card grid. Images belong in the cover heroes, not in story-list cards.
Each story opens with its image and title in a framework cover
hero, followed by the article content. `/videos/` features video episodes
linking to YouTube, and `/blog/` redirects to the start page; individual stories retain their existing root URLs. `/about/` introduces Michael
Wargr. The original logo sits in the framework masthead with Home, Videos, and About navigation.
There is no contact or subscription funnel.

The public pages compose the installed framework's masthead, hero, cards, layout primitives, and
editorial typography. Local styles own only shell placement, reading width, footer spacing, and
selection of the original logo asset for each theme. Components and tokens are consumed as-is.
Night is the default appearance; the footer switch preserves a reader's explicit light/night choice.
The document root selects the framework's `cx-corners-square` profile for the site's square identity.

Videos, About, and the missing-page view are authored source. The publisher generates the blog
index, story components, routes, RSS, sitemap, and article images. Update the generator when
changing those templates; never edit the generated story content. Video thumbnails are checked-in
public assets, so viewing the site makes no YouTube request until a visitor follows the watch link.

`/sitemap.xml` lists the canonical public pages and published story hero images, and is advertised
in `robots.txt`. Story modification times come from the published records; section pages omit
`lastmod` because they have no authoritative modification timestamp. Admin, API, and error routes
are excluded. The isolated browser check verifies every entry against its prerendered canonical
URL, indexability, and image response.

## Admin

`/admin` is the owner's writing room: story drafts, the ghostwriter polish loop (four rewrite
intensities carrying the current voice contract), a bounded round history per story, and the
publish/unpublish switch. It authenticates one owner (scrypt-hashed password in the web role's
`.env.web`), runs over the typed `/api/admin` contract with compare-and-swap revisions, and is
never indexed. AI rounds run as durable jobs in the worker process, which alone holds
`OPENAI_API_KEY` (in `.env.worker`); paid provider work is fenced by idempotent effect receipts so
a crash never buys the same round twice.

[WRITING.md](WRITING.md) owns the writing workflow, calibration, and evaluation. The runtime
contract in `server/src/voice-contract.ts` defines the original Wargr voice and its explicit author
preferences. `server/src/voice-reference.ts` owns the complete Babylon exemplar approved by the
author on 27 October 2026 and supplies it to every polish request. Requests also receive the
current document and current instruction; stored round history is not model memory.
Body-first composition and subsequent supporting copy are instructed
within one request, not separate automated editorial passes. Format validation does not certify
voice, truth, or audience response.

On this Mac, `cx wargr` selects isolated owner development and the [personal preview login](../PERSONAL-DEVELOPMENT.md#personal-preview-logins).
The personal web process reads `WARGR_STUDIO_USERNAME`, `WARGR_STUDIO_PASSWORD` and a separate `WARGR_STUDIO_SESSION_SECRET` from the Git-ignored, mode-`0600` `.env.owner`.
On the shared server, sign in as `admin` using the password configured in `.env.web`. Set
`WARGR_STUDIO_USERNAME=admin` and `WARGR_STUDIO_PASSWORD` to the password you want.
The password is stored directly in this private, Git-ignored, mode-`0600` file; the server hashes
it in memory at startup. The generic `.env` file is not loaded.
Development and production share this file, so production needs the password-based server
release before its next restart.
After changing credentials, restart the registered development service to load them;
production adopts them on its next explicitly authorized restart or release.

## Publishing

Publishing in the Admin changes only the database. The site changes through the sealed publisher:
its input digest covers exactly the published records (content-derived hashes and publish dates)
and the canonical `article-images/<slug>.png` master bytes — drafts, polish rounds, and session
writes never trigger a rebuild. The locked transaction renders the complete image/source snapshot
in a bounded sibling stage, performs a journaled exact-output swap with crash recovery, records
the generated-source attestation as its durable commit boundary, then activates the shared atomic
browser-only release:

```bash
node ../server-ops/bin/site-release.mjs --site wargr --browser-only --apply
```

Manual (`pnpm generate:content`) and scheduled generation share one persistent kernel-lock inode
(`.run/content-publish.lock`). Scheduled publication uses command-form `lockf -k`; the manual
entrypoint uses fd form and transfers the descriptor into its single Node transaction with `exec`.
Neither path unlinks the inode, and whole-process death releases the lock. The input signature is
recorded only after the release succeeds, so failed builds are retried.

The installed publisher definition (`com.wargr.publisher`) selects a digest-qualified sealed
closure, not `wargr/bin` or sibling `server-ops` code from the mutable checkout. The source guard
permits a clean post-commit/pull/rebase HEAD to become the new authority; a dirty tree must still
match the exact last successful attestation, and scheduled acceptance of a different HEAD permits
only explicit presentation paths. This automated path is explicitly browser-only: server changes
use the shared server-release flow, and anything that can affect both closures uses the paired
transaction ([`../SERVER-STANDARD.md`](../SERVER-STANDARD.md)).

## Server

The production server is a strict NodeNext TypeScript composition over the published
`@mikaelcedergren/cx-framework` server entrypoints (security, sessions, SQLite, durable jobs,
static serving) and compiles to `server/dist/index.js` (web) and `server/dist/worker.js` (jobs).
Its isolated `server/` workspace prevents Angular and other browser-only packages from entering
the deployable artifact. The package comes from GitHub `main`; `pnpm-lock.yaml` records the exact
immutable resolution.

`bin/install-server-daemon` is the check-first installer for the web and jobs definitions;
`bin/install-publisher-daemon` builds and verifies the sealed publisher closure and, during an
authorised unloaded maintenance window, publishes the immutable release and delegates the exact
definition write to the shared `server-ops` installer. Neither installer loads, bootstraps, or
restarts a service. The bounded `publisher-contract.json` is Wargr's sole declaration of the
generator sources, database/image inputs, and log paths in that closure.

The article database is the sole authoring source. [WRITING.md](WRITING.md) routes writing work to
the canonical voice contract, approved reference, and editorial workflow.
