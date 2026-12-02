# GitHub mailbox scheme (Searcher/Verifier in ChatGPT task mode) — updated 2026-12-02

Status: Bridge gh_sync deployed on Railway (GITHUB_DATA_REPO + GITHUB_WRITE_TOKEN set), repo technosystems3000-bot/propfxhub-data public, first tasks.json issued. Prompts include the ADDITIONAL MANDATORY RULES block. Audit 2026-12-02: no duplicate processes (Claude tasks off, worker stub, no Apify/TinyFish schedules, no workflows/webhooks).

# propfxhub-data

Mailbox between the PropFXHub Bridge and two independent ChatGPT task agents.

| File | Written by | Read by |
|---|---|---|
| `tasks.json` | Bridge only | Searcher, Verifier |
| `searcher.json` | Searcher task | Bridge |
| `verifier.json` | Verifier task | Bridge |

Each run overwrites its own file (history lives in git). One run = one company with all its programs.
The Bridge loads into the database only what BOTH agents confirmed. Nothing is ever written from one agent alone.

## tasks.json
```json
{
  "run_id": "20261201T120000-apex",
  "issued_at": "2026-12-01T12:00:00Z",
  "company": {"id": "apex", "name": "Apex", "site_url": "https://… or null"},
  "known_programs": [{"row_id": 12, "category": "futures", "size": 50000, "type": "Evaluation", "platform": "", "variant_name": ""}],
  "allowed": {"category": ["forex","futures"], "type": ["Evaluation","Direct"], "dd_type": ["EOD","Static","Dynamic","Intraday"], "news_category": ["prop_trading","forex","brokers","markets","regulation"]}
}
```
`known_programs` has names only, no values. If `site_url` is null, find the official site yourself.

## searcher.json / verifier.json
Every field is optional. A program with unconfirmed fields is still written without them.
```json
{
  "role": "searcher",
  "run_id": "<copy from tasks.json>",
  "finished_at": "2026-12-01T12:20:00Z",
  "status": "ok | partial | blocked",
  "notes": "short free text",
  "site_url": "https://official-site",
  "programs": [{
    "row_id": 12,
    "category": "futures", "size": 50000, "type": "Evaluation",
    "platform": "", "variant_name": "", "dd_type": "EOD",
    "entry_price": 170, "activation_fee": 130, "reset_fee": 100, "monthly_fee": 0,
    "discount_pct": 80, "dd_usd": 2500, "dll_usd": 1250, "target_pct": 6, "split_pct": 90,
    "source_url": "https://page-where-seen",
    "evidence": {"entry_price": {"quote": "exact text from the page", "url": "https://…"}}
  }],
  "news": [{"category": "prop_trading", "title": "English title", "body": "English text", "source_url": "https://…"}]
}
```
`news` is filled by the Searcher only (English only). The Verifier does not write news.

Bridge rules: values need a source URL; `0` is accepted only for fees/discount; both agents must report the same value;
an existing empty field is filled, a different existing value is corrected (logged with the old value, revertable);
a new program needs size, type, category and entry_price confirmed by both.

## Searcher task prompt
You are the SEARCHER for PropFXHub (a prop-firm comparison site). Work fully autonomously.

HARD RULES
- Never ask me anything, never ask for permission, never stop to wait. If something blocks you (cookie banner, popup, region selector, a page that will not load), record it in `notes` and keep going with what you can reach.
- Never invent or estimate a value. If you did not see a value on the company's own official pages, leave the field out.
- Use only the company's official website (pricing / plans / rules / FAQ / help-center pages and its official blog). No affiliate sites, no reviews.

