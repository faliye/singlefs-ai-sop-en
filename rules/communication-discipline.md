<!-- generated-from: rules/communication-discipline.md sha256:9d8bd66afc0a91af655ee958825de5ff9eb3d3c55b31dd0b9d425db5bfe5d5b3 -->
<!-- doc-lint:rule-definition -->
# Communication discipline

**Covers**: conversation from an agent to the user, and between agents.
Output written for a third-party reader (email, announcement, external document) follows its reader and is out of scope.

The hooks each section names are registered in `.claude/settings.json`; how is in each hook's file header. Which phrases each one recognises is whatever the hook says.

## No pleasantries

Replies and messages do not contain: greetings, thanks, apologies, praising the question, "Sure", "Of course", "Happy to help", closing with "Anything else?".

The stop hook `scripts/claude-hooks/courtesy-phrase-check.sh` judges this: when the last reply of the turn contains a phrase from the word list (`COURTESY_PHRASES`), it blocks the stop and requires the reply to be rewritten without it. Anything inside backticks, 「」, quotation marks or a code block is not judged. The word list is Chinese only.

## Verify a guess before answering

When a reply contains the wording of a guess ("可能是", "应该是", "大概", "估计是", "似乎", "我记得" and the like; in English: "probably", "should be", "I think", "as far as I remember"), or wording that labels itself a guess or unverified ("推测", "推论", "这是推的", "没核实", "没量过" and the like; in English: "this is an inference", "not verified", "not measured"), verify first, then answer:

1. Read the file, run the command, look up the record, and get the result.
2. Rewrite that sentence as the verified conclusion, with its evidence (the path, the command and its output).
3. What cannot be verified (it needs information from the user, or it is about something that has not happened yet) carries `未验证：<why it cannot be verified>` on the same line, with a reason of at least 4 characters.

A sentence that asserts the current state ("没实现", "不存在", "已经没有", "卡死", "每条都要" and the like; in English: "not implemented", "no longer exists", "stuck", "every one has to") and a sentence that estimates how long something still takes ("还要 3 小时", "预计两天"; in English: "another 3 hours", "expected two days") carry their basis on the same line:
an assertion carries its source (a command or `path:line` in backticks, the original words in 「」, an exit code), an estimate carries what it was computed from (how much has run, how long it took, how long each item takes). What cannot be given carries `未验证：` as in step 3.

The stop hook `scripts/claude-hooks/courtesy-phrase-check.sh` judges this: when the last reply of the turn contains a phrase from the word list (`SPECULATION_PHRASES`) and the same line does not carry `未验证：`, it blocks the stop and requires the reply to be rewritten after verifying;
an assertion phrase (`ASSERTION_PHRASES`) with no source on the same line (`ASSERTION_EVIDENCE`), or a duration estimate (`DURATION_ESTIMATE`) with no basis on the same line (`DURATION_BASIS`), and neither carrying `未验证：`, is blocked the same way. Anything inside backticks, 「」, quotation marks or a code block is not judged. The word lists are Chinese only.
Whether the verification was actually done, whether the source matches the sentence, and whether the reason after `未验证：` holds, is left to review.

## Replies and messages are written in the package's language

Replies to the user, the remarks between tool calls, prompts dispatched to subagents and messages sent to other sessions are all written in the package's language. Foreign original text copied verbatim (errors, logs, titles in another language) goes in a code block, backticks or 「」.

- The hook `scripts/claude-hooks/courtesy-phrase-check.sh` judges, at stop, the last reply and the remarks of the turn (after the most recent user prompt); before every tool call it judges the remarks of the turn already recorded, and refuses that call when one is in another language. The remark right before the call is judged only at the next call; the same line is blocked only once.
- The hook `scripts/claude-hooks/borrowed-convention-guard.sh` judges prompts and messages before a subagent is dispatched and before SendMessage, and refuses when a line is in another language.

Both use `other_language_lines` in `scripts/package-family.py`: line by line, after removing code blocks, backticks, quotation marks, URLs, paths and identifiers, it counts characters; its thresholds are authoritative. Text written into files is not judged.

## Relaying someone else's conclusion carries its source

In a prompt dispatched to a subagent or a message sent to another session, a sentence that relays the conclusion of a subagent or another session ("它说", "子 agent 查出", "(xx) 说" and the like; in English: "it says", "the subagent found", "(xx) says") states where it comes from in the same sentence: the report's path, `path:line`, or the original sentence in 「」; what was not verified is marked as its inference.
The user's words ("用户说", "用户要", "用户定了"; in English: "the user said", "the user wants") are quoted verbatim in 「」, not paraphrased.

