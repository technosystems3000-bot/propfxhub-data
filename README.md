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
  "discontinued": [{"row_id": 142, "quote": "no longer sold", "url": "https://official-page"}],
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
a new program needs size, type, category and entry_price confirmed by both;
a known program listed in `discontinued` (official URL) by BOTH agents is removed from the site (archived, restorable).
The Bridge always uses the latest committed version of each file and closes a run about 15 minutes after the last change,
so a corrected re-commit is fine. After loading, the Bridge writes `runs/<run_id>.json` (what was loaded, conflicts, news and a
check that the values are served by the public site data).
