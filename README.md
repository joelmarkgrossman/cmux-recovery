# cmux-recovery

A forensics-side recovery approach for [`manaflow-ai/cmux`](https://github.com/manaflow-ai/cmux) workspace trees after a crash that has overwritten or destroyed cmux's session-state snapshot. Designed to complement, not replace, [`Lumiwealth/cmux-agent-recovery`](https://github.com/Lumiwealth/cmux-agent-recovery), which covers the prevention side by recording session metadata via Claude Code and Codex hooks.

This repo describes the approach but does not yet contain code currently in development.

## Problem statement

When cmux crashes, force-quits, or is killed mid-write, its single-file session snapshot at `~/Library/Application Support/cmux/session-<bundle>.json` can be left corrupt or partial. The companion `-previous.json` is the only backup. On the next launch, cmux's startup path runs a "sync manual restore" step that copies the live snapshot into `-previous.json` before reading the live one for restoration. If the live snapshot is unparseable, the same step removes the `-previous.json` file.

Either branch destroys the only fallback on the very first relaunch after a bad save. In practice this means a single crash followed by a single relaunch can permanently delete the workspace tree that existed before the crash.

The Claude Code and Codex transcripts themselves survive on disk under `~/.claude/projects/**/*.jsonl` and `~/.codex/sessions/**/*.jsonl`. The thing that is actually lost is the *binding* between those transcripts and the cmux workspaces that contained them.

cmux-recovery rebuilds those bindings from the surviving transcript files, after the fact, with no prior hook installation required.

## Approach: six-phase pipeline

```
Phase 0  backup           → snapshot the on-disk state read-only
Phase 1  install oracle   → deploy a small community session-discovery script
Phase 2  enumerate        → build raw inventory from both .jsonl trees + cmux tree
Phase 3  plan             → dedup, filter, render a human-readable plan
         [user touches plan-<ts>.APPROVED]
Phase 4  execute          → apply approved plan to cmux via its CLI
Phase 5  verify           → report outcomes + residue
Phase 6  user-led residue review
```

Each phase reads inputs and writes exactly one timestamped artifact under a working directory. Any phase can be re-run against any prior artifact, so the pipeline is interrogable end-to-end without rerunning earlier expensive steps.

## Key invariants

- The Phase 0 snapshot is read-only for the rest of the pipeline. No phase mutates the on-disk source of truth.
- The Phase 3 → 4 transition is gated by a sentinel file that the human creates only after reviewing the plan. No workspaces are created without explicit human approval.
- Phase 4 is the only phase that mutates the cmux workspace tree.
- Every cmux CLI call in Phase 4 is logged with full arguments, stdout, exit code, and resulting workspace and pane references.
- Re-running the pipeline never duplicates workspaces or breaks the ones that already exist (idempotency check at Phase 4 entry).

## Filter rules

A planned row is skipped from execution when any of the following holds:

| Rule | Reason for skip |
|---|---|
| jsonl path contains a subagent marker | not a top-level session |
| jsonl contains teammate-message markers | duplicates a parent session |
| jsonl invokes the team-orchestrator skill | shared sub-session, not a workspace |
| five or fewer user messages | command-only, not worth a workspace |
| fewer than four user messages of >100 characters each | too short to be a real conversation |
| first user message matches a known auto-prefix | scheduled job, not human-driven |
| final lines contain an explicit `/exit` or `/quit` | cleanly exited, no recovery target |
| jsonl unparseable | corrupt source |
| a workspace with the same cwd already exists in cmux | already_exists; nothing to do |

## Bug ratchets

Each line is a real defect caught during execution, with the fix that survived as a permanent guard:

1. The encoding cmux uses for project directory paths is lossy between `_` and `-`; both collapse to `-`. Fix: extract `cwd` from jsonl event records, not from the decoded directory name.
2. The team-orchestrator filter rule matched on a single literal string that turns out to appear once in every session's skill registry preamble. Fix: require three or more matches before classifying.
3. The same-cwd dedup logic tiebroke by mtime only, which dropped a richer older jsonl in favor of a near-empty newer one. Future fix: tiebreak by message count when mtimes are within the same day.
4. The `cmux new-workspace --description` flag stores metadata only and does not set the workspace title; the title flag is `--name`. Fix: use `--name`.
5. The `cmux new-pane --command` flag does not exist; `cmux new-workspace --command` sends text plus return to the freshly-created pane. Fix: collapse the two-step call into a single `new-workspace`.

## Coverage on the inciting incident

This approach emerged as a result of a bad cmux crash on a version update and a second version update. (Shame on me for waiting for two versions.) ¯\_(ツ)_/¯  An early version of the pipeline was run on 2026-05-24 against the post-crash state which exited on 2026-05-23 with the following results.

- 19 workspaces restored (18 from the plan, 1 manual residue follow-up)
- 18 verifier verdicts captured, all healthy (7 at resume-prompt, 7 with transcript visible, 4 mid-claude-load, 0 failures)
- B-source residue (alternate transcript discovery) audited as duplicates of already-recovered rows; 0 lost sessions

The pipeline is not a replacement for native crash resilience. It is a one-shot recovery tool for the failure mode described above.

## Relationship to `Lumiwealth/cmux-agent-recovery`

The two tools are complementary, not competing.

- `cmux-agent-recovery` is the **prevention side**. It hooks Claude Code and Codex on `SessionStart`, `UserPromptSubmit`, and `Stop`, recording session metadata into a local SQLite store on every agent turn. Recovery becomes a one-shot `cmr` call inside a restored workspace. Strongly recommended as the first line of defense.
- `cmux-recovery` is the **forensics side**. It assumes no prior hook installation, no prior metadata. It rebuilds the workspace tree purely from on-disk jsonl artifacts. Useful when a crash predated hook installation, when a hook tool was disabled, or when hook output was itself lost.

The two can share filter logic. The `cmux-agent-recovery import-legacy` command already imports historical Codex sessions automatically; folding the forensics filter rules above into that import path would close the gap.

## Upstream context

Several open issues on `manaflow-ai/cmux` are directly relevant to the failure mode this tool addresses:

- [`#480`](https://github.com/manaflow-ai/cmux/issues/480) — Persistence of tab information and pane layouts (umbrella, oldest, 47 thumbs-up)
- [`#2194`](https://github.com/manaflow-ai/cmux/issues/2194) — Feature request: Periodic state checkpointing for crash recovery
- [`#2387`](https://github.com/manaflow-ai/cmux/issues/2387) — Regression: session persistence no longer restores workspaces/terminals on relaunch
- [`#2823`](https://github.com/manaflow-ai/cmux/issues/2823) — Sessions are lost after app restart
- [`#2849`](https://github.com/manaflow-ai/cmux/issues/2849) — Session autosave causes large disk writes and RSS growth
- [`#3342`](https://github.com/manaflow-ai/cmux/issues/3342) — Stable agent session recovery after CMUX crash or relaunch (Lumiwealth's umbrella; coordination thread)
- [`#4656`](https://github.com/manaflow-ai/cmux/issues/4656) — Crash in the session-persistence write path on deeply nested split trees

A description-only proposal addressing the startup sync logic (the destruction of `-previous.json` on the first relaunch after a bad save) is in preparation against these threads.

## License

(TBD on publication. Likely MIT.)
