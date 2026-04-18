# ctrl-alt-raccoon/twikit — tracked patches

This fork of [d60/twikit](https://github.com/d60/twikit) carries a handful of
community patches that haven't been merged or released upstream. The
`tralfamadore-main` branch is what the `so_it_goes` / tralfamadore Twitter
scraper pins against; `main` is a passive mirror of `d60/twikit:main`.

| Branch | Purpose |
|---|---|
| `main` | Tracks `d60/twikit:main`. Don't commit here. Refresh via `git fetch upstream && git push origin upstream/main:main`. |
| `tralfamadore-main` | Pinned by tralfamadore. `upstream/main` + cherry-picks below. Rebased when upstream moves. |

**Base**: `d60/twikit:main @ c3b7220` (2026-03-10, "Update README.md")
**Last upstream sync**: 2026-04-18

## Active patches

Cherry-picked in the order shown; `git log upstream/main..tralfamadore-main` reproduces this list.

| # | SHA | Upstream PR | Scope | Why we need it |
|---|---|---|---|---|
| 1 | `40dcdc0` | [d60/twikit#419 (1/7)](https://github.com/d60/twikit/pull/419) | Refresh SearchTimeline queryId/features/variables | x.com rotated the doc id (`flaR-PUMshxFWZWPNpq4zA`) → every `search_tweet()` returns HTTP 404. Blocks keyword-search scraping wholesale. |
| 2 | `18dc1ee` | [d60/twikit#419 (2/7)](https://github.com/d60/twikit/pull/419) | Defensively parse trailing cursor in `get_tweet_by_id` | x.com serves both legacy `content.itemContent.value` and flat `content.value` for the trailing cursor. Old code raises `KeyError: 'itemContent'` and aborts the whole call. |
| 3 | `bf6da98` | [d60/twikit#419 (3/7)](https://github.com/d60/twikit/pull/419) | Guard against recursion in `_get_user_state` on rate-limit | 429 → nested `user_state()` → 429 → … → `RecursionError`, masking the real `TooManyRequests`. |
| 4 | `663f21f` | [d60/twikit#419 (4/7)](https://github.com/d60/twikit/pull/419) | Update `ondemand.s` hash extraction for current webpack bundle | x.com changed webpack chunk format; hash lookup fails silently and breaks auth headers. |
| 5 | `eddd6f4` | [d60/twikit#419 (5/7)](https://github.com/d60/twikit/pull/419) | Apply defensive cursor parsing to `_get_more_replies` too | Extends patch #2 to the replies-pagination path. |
| 6 | `53c4c6e` | [d60/twikit#419 (6/7)](https://github.com/d60/twikit/pull/419) | Relax `ondemand.s` regexes for first-entry + single quotes | Extends patch #4 for additional bundle shapes. |
| 7 | `50c045a` | [d60/twikit#419 (7/7)](https://github.com/d60/twikit/pull/419) | Narrow the exception trap in `_get_user_state` | Avoid masking legit errors introduced by patch #3. |
| 8 | `f2e0a46` | [d60/twikit#418](https://github.com/d60/twikit/pull/418) | `.get()` for optional fields in `User.__init__` and `Client.request` | Eliminates `KeyError: 'code'` / `'urls'` / `'withheld_in_countries'` when x.com omits optional legacy fields. (These were dragging our tralfamadore scraper_health to single digits on 2026-04-18.) |

## Retired patches

_None yet._ Moved here when upstream merges them and we drop our cherry-pick.

## Maintenance

### Monthly drift check

```bash
cd ~/forks/twikit
git fetch upstream
git log upstream/main..tralfamadore-main --oneline   # our local patches
git log tralfamadore-main..upstream/main --oneline   # upstream commits we don't yet have

# Check PR status
gh pr view 418 --repo d60/twikit --json state,mergedAt,title
gh pr view 419 --repo d60/twikit --json state,mergedAt,title
```

If upstream merged a PR we carry: rebase `tralfamadore-main` on `upstream/main`, drop the merged commit(s) via interactive rebase, update this file (move to Retired), force-push, bump the pin in `tralfamadore/twitter_scraper/requirements.txt`.

### Automated drift check

See `.github/workflows/drift-check.yml`. Runs weekly, opens an issue in this repo when any of the upstream PRs referenced above gets merged or when upstream ships a new release.

### Bumping the pin in tralfamadore

```bash
# In ~/forks/twikit:
git fetch upstream && git rebase upstream/main
git push --force-with-lease origin tralfamadore-main
git rev-parse HEAD   # copy this SHA

# In ~/tralfamadore:
# edit twitter_scraper/requirements.txt → update the @<sha>
sudo docker compose build twitter_scraper && sudo docker compose up -d twitter_scraper
```
