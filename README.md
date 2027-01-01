# Salita — Tagalog Dashboard

Website: https://joestalarico.github.io/Tagalog-dashboard/

A read-only mirror of the [Google Living Tracker](https://docs.google.com/document/d/1RnLLGNy0IkP1udkCTiyYwQSprwTPfui4K0eIxFzD63g/edit). It is not an independent teaching authority or an automatic sync.

## Structure (November 26, 2026 consolidation)

- `progress.json`: single current snapshot, active vocabulary, grammar, CI state and recent records.
- `history.json`: older dashboard history, preserved without deleting prior entries.
- `app.js`: display logic only. No lesson-specific overrides.
- `index.html`: layout and styling.

The authoritative complete historical record is privately archived in Google Drive, linked from the Living Tracker. Dashboard entries are selected summaries, not new mastery evidence.

## Lesson closeout

1. Write actual observed evidence to the Living Tracker; distinguish independent versus supported work and verified effective timing. Update current state in place. Preserve historic exposure positions, and keep CI separate.
2. Reread and verify the Tracker.
3. Update `progress.json` only for the current snapshot and new dated history entry. Keep approximately 8 recent records; when moving an older record to `history.json`, preserve its full text and verify combined history. Do not append JavaScript or duplicate state assignments. Update renderer/layout only when needed; data requests bypass browser cache.
4. Verify JSON, expected current fields, preserved history and changed files; commit. Check exact commit's Pages build and deploy success and public display if possible; report anything unverified.
5. No completion credit or advancement without verified evidence. No automatic background sync claims.

Historical vocabulary: root/focus-family counts and the former three-exposure method are archived, not active teaching rules. Current speaking-phrase practice is separate and follows the Living Tracker: keep one active teaching phrase, introduce at most two in any rolling seven days, and graduate only after two meaning-clear independent uses in different contexts on separate later days, with one at least three days after teaching. Any eligible unmodeled production use counts; introduction-day and coached uses do not. Repeated tutor-caused skipped or interrupted checks can move one phrase to awaiting fair review without credit or graduation, freeing a single teaching slot; genuine retrieval difficulty takes priority over new focused material. Graduation frees the teaching slot; adaptive spaced maintenance and varied everyday communicative goals continue in existing phases. The independent audit reconciles actual first-pass evidence, due review, and next live handoff in the Tracker even when the tutor skips checks. Repeatedly independent familiar patterns recur naturally instead of daily targeted drills; no extra practice phases or fixed mastery quota.

Listening (Jan. 1, 2027): keep the 2/8/4/2 Voice structure. Routine TRANSFER consolidates today's useful expression and an under-established older expression in short varied spoken exchanges, followed by a brief exact bilingual review; no daily story summary or forced speaking. The first suitable lesson in a scheduled checkpoint window substitutes a fresh independent first-listen meaning sample before feedback/review. Track actual receptive encounters separately from independent comprehension and speaking; no exposure-only graduation. Follow the current Tracker handoff for targets and spaced recurrence.

Canonical live documents:
- [Master Reference v3.7](https://docs.google.com/document/d/1MOyRVMFn72GXBAuu1O3LfTILDmimF82Uk784x8j-etE/edit) — teaching method.
- [Curriculum v3.2](https://docs.google.com/document/d/1k0o_Lp2paVL9NcIcC1HdOA5KCWb5WRkbl54yqpbmNEg/edit) — long-term goals.
- [Living Tracker](https://docs.google.com/document/d/1RnLLGNy0IkP1udkCTiyYwQSprwTPfui4K0eIxFzD63g/edit) — current progress and historical archive link.