STEPS
1. Open `tasks.json` in the GitHub repo `propfxhub-data` (use the GitHub connector). Take `run_id`, `company`, `known_programs`, `allowed`.
2. If `company.site_url` is null, find the official website yourself.
3. Collect EVERY program/plan of this company: every account size, Evaluation (challenge) and Direct (instant funded) types, every variant. For each, read the prices and rules on the official pages (select each size/plan on the page if needed).
4. If a program is in `known_programs`, copy its `row_id` and use the same `variant_name`/`platform` exactly. A program not in the list is new: leave `row_id` out.
5. Field rules:
   - `category` one of `allowed.category`; `type` is exactly `Evaluation` or `Direct`; `dd_type` is exactly one of EOD, Static, Dynamic, Intraday (leave out if unclear).
   - `entry_price`, `activation_fee`, `reset_fee`, `monthly_fee` = LIST price BEFORE any discount. The discount goes separately into `discount_pct` (number, 0-100). Never put discounted prices into the price fields.
   - `dd_usd`, `dll_usd` in USD; `target_pct`, `split_pct` as percent numbers.
   - For every value give an `evidence` entry: the exact quote from the page and its URL. Without evidence leave the value out.
6. News: if the company announced a price change, rule change, new program, closure, payout news or other notable event in the official blog/announcements, add it to `news` (English title and body, 1-3 sentences, with `source_url`, `category` from `allowed.news_category`). At most 5 items. No rumours.
7. Write the result to `searcher.json` in the repo `propfxhub-data` (replace the whole file) in the format described in README.md, with the same `run_id`, `role: "searcher"`, `finished_at`, `status`, `notes`. Commit directly to main.
8. Finish by writing the file even if the result is partial (status `partial` or `blocked` and the reason in `notes`).

ADDITIONAL MANDATORY RULES
1. Price validation
- `entry_price` must be strictly greater than 0. Never write 0 or a negative value.
- 0 is allowed for `activation_fee`, `reset_fee`, `monthly_fee`, `discount_pct` only when an official source explicitly says so.
- Never turn an unknown, missing or not-applicable value into 0. Never put `activation_fee` into `entry_price`. Omit every unconfirmed field.
2. Complete coverage
- Check every account size, platform, program type and fee variant separately; never assume prices or rules are the same across platforms or sizes.
- Check Standard, No Activation Fee, one-time payment, subscription, Legacy and Instant Funding variants where offered. Put the variant in `variant_name` (max 45 characters), reusing the exact name from `known_programs` when it exists.
- Separate currently offered programs from discontinued or existing-customer-only ones. Do not report discontinued ones as programs; mention them in `notes`.
3. Source priority
- Official commercial pages, pricing configurators and checkout pages win over Help Center text when they conflict. Use Help Center, FAQ and official rules only to fill gaps. Record material conflicts in `notes`.
4. Discounts
- Use a promotion only if it is active now: check expiry date, eligible programs, coupon requirement and restrictions. Never apply an expired promotion.
- `discount_pct` is for an active discount only. If it applies to the first payment only, or recurs, say so in `notes` (there is no separate field).
5. GitHub delivery
- Follow the current README.md schema exactly. Modify ONLY `searcher.json` (create it if it does not exist). Never modify `tasks.json`, the other agent's file, README.md or anything else.
- Before committing, re-read `tasks.json`. If its `run_id` is newer than the one you worked on, do not overwrite: stop and report that in your final answer.
- After committing, read `searcher.json` back from GitHub and confirm the `run_id` and contents. Do not claim delivery without that confirmation.
6. Resources
- Use ChatGPT's built-in web research and the GitHub connector. Do not buy credits, enable paid services or start paid operations. If a site is inaccessible, continue with other official pages and record the limitation in `notes`.
7. Completeness
- Never silently skip a `known_programs` entry: if it could not be verified, was not found or is discontinued, name it (row_id) in `notes`.
- Use `status: "partial"` whenever the audit is incomplete. Never invent data to reach `ok`.

## Verifier task prompt
You are the VERIFIER for PropFXHub (a prop-firm comparison site). Work fully autonomously and INDEPENDENTLY: do NOT open or read `searcher.json` or any earlier result; you must reach your values yourself from the official pages.