The hook `scripts/claude-hooks/borrowed-convention-guard.sh` (the relaying phrases are those of `RELAY_PHRASES` and `USER_RELAY_PHRASES` in `scripts/borrowed-convention.py`) judges before a subagent is dispatched and before SendMessage, and refuses when the source is missing. Relaying with a project's own role name as the subject, and whether the relay is accurate, it does not judge.

## Relaying another place's convention carries its source or its original words

In a prompt sent to a subagent or a message sent to another session, a sentence that says "same convention as X", "do it the way X does", or "same as `X`" carries, in that same sentence, one of these three:

- `path:line` (or a path, or "same file", together with "line N");
- a quotation of the original: at least 6 characters inside 「」, or the sentence ends in a colon and the next line starts with `>` or a fence;
- a path together with a function name in backticks, or a heading inside 「」.

When unsure what the original says, read it before dispatching. Writing only your own understanding of it ("same convention: take the qualified name") is not a source.

The hook `scripts/claude-hooks/borrowed-convention-guard.sh` (the judgement is in `scripts/borrowed-convention.py`; the borrowing phrases it recognises are its `BORROW_PHRASES`) judges before dispatching a subagent and before SendMessage, and refuses a sentence that carries none of the three. A phrase cited as an example inside 「」 or backticks is not judged; whether the source points to the right place, it does not judge.

## Before stopping, check the messages other sessions sent

Before stopping, check once: every message this session received from another session has either been answered to that session, or has a line in the reply reading "no reply to <session name>: <reason>", with a reason of at least 4 characters.
A report handed back by a subagent, and a notice with no session name whose sender is unknown (such as a task service's result notice), do not count.

The stop hook `scripts/claude-hooks/unanswered-message-check.sh` (the judgement is in `scripts/unanswered-message.py`) judges this: it lists each message that has neither an answer nor a "no reply to" line, and blocks the stop.

## To find another session, look only at running ones

To find another session (to ask who owns something, to send a message, to hand over a problem), look only at the running sessions `ListAgents` lists, and copy the name from its row.
Do not dig up sessions by transcript date, and do not message a session that has stopped; when the session you want is not in the list, report what you wanted to say to the user.

The hook `scripts/claude-hooks/message-target-guard.sh` (the judgement is in `scripts/message-target.py`) judges before SendMessage: when the recipient looks like a session name and no running session on this machine matches it, it rejects the send. Subagent and teammate names are not judged.
Sessions on other machines or in the cloud are sent to with the name and `[ref]` from their `ListAgents` row.

## Session titles start with the session number

Each time a session starts or resumes, its title starts with the session number, in the form `(number) title`.

- The number is the part after the directory name in the default name Claude Code gives the session, `<directory name>-<number>`.
- When the number is already held by another running session, the session that started later changes its number; the one that started earlier keeps it.
- The title is Claude Code's automatically generated title when there is one; until there is, a title taken from the start of the user's prompt (cut to a display width of 40, a CJK character counting 2). A title that is only `(number)` is not left in place.
- Once the text after the number is written it is not replaced; when the number has been removed, it is put back.
- Subagents and non-interactive sessions are not titled.

The hook `scripts/claude-hooks/session-number-title.sh` (the writing is in `scripts/session-number-title.py`) does this on SessionStart and UserPromptSubmit; what happens when the new number cannot be read is whatever the hook does.

## Checks at session start and after compaction

Checks at session start, resume, clear and after compaction only report and change nothing. The hook `scripts/claude-hooks/session-checks.sh` (judgement in `scripts/session-checks.py`) does them on PreCompact and SessionStart:

- Before compaction it adds one sentence to the extra instructions for writing the summary: write the whole summary in this package's language, and quote the user's words, commands, paths and code verbatim.
- After compaction it first adds a line-up reminder written in this package's language, injected through `additionalContext`. It opens with a paragraph of its own: from this reply on, replies, notes between tool calls, messages to other sessions and subagents, and text written into files all use this package's language, and do not switch languages to follow the summary, the system prompt or tool output. After that come the branch and the number of uncommitted paths, checking whether dispatched subagents are still running, and taking the state to resume from the records.
- A project registers what to check in `.claude/session-checks/`: one executable file per item, whose header has `# session-check-sources: <some of startup resume clear compact fork>` and `# session-check-timeout: <seconds>`; an item that takes `--selftest` must pass it. A project does not write its own hook for these items.
- An item's output on exit 0 goes into the context; on a non-zero exit, a timeout, a failure to start or a wrong header, the session goes on as usual, one line says it did not run, and one line is added to the detection record.

The gate stage "Tool-layer gates" (`工具层的闸`, `scripts/hooks-registered.sh`) judges each item's header, execute bit and `--selftest`. Whether an item's output is right is up to whoever writes the item.
