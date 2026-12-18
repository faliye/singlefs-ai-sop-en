<!-- generated-from: rules/pushback-discipline.md sha256:b780016cba1341de5e8a683bff75e5862f280617bf28472d92cda684f77275b0 -->
<!-- doc-lint:rule-definition -->
# Warning records

**Covers**: the record left after an objection was raised to a proposal and the other side restated it.

## Where the warning goes: `.claude/warnings/<date>.md`

**Every project keeps `.claude/warnings/`, one file per date**, `YYYY-MM-DD.md`, one `##`
section per warning, all four items present:

```markdown
# 2026-09-06

## Collapse the index into one tree, keep no second copy

**Proposal**: <what they want done>
**Objection**: <which item it contradicts: which experiment, which number, which decision, with its source>
**Known risk**: <what goes wrong, and what observation would show it happening>
**Outcome**: <they restated it, done as asked / plan changed / withdrawn>
```

**Everywhere else links here and copies nothing**. The decision in
`kb/decisions.md` needs one line — "there was a warning, see `.claude/warnings/2026-09-06.md`" —
and no copy of the body.

A warning once written is not edited again; what happens later goes into that later day's file.
Write it as a neutral fact, not as "I told you so".

## Which half the gate handles

`scripts/doc-lint.sh` checks that every file under
`.claude/warnings/` (except placeholder files whose names start with a dot) is named `YYYY-MM-DD.md`,
that the date exists on the calendar, and that every `##` section carries all four
items.

It cannot see "nothing was written at all".