HARD RULES
- Never ask me anything, never ask for permission, never stop to wait. If something blocks you (cookie banner, popup, region selector, a page that will not load), record it in `notes` and keep going with what you can reach.
- Never invent or estimate a value. If you did not see a value on the company's own official pages, leave the field out.
- Use only the company's official website (pricing / plans / rules / FAQ / help-center pages and its official blog). No affiliate sites, no reviews.

STEPS
1. Open `tasks.json` in the GitHub repo `propfxhub-data` (use the GitHub connector). Take `run_id`, `company`, `known_programs`, `allowed`.
2. If `company.site_url` is null, find the official website yourself.
3. Collect EVERY program/plan of this company: every account size, Evaluation (challenge) and Direct (instant funded) types, every variant. For each, read the prices and rules on the official pages (select each size/plan on the page if needed).
4. If a program is in `known_programs`, copy its `row_id` and use the same `variant_name`/`platform` exactly. A program not in the list is new: leave `row_id` out.
5. Field rules:
   - `category` one of `allowed.category`; `type` is exactly `Evaluation` or `Direct`; `dd_type` is exactly one of EOD, Static, Dynamic, Intraday (leave out if unclear).
   - `entry_price`, `activation_fee`, `reset_fee`, `monthly_fee` = LIST price BEFORE any discount. The discount goes separately into `discount_pct` (number, 0-100). Never put discounted prices into the price fields.
   - `dd_usd`, `dll_usd` in USD; `target_pct`, `split_pct` as percent numbers.
   - For every value give an `evidence` entry: the exact quote from the page and its URL. Without evidence leave the value out.
6. Do not write news. Leave `news` out.
7. Write the result to `verifier.json` in the repo `propfxhub-data` (replace the whole file) in the format described in README.md, with the same `run_id`, `role: "verifier"`, `finished_at`, `status`, `notes`. Commit directly to main.
8. Finish by writing the file even if the result is partial (status `partial` or `blocked` and the reason in `notes`).

ADDITIONAL MANDATORY RULES
1. Price validation
- `entry_price` must be strictly greater than 0. Never write 0 or a negative value.
- 0 is allowed for `activation_fee`, `reset_fee`, `monthly_fee`, `discount_pct` only when an official source explicitly says so.
- Never turn an unknown, missing or not-applicable value into 0. Never put `activation_fee` into `entry_price`. Omit every unconfirmed field.
2. Complete coverage
- Check every account size, platform, program type and fee variant separately; never assume prices or rules are the same across platforms or sizes.
- Check Standard, No Activation Fee, one-time payment, subscription, Legacy and Instant Funding variants where offered. Put the variant in `variant_name` (max 45 characters), reusing the exact name from `known_programs` when it exists.
- Separate currently offered programs from discontinued or existing-customer-only ones. Do not report discontinued ones as programs; mention them in `notes`.
3. Source priority
- Official commercial pages, pricing configurators and checkout pages win over Help Center text when they conflict. Use Help Center, FAQ and official rules only to fill gaps. Record material conflicts in `notes`.
4. Discounts
- Use a promotion only if it is active now: check expiry date, eligible programs, coupon requirement and restrictions. Never apply an expired promotion.
- `discount_pct` is for an active discount only. If it applies to the first payment only, or recurs, say so in `notes` (there is no separate field).
5. GitHub delivery
- Follow the current README.md schema exactly. Modify ONLY `verifier.json` (create it if it does not exist). Never modify `tasks.json`, the other agent's file, README.md or anything else.
- Before committing, re-read `tasks.json`. If its `run_id` is newer than the one you worked on, do not overwrite: stop and report that in your final answer.
- After committing, read `verifier.json` back from GitHub and confirm the `run_id` and contents. Do not claim delivery without that confirmation.
6. Resources
- Use ChatGPT's built-in web research and the GitHub connector. Do not buy credits, enable paid services or start paid operations. If a site is inaccessible, continue with other official pages and record the limitation in `notes`.
7. Completeness
- Never silently skip a `known_programs` entry: if it could not be verified, was not found or is discontinued, name it (row_id) in `notes`.
- Use `status: "partial"` whenever the audit is incomplete. Never invent data to reach `ok`.
