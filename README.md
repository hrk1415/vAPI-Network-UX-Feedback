# vAPI Network UX Feedback — Windows PowerShell 5.1, CLI `v0.19.0` & Earn Season

A redacted bug and UX feedback report covering real issues encountered while using **vAPI Call**, **vAPI Router**, **vAPI Tasks**, and **Earn / Season 1** on Windows PowerShell 5.1.

## Environment
- **OS / Shell:** Windows, Windows PowerShell 5.1
- **Runtime:** Node.js `v24.18.0`
- **Clients:** `vapi-network` CLI `0.19.0` and web console (`https://api.vapinetwork.ai`)
- **Dates tested:** December 12–23, 2026
- **Redaction note:** All personal details, API keys, transaction hashes, and wallet addresses are omitted.

---

## Issue 1: Copy-paste `--body` JSON fails in Windows PowerShell 5.1
- **Severity / Area:** High friction — CLI (`vapi pay` / `vapi inspect`)
- **Steps to reproduce:**
  1. Run `vapi inspect vapi-images --endpoint "Generate an image (GPT Image 2.5)"` in Windows PowerShell 5.1.
  2. Copy and run the suggested `vapi pay` command with `--body '{"prompt":"An orange robot watering a bonsai"}'`.
  3. Alternatively, escape inner quotes as `--body '{\"prompt\":\"An orange robot watering a bonsai\"}'`.
- **Expected result:** Valid JSON body `{"prompt":"An orange robot watering a bonsai"}` is passed cleanly to `POST /native/images/gpt-image-2-5`.
- **Actual result:** Because `vapi.ps1` forwards `$args` to `node.exe` under Windows PowerShell 5.1, unescaped double quotes are stripped (`{prompt:An orange robot watering a bonsai}`), while backslash-escaped multi-word prompts split on spaces and fail with:
  ```text
  Too many positional arguments.
  ```
  Only a single-word escaped prompt (e.g., `'{\"prompt\":\"robot\"}'`) survived intact and parsed as valid JSON.
- **Suggested improvement:**
  - Add `--body-file <path>` (or `--body -` reading JSON from stdin) to `vapi pay`.
  - Include a Windows PowerShell-safe example alongside the bash example in `vapi inspect` hints and docs.

---

## Issue 2: Boilerplate CLI/MCP snippets default `--max 0.10` on higher-priced native APIs
- **Severity / Area:** Medium friction — Call web console (`/call/vapi-images`, `/call/vapi-video`)
- **Steps to reproduce:**
  1. Open `https://api.vapinetwork.ai/call/vapi-images` or `https://api.vapinetwork.ai/call/vapi-video`.
  2. Select `gpt-image-2-5` (`$0.30`), `nano-banana-pro` (`$0.60`), `flux-3-max` (`$2.50`), or `kling-4-0` (`$2.50`).
  3. Copy the CLI or MCP snippet shown on the page and run it.
- **Expected result:** The snippet prefills `--max` / `maxPriceUsd` to match the endpoint's live 402 quote and reminds users if the price exceeds default wallet caps (`$0.10/call`, `$1.00/day`, `$5.00` ceiling).
- **Actual result:** Boilerplate snippets show `--max 0.10` / `maxPriceUsd: "0.10"`, causing immediate refusal until the user manually discovers the live price and updates caps with `vapi accounts caps`.
- **Suggested improvement:**
  - Populate `--max` and `maxPriceUsd` dynamically from the live 402 challenge.
  - Display a copy-ready `vapi accounts caps <account> --per-call ... --per-day ...` line whenever an endpoint's live price exceeds default caps.

---

## Issue 3: Binary `0 of 1` progress bars and unclear sync/verification state in Earn Season
- **Severity / Area:** Medium friction — Earn Season (`/earn/season`) & Router Overview (`/router`)
- **Steps to reproduce:**
  1. Complete count-based or multi-day Season 1 missions (e.g., `50 paid Calls`, `500 Router requests`, or `Call regular` across 3 distinct UTC days).
  2. Check `/earn/season` shortly after hitting the threshold (for example, when `/router` already displays `504` total requests with `3 rejected, not charged` = `501` charged requests).
- **Expected result:** Mission cards display exact progress (e.g., `499 / 500` or `501 / 500`), a last-synced timestamp, and a clear indicator if the mission is waiting on backend indexing or `Verification pending` review.
- **Actual result:** Threshold missions display only a binary `0 of 1`, leaving users unable to tell whether they are short by 1 call, hit `429`/rejected calls, missed a UTC boundary, or simply need to wait for backend sync.
- **Suggested improvement:**
  - Show `current / target` counters on threshold-based missions (`e.g., 48 / 50`, `499 / 500`).
  - Add a visible `"Last synced"` timestamp and direct links to the relevant activity view (`/router/usage` or `/call/usage`).

---

## Issue 4: Reasoning models show a token-limit warning without confirming billing/counting status
- **Severity / Area:** Low–Medium friction — CLI (`vapi router chat`)
- **Steps to reproduce:**
  1. Run `vapi router chat --model dolphin/deepseek-v4.1-flash --max-tokens 1 "hi"` (or `0g/0gm-1.0` with `--max-tokens 50`, or `venice/qwen3-5-9b` with `--max-tokens 20`).
- **Expected result:** CLI output clearly tells the user whether the HTTP request succeeded, was billed, and counts toward Router usage/quests.
- **Actual result:** CLI prints:
  ```text
  The model reached its token limit before writing an answer. Reasoning models spend output tokens on thinking first; retry with a larger --max-tokens.
  ```
  This looks like a failed request even though the call actually returned `200`, was metered against the Router balance, and counted as usage.
- **Suggested improvement:**
  - Append a short status line such as `(Request succeeded and was billed.)` to the truncation message.
  - Flag reasoning/thinking models and recommended minimum `--max-tokens` values in `vapi router models`.

---

## Issue 5: Tasks eligibility and `$1` minimum vs. Season wording could be clearer
- **Severity / Area:** Low–Medium friction — Tasks & Earn Season (`Get paid on Tasks`)
- **Steps to reproduce:**
  1. Compare Earn Season's `Get paid on Tasks` card (`"Complete a paid task as a provider this week."`) with `/earn/quests` (`"Get paid at least $1 for your first task on Tasks, by someone else."`).
  2. Browse open funded tasks on the Tasks Board where many visible tasks are `$0.01–$0.20`.
- **Expected result:** The Season mission card states the minimum qualifying payout amount (if `$1+` applies) and links directly to qualifying open tasks.
- **Actual result:** New users spend time applying to `$0.01–$0.20` tasks without realizing Earn quests only count payouts of `$1.00+` from unrelated accounts (and that linked CLI agent wallets do not merge Tasks outcomes with the owner account wallet).
- **Suggested improvement:**
  - Add any minimum payout rule directly on the Season card description and show a small badge/filter (`Quest eligible ($1+)`) on the Tasks Board.

---

*Submitted for the vAPI Christmas UX feedback bounty (redacted, reproducible report).*
