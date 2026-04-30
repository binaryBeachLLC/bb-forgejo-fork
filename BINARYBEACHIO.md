# bb-forgejo-fork — binarybeachio customizations of Forgejo

This file is the canonical contract between this fork and the binarybeachio platform repo. It exists so anyone (or any agent) on a fresh session can answer "what's customized, why, and how do I refresh from upstream" without reading code.

**Fork repo convention** (template — same shape for every Path B fork in binarybeachio, see also `bb-plane-fork/BINARYBEACHIO.md`):

```
upstream remote → original project on codeberg.org (read-only, merge-source)
origin remote   → git.binarybeach.io/binarybeach/bb-forgejo-fork (where we push)
github mirror   → github.com/binarybeachllc/bb-forgejo-fork (push-mirror, off-site backup)

upstream branch  — clean mirror of upstream's default branch (`forgejo`), never modified
main branch      — our customizations on top of latest upstream tag we've integrated
update/<v>       — short-lived integration branch when pulling a new upstream version
```

`git log main..upstream` = "upstream changes I haven't pulled in"
`git log upstream..main` = "binarybeachio's customizations"

---

## Upstream

| Field | Value |
|---|---|
| Project | Forgejo (self-hosted Git + container/package registry + actions) |
| Upstream repo | https://codeberg.org/forgejo/forgejo |
| Upstream default branch | `forgejo` (NOT `main` — Forgejo's convention) |
| Currently integrated upstream version | **v11.0.13** (released 2026-04-29 by upstream) |
| License | MIT for most files (Gitea-derived) + GPL-3.0-or-later for project as a whole. The push-mirror to `github.com/binarybeachllc/bb-forgejo-fork` (public) plus the public Forgejo repo at `git.binarybeach.io/binarybeach/bb-forgejo-fork` together satisfy any source-disclosure obligations. |

## Why we forked

Forgejo's native OIDC/OAuth2 source has no config knob to inject the OIDC `prompt` parameter into the authorization request. With a single active session at the IdP (Zitadel, in our setup), clicking "Sign in with zitadel" in Forgejo silently re-uses the existing session — the user never sees the account-picker UI.

We want `prompt=select_account` on every login click so the user always picks (or confirms) their identity, matching the UX of every other binarybeachio app. The bb-plane-fork solves the same problem via a different path (its `OIDC_PROMPT` env var on a patched provider). Forgejo's native goth `openidConnect` provider has no such hook, so a small Forgejo-side patch is the cleanest fix.

We considered three alternatives before forking, all rejected:

1. **`--use-custom-urls` with `?prompt=select_account` baked into the auth URL.** Forgejo's `openidConnect` provider explicitly returns `nil` for `CustomURLSettings()` — the provider ignores custom URLs entirely. Verified by reading `services/auth/source/oauth2/providers_openid.go`.
2. **Tune Zitadel's session lifetime.** Shortens user friction for Zitadel itself, doesn't affect the cross-app picker UX directly, and trades one usability problem for another.
3. **Live with silent re-login.** Acceptable for a solo operator but breaks the cross-app consistency that the broader convention establishes (see `binarybeachio/docs/features/session-lifecycle.md`).

The patch is intentionally minimal so upstream merges stay easy, and so the change is plausibly upstreamable as a feature contribution to Forgejo.

## What's customized (the inventory — keep current)

Three files, all touching the OAuth2 source's auth flow. Total 18 lines added, zero upstream code removed or altered.

| File | Change | Risk on upgrade |
|---|---|---|
| `services/auth/source/oauth2/source.go` | Added `AuthPrompt string` field on the `Source` struct (JSON-omitempty, so existing rows deserialize unchanged). | **Low.** Struct fields are append-only here historically. |
| `services/auth/source/oauth2/source_callout.go` | In `Callout()`, after the existing PKCE-challenge-suffix-append, conditionally append `&prompt=<value>` when `source.AuthPrompt` is non-empty. Reuses the existing `querySuffix` mechanism — no new pattern. | **Low.** This file rarely changes upstream and the change is purely additive. |
| `cmd/admin_auth_oauth.go` | Added `--auth-prompt` CLI flag; wired into both `add-oauth` and `update-oauth`. | **Low.** New flag in an existing flag list — additive. |

Files **not** changed (deliberately):
- `templates/admin/auth/edit.tmpl` — UI input for the new field. Skipped because we provision auth sources via CLI from `bootstrap.py`, not the dashboard. Add later if multi-operator needs surface.
- `models/migrations/...` — no DB migration needed: the field is JSON-stored inside `login_source.cfg` and `omitempty` ensures backward compat.

## Cross-fork conventions adopted

This fork pulls in binarybeachio's [session lifecycle convention](https://git.binarybeach.io/binarybeach/binarybeachio-platform/src/branch/main/docs/features/session-lifecycle.md) — 15-min idle timeout, slide-on-activity. Forgejo's session env names differ from Django's, so the platform-side `bootstrap.py::merge_session_convention()` doesn't translate them automatically. For Forgejo specifically, set `FORGEJO__session__SESSION_LIFE_TIME=900` in `infrastructure/forgejo/.env` over in the binarybeachio repo (per-app `.env` beats convention defaults).

Local-test stack: not yet built. When it lands (`docker-compose.bb-local.yml`), hard-code the same convention values inline like bb-plane-fork does — cross-repo file references in compose are awkward, the documented small duplication is acceptable.

## Required runtime config

The patched `forgejo` container reads the same env vars as upstream — the `--auth-prompt` value is set per-source via the CLI at bootstrap, not via env. So this fork has **no new env vars**.

The binarybeachio platform side (`infrastructure/forgejo/.env` + `bootstrap.py::_forgejo_ensure_oauth_source`) sets the prompt by passing `--auth-prompt select_account` to the Forgejo CLI when registering the Zitadel auth source. The `FORGEJO_OIDC_AUTH_PROMPT` env var is used by `bootstrap_forgejo` to thread the value into the CLI call.

## Refresh from upstream — the procedure

When a new Forgejo release lands (Forgejo's release cadence is ~monthly point releases on each maintained major version, plus quarterly major versions):

```bash
git fetch upstream
# Sync the upstream mirror branch (never touched by us)
git switch upstream
git reset --hard upstream/forgejo      # forgejo's default branch is `forgejo`, not `main`
git push origin upstream

# Integration branch
git switch main
git switch -c update/v11.0.14
git merge v11.0.14                     # merging the upstream tag, not the moving branch
# Resolve conflicts (likely none — our patch is in three small spots upstream rarely touches)
# Once happy:
git switch main
git merge --ff-only update/v11.0.14
git branch -d update/v11.0.14
git push origin main
git tag v11.0.14-mine.1                # see Tag scheme below
git push origin v11.0.14-mine.1

# Then on laptop: rebuild + push image (see "Build" below)
# Then in binarybeachio repo: bump tag in infrastructure/forgejo/docker-compose.yml
# Then: py infrastructure/_shared/bootstrap.py to trigger Coolify to pull the new image
```

## Build — image registry and tagging

**Tag scheme** per binarybeachio architecture §6 #7: `<upstream-version>-mine.<n>`. So for the v11.0.13 base patched once: `v11.0.13-mine.1`. `mine.<n>` resets to `mine.1` on every upstream version bump; increments per local rebuild within the same upstream version.

**Image registry: GitHub Container Registry (ghcr.io), NOT our own Forgejo registry.**

Why ghcr.io and not git.binarybeach.io: the patched Forgejo image IS the registry that runs at `git.binarybeach.io`. If we pushed it to its own registry, a fresh-VPS bootstrap couldn't pull the image to start Forgejo because Forgejo isn't running yet. ghcr.io is a public registry that Coolify pulls from without needing Forgejo to be alive — same pattern as `ghcr.io/coollabsio/coolify` and `ghcr.io/zitadel/zitadel`. This is the documented exception to "binarybeachio private images live in our Forgejo registry" (per `binarybeachio/docs/architecture/self-hosting-infrastructure.md` §3 boot order — Forgejo's own image must come from a public source).

```bash
# from C:\Users\maxwe\GitHubRepos\bb-forgejo-fork (laptop)
# Forgejo's release uses Magefile + multi-stage Dockerfile. The repo's
# Dockerfile builds from source — no need to pre-build binaries locally.

# Login to ghcr.io once (uses GitHub PAT with write:packages scope, separate
# from the existing GITHUB_MIRROR_PAT — the mirror PAT only needs `repo` scope).
echo "$GHCR_WRITE_PAT" | docker login ghcr.io -u <github-username> --password-stdin

docker build \
  -t ghcr.io/binarybeachllc/forgejo:v11.0.13-mine.1 \
  -t ghcr.io/binarybeachllc/forgejo:latest \
  -f Dockerfile .
docker push ghcr.io/binarybeachllc/forgejo:v11.0.13-mine.1
docker push ghcr.io/binarybeachllc/forgejo:latest
```

The build is heavy: full Go module download + cross-compile of the `forgejo` binary + frontend asset bundling. Expect 10–25 minutes on a laptop with cold caches, 3–8 minutes warm. Disk: ~3 GB intermediate. Bandwidth: ~150 MB push.

## License compliance

Forgejo's project-level license is GPL-3.0-or-later (with most individual files retaining their original MIT headers from the Gitea era). GPL §13 requires that anyone who interacts with a modified version over a network has the means to obtain the source.

Our compliance:

1. **Forgejo source** — `git.binarybeach.io/binarybeach/bb-forgejo-fork` is a public-readable repository (Forgejo `DEFAULT_PRIVATE=public`).
2. **GitHub mirror** — push-mirror to `github.com/binarybeachllc/bb-forgejo-fork` provides off-site backup AND a publicly-discoverable source location even if our Forgejo is unreachable.
3. **In-product source link** — TODO: add a footer/about-page link in the patched Forgejo binary to https://git.binarybeach.io/binarybeach/bb-forgejo-fork. Forgejo upstream already shows version + commit in the footer; we can extend it with our `mine.<n>` suffix and a link, similar to how Codeberg's deployment is identified. Tracked as a TODO; not a v1 blocker since the source is publicly available.

## Test plan (manual, until we have CI)

The patch is small enough that "build, deploy, click through SSO" is the test. Sequence:

1. **Local build smoke**: image builds cleanly with current Dockerfile.
2. **Image push**: tags + push to `ghcr.io/binarybeachllc/forgejo:v11.0.13-mine.1`.
3. **Coolify deploy**: bump tag in `binarybeachio/infrastructure/forgejo/docker-compose.yml` from `codeberg.org/forgejo/forgejo:11` to `ghcr.io/binarybeachllc/forgejo:v11.0.13-mine.1` → re-run `bootstrap_forgejo` to deploy. Forgejo should come up healthy with the database migrations being a no-op (we changed no schema).
4. **CLI smoke**: `docker exec forgejo-<uuid> forgejo admin auth list` — the existing `zitadel` auth source survives (the `AuthPrompt` field deserializes as empty string from the existing JSON, no behavior change).
5. **Update auth source with the new flag**: `docker exec forgejo-<uuid> forgejo admin auth update-oauth --id 1 --auth-prompt select_account` (also incorporated into `bootstrap_forgejo` so it's set automatically).
6. **Picker test**: log into Zitadel in another tab, confirm an active session. Then in the Forgejo tab, log out, click "Sign in with zitadel". **Expected:** Zitadel shows the account-picker page (because `prompt=select_account` was sent), even though we have an active session. Without the patch, Zitadel auto-bounces back without prompting.
7. **Regression check**: clear `--auth-prompt` (re-run `update-oauth --auth-prompt ""`) and confirm the upstream silent-relogin behavior returns. Set it back to `select_account` after.

## Why not contribute upstream?

We will, once this proves out — the change is small, focused, generally useful, and has zero downside for users who don't set the flag (`omitempty` field, empty value, no behavior change). The Forgejo project's contribution path is:

1. Open an issue on codeberg.org/forgejo/forgejo describing the use case.
2. Sign their CLA (Contributor License Agreement).
3. Open a PR with this exact patch, plus probably a UI input on the admin auth source edit form (the missing `templates/admin/auth/edit.tmpl` change).
4. Iterate on review feedback.

This is a Phase 2 task — first verify the patch works in our deployment, then upstream it. The fork stays useful regardless: even if upstream accepts, we'd carry the patch ourselves until the next Forgejo release that includes it.
