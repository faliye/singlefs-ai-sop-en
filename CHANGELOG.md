# CHANGELOG

Version history for the rules and the gate. `CLAUDE.md` and `rules/*.md` keep no
history sections (rules-discipline item 5); history lives here. For per-change
detail see `git log` — commit messages are the change notes.

## 0.0.81 — 2026-12-18

**Fixes after another audit: the 9 sections of the rules that no check judges move to project-local rules; a large batch of missed and wrong verdicts is corrected; recognising heredocs becomes one shared library; hooks no longer block every call or judge nothing when their judging script is missing, their state directory cannot be written, or gawk is absent. No new rules.**

The 9 sections moved to project-local rules (this package only takes rules a check judges, `rules/sop-first.md` "Boundary"):
- `rules/sop-first.md`: the "Corollaries" and "Three properties of a good gate" sections are removed; "Boundary" loses three items: the remedy itself must pass the other gates, each gate set up on its own names the incidents it blocks, and every gate and hook carries a retirement criterion.
- `rules/show-me-test.md`: the "The test is the criterion" and "The final criterion belongs to the project" sections are removed.
- `rules/kb-discipline.md`: item 2 (every fact carries its source and status), item 3 (record "unknown" explicitly), item 4 (a contradiction is worse than a gap), item 6 (prefer a table to a paragraph) and item 7 (reading order does not matter) are removed; items 1, 5 and 8 remain, not renumbered.
- The 9 places in this package that pointed at those sections are changed. A project that wants to keep following them writes them into its own `.claude/rules/`.

Rule text that follows the scripts:
- `rules/sop-first.md`, the table of remedies a rejection must carry: an `exit`, `return`, `continue`, `break` or a `}` at line start between `bad` and `howto` ends the window; a `die` followed only by a redirection or `||` also counts as carrying one sentence; the remedy of a directly printed `✗` must be a `→` line that is not a comment.
- `rules/command-safety.md`: S7 accepts `pipefail` set by a sourced library and gains the per-line exemption `# shell-lint:pipe-early-exit-intended <reason>` (reason at least 8 characters); S8 also accepts a literal `/proc` or `/sys`; the hand-typed pipeline item states that reading `$?` after a newline is also blocked, and `pipefail` inside quotes or comments does not count.
- `rules/rules-discipline.md`: the discouraging sentence applies only to links to change history (paths containing history or 「历史」); the project group also covers files registered in `.claude/rules-lint-files`, one `<path or glob>  # reason` per line, reason at least 4 characters.
- `rules/code-discipline.md`: the project-side configuration is three files, adding `.claude/naming-sweep-exclude` (records debt only, does not change the scan range).
- `rules/preflight-discipline.md`: under paths registered with `inputs-changed`, files ignored by `.gitignore` count as inputs too (bytecode caches and directories with a `CACHEDIR.TAG` excepted); a script whose header has only `admission: always` and `run-condition: none` runs even without python3.
- `rules/communication-discipline.md`: the quoted original for a borrowed practice may be a fence right after the colon; `session-check-sources` accepts `fork`.
- `rules/pushback-discipline.md`: every file in the warnings directory except dot-prefixed placeholders is checked, and the date in the file name must exist on the calendar.
- Examples in the rules that used the consuming project's real numbers become `D12 示例决策` and `e12_example_measurement`.

Documents and templates:
- `README.md`: the manual install copies the package in without `.git` and the package's own `CLAUDE.md`; it states that hooks must be registered by the project in its own `.claude/settings.json`; the placement table gains `.claude/warnings/.keep`.
- `templates/CLAUDE.project.md`: drops a positional reference (a freshly installed Chinese project went red on it the first time it ran doc-lint); the `records/` row states that it must first be registered in `.claude/root-entries`; the shell-lint note points to S1 through S10.
- `GLOSSARY.md`: removes 8 terms that neither the package's rules nor its scripts use (mutation list, control case, quick tier, slow tier, full run, pruned run, pin back into the quick tier, deterministic model); 「准入条件」 is renamed 「准入」.
- `skills/gate/SKILL.md`: the local stage discrimination and project-local rules discipline rows describe what the scripts judge now.

Shared libraries:
- New file `scripts/shell-heredoc.py`: finds where a heredoc opens (not `<<<`; a `<<` inside arithmetic `((…))` does not count) and its closing line. `duplicate-definitions.py`, `code-length.py`, `gate-overlap.py`, `handback-scratch.py` and `pattern-process.py` use it.
- `source-files.py`: new `report_not_run`; files skipped by duplicate-definitions, relay-timing-lint, code-name-lint and code-length are each reported to `gate.sh` as not run; a missing repository root is an error with exit 2, and a dangling symlink is reported as not run instead of raising a traceback.
- `break-switch-selftest.py`: new `refuse_misused_break_switch`; a break-switch value it does not know, or a switch set under `--check`, `--hook` or a normal `proc.py` subcommand, exits 2.
- `session-transcript.py`: new `agent_transcript_path`, so a subagent finds its own transcript.

Gate core:
- `gate.sh --staged` takes its slot with `flock`; two runs started together no longer interfere on the same tree.
- `diff_base` in `lib.sh`: when every local commit is already pushed it takes HEAD instead of falling back to `HEAD~1` (in a fresh clone the previous release's bump no longer vouches for this change); when the default branch is neither master nor main it uses the branch `origin/HEAD` points to, and failing that the current branch.
- `gate.sh` no longer hard-codes two file names of the consuming project; it reads `.claude/rules-lint-files`.
- `bump.sh`: refuses a number not newer than the old one, a number every repository already has, and a missing language declaration.
- `i18n-sync.sh`: `--update` leaves a translation repository alone when its shared paths hold uncommitted files that the previous sync did not write; the check compares the translation repository's `I18N`; `--stamp` refuses this repository's own language or an undeclared one.
- `preflight.py`: ignored files under paths registered with `inputs-changed` count as inputs; `single-instance` recognises another instance started with combined options (`bash -eo pipefail`, `python3 -Wonce`).
- `stage-selftest.sh`: a case expecting non-zero without `want=` or `# expect-want:` is an error; a stage with a sample directory but no registered cases goes under "no cases"; a stage whose cases all expect exit 0 is recorded as not run; an unknown option exits 2; below bash 5.1 it does not use `wait -n` with process ids.
- `check.sh`, `gate.sh`, `push-all.sh`: a relative project root works. `push-all.sh` pushes nothing when this repository's language is not in `languages=`. `check.sh` goes red when `tee` failed to write.
- `install.sh`: recognises installing into itself also when called through a symlink.
- `manifest.sh`: refuses file names with whitespace and gives a remedy; the manifest is computed into a temporary file before being written back.
- `env.sh`: without python3 it still checks everything else and reports python3 as missing.
- `selftest.sh`: `../CLAUDE.md` is dropped from its registered inputs, so a copy without it is no longer refused by admission.

Missed and wrong verdicts in the checks:
- `shell-lint.sh` and `gate-lint.sh`: zero scripts scanned exits 77; files under `.git` are not scanned.
- `shell-lint.sh`: S2 and S3 recognise a variable-assignment prefix, wrappers such as `timeout` and `nohup`, `\pkill`, a quoted command name, and `-f` after other options that take values; S4 recognises global options with values between git and its subcommand, and git written as a variable; S5 accepts only `:?` as a guard and joins continuation lines before judging; S6 recognises `wait` followed by `;`, `&&`, `||`, a redirection and the like; S7 recognises `|&`, `--quiet`, `--silent`, `-q` after other options, pipelines split across lines and `shopt -so pipefail`, and follows `source` to find `pipefail`; S10 recognises `--bytes` and `--characters`, and the printing commands include `warn`, `ok` and `die`.
- `gate-lint.sh`: a `die` followed only by a redirection or `||` is red; the success line recognises `ok` in single quotes and in braces; only the package's own `lib.sh` is excluded, a same-named file in the project's gate directory is scanned; the `→` window skips comment lines; colour placeholders in python f-strings are recognised; the window of a `bad` ends at an `exit`, `return`, `continue`, `break` or a `}` at line start before the `howto`.
- `doc-lint.sh`: zero documents checked exits 77; a `## 历史版本` inside a fence no longer hides the body after it from the scan; `~~~` fences are recognised and fence lines are no longer judged as strikethrough; the exemption words for self-reference are cut out alone instead of exempting the whole line; kb time references take only `YYYY-MM-DD` as a date; build directories are recognised by `CACHEDIR.TAG` instead of skipping every directory named `target`; warning records are checked for suffix and calendar date; 「进行」 followed by punctuation, 中, 的, 着 or 业 is not judged; 「上一条」, 「下一条」 and 「本文件」 are judged as the rule says, with everyday uses excluded.
- `lib.sh` gains `date_on_calendar`: the dates in changelog-lint, doc-lint and warning records must exist on the calendar.
- `rules-lint.sh`: a number range is no longer taken as a date; history pointers recognise paths in backticks and bare paths; record sections are matched on the whole heading after dropping a trailing parenthetical; item 8 is judged inside fences too; a heading word for an argument section must be followed by punctuation or whitespace.
- `number-name-sync.sh`: inner parenthesised names and the space after a number are removed before comparing (as doc-lint does); half-width parenthesised names after a space in `.md` are recognised; without a kb it prints the reason before exiting 77.
- `history-ordinal-keys.py`: the naming word is looked up before the number is removed; entries written as top-level list items are recognised; entries inside fences are not keyed.
- `link-targets.py`: links with titles, angle brackets and reference-style links are recognised; `%20` is decoded first; Chinese section numerals go up to ninety-nine; a non-link 「X.md 第 N 节」 is judged too, and those whose file cannot be found are listed one by one; a colon or quote between the file name and the section number is not a pointer; zero documents exits 77.
- `doc-lint-fix-names.py`: reads every file before changing any; does not write a file that is not UTF-8 and keeps the original line endings; a short name after a space, an emphasis mark or in half-width parentheses counts as present.
- `code-name-lint.py`: suffixes may be uppercase; a sentence-final `.` does not join; fences remember their opening character and length; HTML comments are tracked across lines. Diff parsing is fixed together with `gate-overlap.py`: prefixes are fixed to `a/` and `b/`, `+++` is recognised only in file headers, quoted paths are unquoted, and a `git` error is reported as cannot-judge.
- Write targets in `gate-overlap.py`: options that take a value are listed per command, and `-t <directory>` and `dd of=` are recognised (changing `.claude/root-entries` can no longer slip past confirmation).
- `duplicate-definitions.py`: singledispatch `@f.register(int)` is not a duplicate definition; definitions with the brace on the next line or a subshell body are recognised.
- `code-length.py`: CRLF and `\r`-only line endings are counted as lines, and the hook blocks CRLF files too.
- `comment-only-change.py`: doctests in block doc comments with a ` * ` prefix and in `~~~` fences count as code; SAFETY comments are found case-insensitively on every comment line; changing `///` to `//!` counts as a code change; CRLF files compare normally; an unknown base exits 3. New `--test-markers`.
- `show-me-test.sh`: test markers are judged by `comment-only-change.py --test-markers`; markers in comments and literals do not count, and `#[tokio::test(…)]`, `#[rstest]` and `#[cfg(all(test, …))]` are recognised.
- `relay-timing-lint.py`: output read in full before relaying (`.read()`, `.splitlines()`, the result of `subprocess.run`, `wait_with_output`) is not judged; aliases, `import time as <alias>`, `time_ns` and child handles not named `child` are recognised.
- `naming-lint.sh`: type paths inside tuple variants split across lines are not taken as enum variants; names like `a_1` are red.
- `root-entries.py`: with a directory-only ignore pattern and the directory absent at the moment, the registered entry is not red; the hook removes snapshots older than one day when it records one.
- `soft-links.py`: symlinks whose names are not UTF-8 are still listed; outside a git repository it does not report a pass.
- `proc.py`: a thread id is mapped to its process before the ancestor check.
- `script-modes.sh`: a relative scope is resolved against the current directory; `fixtures/` at the repository root is not checked.
- `hooks-registered.sh` and `hook-registrations.py`: an unreachable repository root is an error; a command that only mentions the hook's file name, or runs a same-named file elsewhere, is not a registration; `.py` files in the hook directory whose names contain `-` or that declare `# hook-events:` are judged as hooks.

Hooks:
- When the judging script is missing, a hook exits 1 to let the call through and states why, instead of blocking every call (`require_hook_judge_script` in `claude-hook-lib.sh`).
- The 8 hooks that only hand off to python no longer need gawk: `exec_hook_judge` moves into `claude-hook-lib.sh`, and the hook shells source only `preflight.sh` and it.
- `courtesy-phrase.py`: when the state directory cannot be written it lets the call through instead of blocking every remaining call of the turn; the language check before calls also runs inside subagents; technical phrases such as 「理论上限」, 「类型推断」, 「验证码」 and 「路径不存在时」 are no longer taken as speculation or assertion; acknowledgements after list, quote and bold markers are recognised; a source path must be ASCII and contain a letter; more phrasings of duration estimates are recognised.
- `package-family.py`: kana, Cyrillic and the like count as foreign text; camelCase identifiers are removed before counting.
- `borrowed-convention.py`: everyday phrasings such as 「它报错」, 「它说明」, 「对方确认之前」 and 「用户要有」 are not taken as relaying; a borrowing sentence that itself starts with `>` does not count as quoted; a fence right after a colon counts as the original; a sentence folded over two lines is judged joined.
- `message-target.py`: only a suffix shaped like a session number counts as a default session name; a target with `[ref]` that matches nothing on this machine is let through.
- `unanswered-message.py`: a SendMessage rejected by a hook is not a reply; two identical messages sent one after another by the same session count as two.
- `handback-scratch.py`: an explanation word must be in the same clause as the path, and English explanation words match whole words; quoted paths with spaces are recognised.
- Stopped sessions: subagent messages, cross-session notices and local command output no longer count as the user coming back; a compaction summary does not wake it; a halt skill call that failed does not stop it; calling halt inside a subagent does not touch the main session's registration.
- `session-number-title.py`: messages and notices from other sessions are not used for the session title.
- `session-checks.py`: accepts `fork`.
- `root-entry-guard.sh`: the header gains `PreToolUse:MultiEdit`.

What a project with this package installed should know:
- A break-switch environment variable set under `--check`, `--hook` or a normal `proc.py` subcommand exits 2; `code-length.py --hook` therefore blocks every write, so set the variable only in self-tests.
- Files other than `.claude/rules/`, `CLAUDE.md`, agent definitions and skill bodies that rules discipline should scan are registered in `.claude/rules-lint-files`.
- With the missed verdicts fixed, the project's gate directory and documents may turn newly red: bare `wait` that slipped through before, self-references on lines that also held an exemption word, wrong short names in half-width parentheses, and 「第 N 节」 beyond the number of sections.

## 0.0.80 — 2026-12-16

**Fixes after an audit of the skills and scripts: a batch of missed and wrong verdicts is corrected; the gate, decide and halt skills lose their repetition and gain the stages they lacked; a stopped session is no longer held back by the stop hooks; reading registries, Rust lexing, reading I18N, comparing versions and finding local stages each become one shared library. No new rules.**

Rules:
- `communication-discipline.md`, the section on relaying a practice from elsewhere with its source: states that phrases given as examples inside 「」 and backticks are not judged.

Skills:
- `skills/gate/SKILL.md`: the stage table gains the code file length stage; the rows on script modes, local stage discrimination and tool-level gates now state everything the scripts judge; the section on the gate itself being able to fail is replaced by one on what to do after changing a check, which points to `rules/sop-first.md` for building a sample.
- `skills/decide/SKILL.md`: item 2 now says that when a decision touches an invariant in `kb/invariants.md`, the invariant and the check implementing it change in the same commit; three repetitions removed.
- `skills/halt/SKILL.md`: removes an item that repeated step 4.
- `install.sh`: the last line of the skill and agent stubs becomes one sentence saying not to copy the body there. Stubs already laid down need not be laid again.

Missed and wrong verdicts:
- `doc-lint.sh`: a fence preceded by a tab is recognised; an unclosed fence in one file no longer skews the next; the invariant-number check skips the history section and only takes table rows at the start of a line; excluded paths starting with `./` take effect; the project root may be a relative path; when a registered short name contains another number, the inner parenthesis is removed even with a space before it.
- `doc-lint-fix-names.py`: reference boundaries match doc-lint; a number preceded by `/` or directly followed by `-` or `.` is not filled in but listed for manual editing, exit code 1.
- `borrowed-convention.py`: sentence-ending punctuation inside quotes and backticks does not split a sentence, and phrases given as examples inside them are not judged.
- `courtesy-phrase.py`: judges only the reply of the current turn; a turn without text no longer falls back to the previous one; a stopped session is not judged at stop. `unanswered-message.py` likewise does not judge a stopped session.
- `message-target.py`: the default name of a stopped session is recognised when its working directory name contains `-`.
- `show-me-test.sh`: a test marker written inside a string does not count as a test.
- `shell-lint.sh`: `# shell-lint:bytes-ok` without a reason is red.
- `script-modes.sh`: hooks under `githooks/` must be `100755` too; files can be passed directly, and in the package's own repository `gate.sh` also passes it `install.sh`.
- `code-length.py`, `source-files.py`: scripts at the repository root are covered; raw C strings (`cr#"…"#`) are read as strings.
- `env.sh`: a missing python3 or GNU awk is reported first instead of breaking while `lib.sh` is loaded.
- `i18n-sync.sh`: the comparison ignores `__pycache__`, so a bytecode cache left on the machine no longer makes `gate.sh --staged` falsely red.

Duplicate scripts merged:
- `registry-table.py` (new): reads registries of the form "one entry per line, reason after `#`" and `.claude/kb-directories`; used by `root-entries.py`, `soft-links.py`, `evidence-exclude.py`, `code-name-lint.py`, `doc-lint-fix-names.py` and `number-name-sync.sh`.
- `rust-lexer.py` (new): recognises comments, strings and character literals in Rust and WGSL; used by `code-length.py`, `comment-only-change.py` and `relay-timing-lint.py`.
- `lib.sh`: adds `exec_hook_judge` (shared by the seven hook shells that only forward JSON), `package_i18n_value` (the only place the shell side reads I18N), `newer_than` (version comparison) and `local_stage_files` (finding local stages).
- `preflight.py`: adds `nested_gate_stages_in`, used by `gate-overlap.py` and `preflight-lint.py`.
- `session-transcript.py`: adds `halted`, `is_direct_user_input`, `prompt_text` and `already_shown`, shared by the stop hooks and `halt-registration.py`.
- `comment-only-change.py`, `doc-lint-fix-names.py`: break switches are checked in the selftest through `break-switch-selftest.py`; an unknown switch value exits 2.
- `selftest-gate-decisions.sh` (new): the cases for `gate.sh`'s decision logic are split out of `selftest.sh`; the places in `selftest.sh` that copy a minimal package become functions, and single-switch cases that repeated the scripts' own selftests are removed.
- Fixtures for the above: `fencetab`, `fenceacross`, `invhistok`, `excldot` and `innernamespace` under `fixtures/doc-lint/`, `fixtures/shell-lint/bytecutnoreason`; the rest are in the scripts' own selftests.

## 0.0.79 — 2026-12-14

**Two new communication rules, "Replies and messages are written in the package's language" and "Relaying someone else's conclusion carries its source"; "Verify a guess before answering" now also covers assertions about the current state and duration estimates; a hand-typed command that judges by the exit code of a pipeline ending in `tail`, `head` or `sed` is refused before it runs; doc-lint no longer judges words quoted in 「」 in `.md` files outside kb and the rule texts; hooks can be dispatched through a project's combined entry.**

Rules:
- `communication-discipline.md` "Verify a guess before answering": a sentence asserting the current state carries its source on the same line, a sentence estimating how long something still takes carries what it was computed from, and what cannot be given carries `未验证：`; judged by `courtesy-phrase-check.sh` with `ASSERTION_PHRASES`, `ASSERTION_EVIDENCE`, `DURATION_ESTIMATE` and `DURATION_BASIS`.
- `communication-discipline.md`: new section "Replies and messages are written in the package's language": replies, remarks between tool calls, prompts to subagents and messages to other sessions are written in the package's language; `courtesy-phrase-check.sh` judges at stop and before every tool call, `borrowed-convention-guard.sh` before a subagent is dispatched and before SendMessage, both by `other_language_lines` in `package-family.py`.
- `communication-discipline.md`: new section "Relaying someone else's conclusion carries its source": relaying a subagent's or another session's conclusion states the source in the same sentence, and the user's words are quoted verbatim in 「」; judged by `borrowed-convention-guard.sh` with `RELAY_PHRASES` and `USER_RELAY_PHRASES`.
- `command-safety.md` "The exit code of a pipeline is not the one you want": commands typed by hand are refused before they run by `pattern-process-guard.sh`, by `PIPE_INTO_RELAY_FILTER` in `pattern-process.py`; a command containing `pipefail` or `PIPESTATUS` is not judged.
- `writing-discipline.md`, `design-doc-discipline.md`: in `.md` files outside kb and the rule texts, words copied verbatim inside 「」 are not judged by doc-lint.
- `preflight-discipline.md`: a Rust harness split into `<name>/main.rs` under a registered directory counts its `main.rs` as a script of that level; the other module files beside it do not count.

Scripts and gate:
- `pattern-process.py` (new): the judging of `pattern-process-guard.sh` moves here; the hook only forwards the hook JSON and carries the selftest, and a project that merges several hooks into one entry can import it directly; new judging of the exit code of a pipeline's last stage, break switch `no-pipe-exit`, 12 new fixtures (`fixtures/pattern-process-guard/pipe*`); the judging branch of the hook sources only `preflight.sh`.
- `courtesy-phrase.py`, `claude-hooks/courtesy-phrase-check.sh`: adds assertions about the current state, duration estimates and the language check; the hook is now also on PreToolUse (matcher `*`), header `# hook-events: Stop SubagentStop PreToolUse`. **Projects that installed the package must add this PreToolUse registration to `.claude/settings.json`**; the form is in the hook's header.
- `borrowed-convention.py`: adds judging of relayed conclusions and of language.
- `package-family.py`: adds `other_language_lines` and `language_name`.
- `session-transcript.py`: adds `lines_from_end` (reads backwards from the end of the file) and `current_turn_assistant_texts` (the replies and remarks after the most recent user prompt).
- `hooks-registered.sh`: understands sub-checks dispatched by a combined entry (the sub-check writes `# hook-dispatched-by:`, the entry writes `# hook-dispatches:`); a sub-check counts as registered only when the entry is registered, names it, and is hooked on every event it declares; when a project entry names a hook from the installed copy, the entry's registrations count as that hook's; new break switches `dispatch-unchecked`, `package-dispatch-ignored`, `own-registrations-ignored`.
- `stage-selftest.sh`: `--item <stage>:<sample>` feeds only the named samples, `--list-items` lists the samples that can be named; new break switches `item-sample-feeds-whole-stage`, `item-sample-name-unchecked`.
- `lib.sh`: adds `worktree_unchanged_since`, so a long stage started outside `gate.sh` can also compare the work-tree fingerprint at start and end; `gate.sh`'s stage "work tree did not change during the run" now uses it and lists each changed file when red.
- `doc-lint.sh`: in `.md` files outside kb and the rule texts, words inside 「」 are not compared against the history-statement and style word lists; break switch `quote-blind`, fixtures `quotedok` and `quotedred`.
- `preflight-lint.py`: `<name>/main.rs` under a registered directory is judged as a script; break switch `split-rust-entries`, fixtures `split-rust-main` and `split-rust-main-green`.
- `preflight.py`: the display path is not computed when all conditions hold, saving two git calls each time.
- `root-entries.py`: adds `judge_hook_input` for a combined entry to call in the same process; does not load `gate-overlap.py` when the Bash command does not mention the registry's file name. The judging branch of `root-entry-guard.sh` sources only `preflight.sh`.
- `break-switch-selftest.py`: the selftests of all switches start together and are collected one by one in switch-table order; a mismatch in the number collected turns the whole check red.
- `proc.py`: the outer hard timeout of the wait-timeout item in the selftest drops from 10 seconds to 3.
- `selftest.sh`, `selftest-repository-gates.sh`: cases for all of the above and must-be-red cases for the break switches; the sample settings add the PreToolUse registration of courtesy-phrase-check.

## 0.0.78 — 2026-11-30

**A stopped session is taken off other sessions' session list and returns when the user types directly, done by the new hook `halt-registration.sh`; after stopping, a message from another session gets only the line 「已经终止，残留任务你接受」; doc-lint, hooks-registered and selftest get faster.**

Skills:
- `skills/halt/SKILL.md`: step 2 now answers a message from another session with one SendMessage carrying 「已经终止，残留任务你接受」 and a reply of that line only; messages from sub-agents or the task service and completion notices from background tasks get that line as the reply and no tool call; a new section "Session list" points to `halt-registration.sh`.

Scripts and gates:
- `halt-registration.py` (new) and `claude-hooks/halt-registration.sh` (new): on UserPromptSubmit and PreToolUse for Skill. When the halt skill is called or `/halt` is typed, the session's registration in `$CLAUDE_CONFIG_DIR/sessions` is moved to `halted-sessions/` as a backup; on direct user input it is moved back, while messages from other sessions and task notices do not count; when the process has exited, procStart does not match, or the registration was already written back, only the backup is removed. Never exits 2.
- `doc-lint.sh`: per-file checks are dispatched in chunks cut by byte size, with the job count the smaller of `nproc` and the cgroup CPU quota; each file is read once for the history section, fences, body and date lines; today and the lower bound for date checks are computed once; new break switch `worker-exit`.
- `lib.sh`: new `date_range_reason`, which checks a date range without starting a process.
- `hooks-registered.sh`: with `HOOKS_REGISTERED_SELFTEST_CACHE` set, hook self-tests are cached by content hash and `--prime-selftest-cache` warms the cache; for `selftest.sh` only.
- `selftest.sh`: parallel fixtures wait only for their own pids; cases in the gate-verdict section are dispatched first and judged later, with cases sharing a directory run serially per `scripted_shared_directories`; two new cases for halt-registration. The sample settings in `selftest-repository-gates.sh` register halt-registration.
- `preflight-lint.py`: `halt-registration.py` added to the list of scripts that load `break-switch-selftest.py`.

## 0.0.77 — 2026-11-26

**A full-repository `doc-lint.sh` run on a large kb drops from 616 s to 42 s; two false hits are fixed (numbers inside inline backticks, and short names that contain another number); the session checks around compaction gain the before-compaction half.**

Rules:
- `kb-discipline.md` item 5: two new bullets: a number inside inline backticks counts as a citation only when it is the last word of that span, with its short name after the closing backtick, and a number in the middle of a span (a path, a verbatim quotation) is not judged; when a registered short name contains another number, the citation may give that inner number a short name or not.
- `communication-discipline.md` "Checks after session start and after compaction": the hook runs on PreCompact and SessionStart; before compaction it writes one sentence into the summary instructions saying the summary is written in this package's language; the alignment prompt after compaction opens with a paragraph of its own requiring this package's language from the very next reply.

Scripts and gates:
- `doc-lint.sh`: the segment "references to undefined invariant numbers" goes from one grep per line to two awk passes, cutting single-thread time to a quarter; the per-file checks are split into consecutive chunks run in parallel (default `nproc`, at most 32, `DOC_LINT_JOBS=1` for single-thread) with output byte-identical to the single-thread run; the number comparison strips the inner "number（short name）" parentheses from a short name before comparing, and numbers in the middle of an inline backtick span are not judged.
- `doc-lint-fix-names.py`: a number in the middle of a backtick span is no longer listed as unfixable, in line with `doc-lint.sh`.
- `fixtures/doc-lint/`: new samples `nestedname` (short name containing a number, number mid-backtick: passes) and `backtickend` (bare number ending a backtick span: red).
- `claude-hooks/session-checks.sh`, `session-checks.py`: new PreCompact path and the prompts before and after compaction; the sample settings in `selftest-repository-gates.sh` register PreCompact.

## 0.0.76 — 2026-11-22

**A new rule "A code file is at most 2000 lines", blocked before the write by the hook `code-length-guard.sh` and backstopped before commit by the gate stage "代码文件长度"; `naming-lint` fixes a false hit on the byte-string prefix.**

Rules:
- `code-discipline.md`: new section "A code file is at most 2000 lines": a `.rs`, `.py`, `.sh` or `.wgsl` file is at most 2000 lines not counting comments; blank lines count, lines holding only comments do not, and `//` or `#` inside strings and heredocs counts as code; over the limit, split by responsibility; there are no exemptions, and a file already over the limit may only get shorter.

Scripts and gate:
- `code-length.py` (new): the gate stage "代码文件长度" scans the whole repository (which directories it scans is set by `source-files.py`) and reports each file over the limit as red; `--hook` serves the hook.
- `claude-hooks/code-length-guard.sh` (new): hooked on `PreToolUse` for Write, Edit and MultiEdit; it refuses a write that leaves the file over 2000 lines and longer than before; shortening a file already over the limit passes.
- `source-files.py`: new `is_walked_relative_path`, which a hook looking at one file at a time uses to tell whether that file is in the range the whole-repository scan covers.
- `selftest.sh`: the cases for repository-level gates and hooks move into `selftest-repository-gates.sh`, which `selftest.sh` sources in place; the run order is unchanged.
- `naming-lint.sh`: the prefix `b` of a byte string `b"x"` was taken as a name; it is now dropped, as for a byte character `b'x'`.

## 0.0.75 — 2026-11-18

**A new rule "Verify a guess before answering", judged by the stop hook `courtesy-phrase-check.sh`; a new hook `session-checks.sh` (checks at session start, resume, clear and after compaction); when a session number collides with another running session, the session that started later changes its number.**

Rules:
- `communication-discipline.md`: new section "Verify a guess before answering": when a reply contains the wording of a guess ("可能是", "应该是", "大概", "我记得" and the like) or wording that labels itself unverified ("推测", "推论", "这是推的", "没核实" and the like), verify first and rewrite it as a conclusion with its evidence; what cannot be verified carries `未验证：<why it cannot be verified>` on the same line, with a reason of at least 4 characters.
- `communication-discipline.md`: new section "Checks at session start and after compaction": after compaction an alignment note is added; the items a project wants checked are registered under `.claude/session-checks/`; an item that could not be checked does not block and leaves one record line.
- `communication-discipline.md`, "Session titles start with the session number": gains "When the number is already held by another running session, the session that started later changes its number; the one that started earlier keeps it."

Scripts and gate:
- `courtesy-phrase.py`, `claude-hooks/courtesy-phrase-check.sh`: a new word list `SPECULATION_PHRASES`; a hit in the last reply on a line without `未验证：` blocks the stop. It judges the same reply as the pleasantries check, so it lives in the same hook and the registration is unchanged. New break switches `speculation-ignored` and `unverified-mark-ignored`. The word list was compared against the final replies in the 40 most recent session transcripts of the consuming project, and several false hits were removed ("八成" as a fraction, "原估计是", "按理解", "说不准确", and "可能在" stating a risk).
- `claude-hooks/session-checks.sh` and `session-checks.py` (new): hooked on `SessionStart`, report only; when the project has `.claude/session-checks/`, `hooks-registered.sh` calls its `--check-items` to judge each item's header, executable bit and `--selftest`.
- `session-number-title.py`: the number from the default name, the title or the state directory was not compared with the numbers other sessions hold, so two running sessions could carry the same number; now, when another session holds the same number and started earlier (by the registered `startedAt`; on a tie or a missing value, by session ID), this session takes the number computed from its session ID. New break switch `taken-number-kept`.

## 0.0.74 — 2026-11-16

**Rules and standard texts condensed and de-duplicated: eight rules, the gate skill, the decide skill, `CLAUDE.md` and the README; a new hook `message-target-guard.sh` (look for other sessions only among the running ones); kb numbers and short names are judged per language; several gate stages are faster.**

Rules:
- Condensed `command-safety.md`, `communication-discipline.md`, `kb-discipline.md`, `sop-first.md`, `show-me-test.md`, `rules-discipline.md`, `writing-discipline.md` and `design-doc-discipline.md`: what repeats the script headers ("how it judges, what it cannot recognise, how to register") is dropped; the body keeps only criteria, steps, thresholds, exemption markers and one line "judged by …". Clause 7 of `rules-discipline.md` now points at clause 1 of `kb-discipline.md` for the position-reference criteria. The eight files go from about 54 KB to 35 KB in the Chinese edition.
- `communication-discipline.md`: new section "Look for other sessions only among the running ones"; the section "Scope and exceptions" is removed and its sentence moved to the top; "The session title starts with the number" gains the prompt-derived title.
- `kb-discipline.md`: the list of position references is complete; clause 5 gains "kb with translations: numbers and short names are judged per language"; clause 8 takes the ordinal within the same `##` section, `### date` and named item.
- `rules-discipline.md`: "What the gate judges" now lists the project `CLAUDE.md`, agent definitions and skill bodies that `rules-lint.sh` actually scans.
- `skills/gate/SKILL.md`: the stage table gains a "Rule" column and details point at the rules; the four stages that run only in the SOP repository are a separate table. The README is de-duplicated and links the three editions.

Scripts and gate:
- `claude-hooks/message-target-guard.sh` and `message-target.py` (new): judged before SendMessage; a recipient that looks like a session name while no running session on this machine matches it is rejected; hooked on `PreToolUse`.
- `doc-lint.sh`, `number-name-sync.sh`, `doc-lint-fix-names.py`, `package-family.py`: kb files are grouped by language suffix (`.zh.md`, `.en.md`, `.ja.md`) and the registration and citations of a number are judged within each language; three new fixture sets.
- `session-number-title.py`: a title that has no text yet is derived from the start of the prompt.
- `gate-lint.sh`, `history-ordinal.sh`, `script-modes.sh`, `relay-timing-lint.py`: files and lines that cannot match are filtered literally before the regular expressions and line-by-line scans. `hooks-registered.sh`: the hook self-tests start in parallel and exit codes are collected in start order; an incomplete collection is red.
- The header of `shell-lint.sh` says "ten checks".

## 0.0.73 — 2026-11-13

**Two new hooks: the session title starts with the session number on startup and resume (`session-number-title.sh`), and before stopping the messages other sessions sent are checked for an answer (`unanswered-message-check.sh`). stage-selftest feeds cases in parallel. naming-lint fixes two false positives.**

Rules:
- `communication-discipline.md`: new section "Before stopping, check the messages other sessions sent": each one is either answered or has a line "no reply to <session name>: <reason>" in the reply; a notice with no session name whose sender is unknown does not count.
- `communication-discipline.md`: new section "Session titles start with the session number": the title reads `(number) title`, the number taken from the default name `<directory name>-<number>`; when it cannot be read, one is computed from the session ID, skipping numbers other sessions use.

Scripts and gate:
- `claude-hooks/unanswered-message-check.sh` and `unanswered-message.py` (new): at stop, list messages neither answered nor declined with a "no reply to" line; the same list is blocked only once; on `Stop`.
- `claude-hooks/session-number-title.sh` and `session-number-title.py` (new): on `SessionStart` (startup, resume, fork) write the number; on `UserPromptSubmit` put back a removed number and fill in the generated title; a title the user chose only gets the number. Never exits 2.
- `session-transcript.py`: the code that reads hook input and records the fingerprint of the last block moved here, shared by `courtesy-phrase.py` and `unanswered-message.py`.
- `stage-selftest.sh`: cases are fed in parallel by default (`--jobs`, or `STAGE_SELFTEST_JOBS`, else nproc); results are read back in registration order and a dispatch/collect mismatch turns the whole stage red; stages whose cases cannot run at once write `# stage-selftest: serial <reason>`; new break switch `lose-one-result`.
- `naming-lint.sh`: the `b` prefix of a byte literal `b'x'` is not judged; a leading `a` followed by more parts is the English article and is not judged.
- `selftest.sh`: wires in the cases and break switches for the items above.

## 0.0.72 — 2026-11-11

**This package keeps only rules a check judges: six rule files with no check, and the review-only sections of the others, move out of the package into the project. "No pleasantries" in the communication rule is now judged by the stop hook `courtesy-phrase-check.sh`. shell-lint S5 judges the unguarded segment on the joining line. The code-name check gains `⇒` and dated status sentences. rules-lint gains "the body names nothing belonging to one consumer".**

Rules:
- Removed `evidence-discipline.md`, `engineering-philosophy.md`, `machine-first.md`, `test-discipline.md`, `verify-before-claiming.md` and `session-wrapup.md`. Their sections that a check judges moved into the rules that stay: the sections on timing segments inside the process under test and on every break switch going red went to `show-me-test.md`; the sections on keeping the output of a command you draw a conclusion from, and on a subagent deleting its own build directories and repository copies before handing back, went to `command-safety.md`; the section on relaying another place's convention with its source went to `communication-discipline.md`.
- `sop-first.md`, "Boundary": a rule that cannot become a check does not enter this package and goes to the project's `.claude/rules/`; every section of a rule here names the script or hook that judges it.
- `communication-discipline.md`: keeps only "No pleasantries" (judged by the stop hook) and the section on relaying a convention (judged by the hook before dispatch).
- `pushback-discipline.md`: retitled "Warning records"; keeps only the format of the warning file.
- `command-safety.md`: when an `rm -rf` path is joined from several variables, every segment on the joining line carries a `${name:?}` guard.
- `rules-discipline.md` item 8, `kb-discipline.md` item 8 and `writing-discipline.md`: each states which script judges which half.
- `code-discipline.md`, `design-doc-discipline.md`, `show-me-test.md` and `writing-discipline.md`: sections that rest on review moved out of the package.
- `CLAUDE.md` in all three languages and the project template: nine rules stay loaded through `@`; `code-discipline.md` and `preflight-discipline.md` are read once before writing code or scripts; changes to rules and scripts are synced to the consumer project's copy without waiting for a release.

Scripts and gates:
- `claude-hooks/courtesy-phrase-check.sh` and `courtesy-phrase.py` (new): at stop, judges whether the last reply of the turn contains a pleasantry from the word list; if so it blocks the stop and requires a rewrite, once per reply. Registered on `Stop` and `SubagentStop`.
- `shell-lint.sh`: for a joined variable, S5 now judges the joining line and goes red when any expansion on it lacks `${name:?}`.
- `code-name-lint.py`: new checks for `⇒` used as a conjunction (table rows and backticks are not judged) and for kb sentences where a date is followed by a status label and a colon; new break switches `arrow-ignored` and `dated-status-ignored`.
- `rules-lint.sh`: new check "belongs to a consumer": the name of the consuming project, and a concrete numbered file name in the gate directory; only this package's own rules are judged.
- `selftest.sh`: cases and break switches for the items above.
- Ways out and file headers in scripts and hooks that pointed at the removed rules now point at the rules that stay.

## 0.0.71 — 2026-11-11

**New rule "Communication discipline" (terse conversation, no pleasantries, no softening a judgment to spare feelings) and new skill `halt`. shell-lint gains S9 (a space inside a prefix-removal pattern on `$*` or `$@`) and S10 (cutting by bytes into output people read), and judges `rm -rf` on joined variables. gate-lint gains "skip counts list their entries". New optional hook `discarded-output-count-check.sh`. Several additions to the test and verify-before-claiming rules.**

Rules:
- `communication-discipline.md` (new): conversation from an agent to the user and between agents leads with the conclusion, has no pleasantries, does not soften judgments and does not restate; before asking the user to decide, the scope words in the question are checked on the spot. Wired into `CLAUDE.md` in all three languages and into the project template.
- `command-safety.md`: new sections "Prefix and suffix removal on `$*` and `$@` happens once per parameter" and "Cut text shown to people by characters, not bytes"; an `rm -rf` path joined from several variables is written as the literal absolute path; every way of handling that a detecting tool's reminder offers comes with a runnable command.
- `show-me-test.md`: entries not recorded, skipped or discarded go into the log one by one; states that `gate-lint.sh` judges one half of this.
- `test-discipline.md`: a before-and-after comparison fails when either side is empty; new sections on self-test cells giving the same verdict alone as in the full run, and on adding back what this process already holds when checking a resource; every probe count also reports its denominator.
- `verify-before-claiming.md`: new section "A command you draw a conclusion from keeps its output"; for a cancelled or interrupted run, ✓ lines already in the log are not the outcome.

Scripts and gates:
- `shell-lint.sh`: new S9 and S10; S5 also judges a variable joined from several variables; S4 no longer flags git undo commands written as data inside a here-doc (one fed to a shell is still judged).
- `gate-lint.sh`: new check "skip counts list their entries" with the exemption marker `# gate-lint:skip-listed <reason>`; new break switch `item-blind`.
- `claude-hooks/discarded-output-count-check.sh` (new, registration optional): when a Bash command discards output and also judges a count or emptiness, it records the hit and reminds; it does not refuse.
- `lib.sh`: new `clip_text`; failure lines in `doc-lint.sh` and `shell-lint.sh` are cut with it.
- `doc-lint.sh`: the example number in the way out for self-reference is now the generic `D1（数据可移动性）`.
- `selftest.sh`: cases and break switches for the items above.
- `skills/halt/SKILL.md` (new): when the user asks to stop, stop everything and wait for direct user input.

## 0.0.70 — 2026-11-07

**One new gate stage: no symbolic links in the repository (stage "Symbolic links", exemptions registered in `.claude/soft-link-exempt`). New rules: when something goes wrong, first look for another agent that owns that area; a check with no outcome yet is not reported as passed; the way out a gate prints must itself pass the other gates. doc-lint picks its criteria per file suffix in mixed-language projects; the code-name check honours names declared on the same page.**

Rules:
- `command-safety.md`: new sections "No symbolic links in the repository" and "When you hit a problem, first look for another agent that owns that area"; the opening list now says `gate.sh` stage "Symbolic links" judges symlinks.
- `verify-before-claiming.md`: new section "A check with no outcome yet is not written up as passed".
- `sop-first.md`: "Every rejection must give a next step" gains a paragraph "The way out must itself pass the other gates".
- `session-wrapup.md` item 4: when the gate is red on files this round did not change, follow that section of `command-safety.md` to find the agent that owns them.
- `writing-discipline.md`: a term a `.md` declares itself with `<!-- doc-lint:not-numbers … -->` is not judged within that file.

Scripts and gate:
- `soft-links.py` (new): gate stage "Symbolic links". Scans symlinks under the project root (tracked, untracked, ignored) and index entries with mode `120000`, listing every unregistered one; under `gate.sh --staged` it also scans the source repository's working tree; a malformed or duplicated exemption line, or a registered path that is not a symlink, is red.
- `doc-lint.sh`: files named `.en.md`, `.ja.md`, `.zh.md` use that language's history heading and word list, the rest follow the package language; the Japanese position word 「上記」 no longer matches inside 「以上記」; the translationese list only fires on 进行 / 予以 / 加以 followed by a verb character, and the archaic 「是故」 no longer matches 「是故障」.
- `code-name-lint.py`: a term a `.md` declares itself passes within that file only, other files are still judged; new break switch `file-declarations-ignored`.
- `gate.sh`, `skills/gate/SKILL.md`: wire in the "Symbolic links" stage.
- `selftest.sh`: adds 9 symlink cases, the mixed-language history samples and the per-page declaration case.
- Three gate-lint / shell-lint samples had only their comment wording changed; verdicts are unchanged.

## 0.0.69 — 2026-11-03

**Three new checks: the same name defined twice in one scope, code names in newly added text, and dispatch prompts that borrow another place's convention without a source; no new files or directories at the project root (a hook plus a gate stage); the few singlefs-only items move out of the shared rules: the workspace lock, the cargo prefix registry, how to stop a systemd service, the artifact-line pointer, and the premise that concurrent interleavings are decided exhaustively.**

Rules:
- `command-safety.md`: new section "Create no new files or directories at the project root": when one is really needed, ask the user first, and once they agree register one line `<name>  # reason` in `.claude/root-entries` at the project root before creating it.
- `code-discipline.md`: the "Names" table gains a row "One definition per name per scope"; "Which half the gate handles" gains the matching row.
- `writing-discipline.md`, "No abbreviations, no code names": states what the gate stage "代号" judges and does not judge; a project's own numbering systems are registered in `.claude/code-names`.
- `verify-before-claiming.md`: new section "Relaying another place's convention carries its source or its original words"; "Which half the gate handles" states that the hook `borrowed-convention-guard.sh` judges it.
- Removed: the workspace-lock item in item 4 of `session-wrapup.md`; from `command-safety.md`, the cargo prefix registry paragraph, the lines on reading back `systemctl` and `cgroup.procs` (the sentence "a state-changing command reads the state back" stays), the half-sentence "heavy work gets its own ceiling from memory and devices", and "verdict store" in an example; from `evidence-discipline.md` "Quote the artifact line whole", the paragraph on the one-line pointer after archiving and `.claude/product-line-prefixes`; from `machine-first.md`, Premise 2 "concurrent interleavings can now be decided exhaustively" and its row in the withdrawal table. Only singlefs uses these; they moved into singlefs's local rules.

Scripts and gate:
- `duplicate-definitions.py` (new): gate stage "同名定义". For `.py`, ast finds the same def / async def / class name twice in a module, class body or function body (setter, getter, deleter, register and overload pass); for `.sh`, the same function name defined twice at column 0 in one file; exemption `# duplicate-definitions:allow <reason>`; 4 breakage switches.
- `code-name-lint.py` (new): gate stage "代号". Judges only `.md` lines added relative to the diff base, for two shapes: digits followed by one lowercase letter, and two uppercase letters followed by two digits; backticks, fences, HTML comments, links, web addresses and references to numbered steps are not judged; projects register `.claude/code-names`; 7 breakage switches.
- `borrowed-convention.py` and the hook `claude-hooks/borrowed-convention-guard.sh` (new): on PreToolUse for Agent, Task and SendMessage, a borrowing sentence with no `path:line`, no quotation of the original, and no "path plus function name" in that sentence is refused; 4 breakage switches.
- `root-entries.py` and the hook `claude-hooks/root-entry-guard.sh` (new): the gate stage "项目根的新条目" judges that every root entry added relative to the base is registered; the hook refuses Write, Edit and NotebookEdit into an unregistered new root entry, asks the user before the registry is changed, and reports unregistered entries a Bash command left behind.
- `source-files.py` (new): how to walk the repository's source files and which repository to judge when none is given, shared by `relay-timing-lint.py` and `duplicate-definitions.py`; `relay-timing-lint.py` now calls it, with unchanged output.
- `break-switch-selftest.py` (new): the selftest ending shared by python gates and hooks: turn each breakage switch on in turn and check it goes red on the sample it names.
- `check.sh`: the cargo prefix registry (`.claude/cargo-command-prefix`) is gone; cargo starts directly; `gate.sh --staged` no longer checks that registry, and `lib.sh` drops its constant.
- `show-me-test.sh`: the remedy on refusal no longer gives "on-disk format" and "crash recovery" as examples; it says "touches a project invariant" and "only verifiable with an environment up".
- `stage-selftest.sh`, `i18n-sync.sh`, `selftest.sh`: copying samples uses `cp -dR --preserve=timestamps,links`, not preserving permissions (preserving them fails on an NFS-shared tree).
- `skills/gate/SKILL.md`: the table gains the stages "项目根的新条目", "同名定义" and "代号"; the reach of "转发计时" becomes the whole repository.
- `selftest.sh`: samples for all of the above; the 8 cargo prefix cases are removed.

## 0.0.68 — 2026-10-31

**Five new rules: build tests under real conditions, every breakage switch must go red, one change changes every related piece of code and configuration, settle a stopped sub-agent's changes and who takes over, name background and script tasks clearly; `shell-lint.sh` adds S8 (judging whether a file under `/proc`, `/sys` or cgroupfs is empty by its size); `check.sh` runs clippy once per feature combination.**

Rules:
- `test-discipline.md`: new sections "Test under real conditions; do not invent conditions that cannot be reached" and "Every breakage switch must go red".
- `code-discipline.md`: new section "One change changes every related piece of code and configuration" (local configuration and settings a program writes into the system at run time count too).
- `command-safety.md`, the section on background tasks and sub-agents: two new items — after stopping a sub-agent, settle its changes and who takes over its unfinished work on the spot; name background and script tasks in the language used with the user, saying what each is and which job it waits for, with no two running tasks sharing a name.
- `command-safety.md`: new sections "Put the sample processes a harness starts into their own process group" and "Judge whether a file under `/proc`, `/sys` or cgroupfs is empty by reading its content"; after `systemctl stop`, read back the output of `is-active` and the content of `cgroup.procs`; the word after `coproc` is also a command position.
- `session-wrapup.md`: new item — before clearing the index, check whether it holds anything someone else staged, and clear only your own paths.

Scripts and gate:
- `shell-lint.sh`: new S8 — `[ -s ]`, `stat`'s `%s`, and `find`'s `-size` and `-empty` applied to a path starting with `/proc/` or `/sys/`, or named `cgroup.<name>`, go red; S3 recognises `pgrep -f` after `coproc`.
- `check.sh`: clippy runs once per feature combination the project registers (`.claude/clippy-feature-combinations`; without the registry, two runs: no features and `--all-features`); breakage switch `CHECK_BREAK=single-clippy-pass`. `gate.sh --staged` checks the temporary tree has that registry.
- `gate-lint.sh`: `✗` and `✓` count only at the start of the printed line; breakage switch `GATE_LINT_BREAK=anywhere-mark`.
- `doc-lint.sh`: the K path recognises the project's registered read-once local rules; breakage switch `DOC_LINT_BREAK=read-once-copy-only`.
- `claude-hooks/pattern-process-guard.sh`: when it cannot judge (input not JSON, extracting the command fails, the criterion fails) it exits 1, and when run conditions are unmet it exits 78; both let the command run and leave a line saying the command was not judged.
- `selftest.sh`: wires in the new samples and breakage switches above.

## 0.0.67 — 2026-10-18

**Withdraw `test-script-discipline.md` (added in 0.0.63) and the three rules added in 0.0.64 and 0.0.66; `evidence-discipline.md` gains "once an artifact is archived out of the working tree, the prose carries a one-line pointer"; reading the frozen-evidence list becomes the shared library `evidence-exclude.py`; `history-ordinal.sh` reports not-implemented in non-Chinese repositories; `stage-selftest.sh` stage names drop `.sh` everywhere; `push-all.sh` pushes to the remote master tracks; selftest samples missing `expect` or `exit=` go red**

Rules:
- Delete `rules/test-script-discipline.md`; `CLAUDE.md` and `templates/CLAUDE.project.md` no longer reference it.
- `code-discipline.md`: delete the section "After fixing a bug, search the whole repository hard for places with similar logic or code" and its row in "Which half the gate handles".
- `sop-first.md`: delete the section on looking for an existing verification rig or test entry point before adding one.
- `test-discipline.md`: delete the three items on pinning controls per cell, stating per cell which formal run carries the control, and matching formal runs across the pre-registration, the unit tests and the replay, plus their two entries in "Which half the gate handles".
- `evidence-discipline.md` "Quote an artifact by copying the line whole": new item — once the artifact is archived out of the working tree, the line in the prose becomes a one-line pointer `artifact line: git show <commit>:<path> line N (name=<name>)`, and the line it points at must start with a prefix registered in `.claude/product-line-prefixes` at the project root; the project hooks this check up in its registered gate-stage directory and records it in the debt table until then.

Scripts and the gate:
- `evidence-exclude.py` (new): the only place that reads the frozen-evidence directories registered in `.claude/doc-lint-exclude`; `link-targets.py`, `number-name-sync.sh` and `relay-timing-lint.py` each kept a copy whose trailing-slash handling had diverged, and all three now call it. `preflight-lint.py` registers it as a library.
- `history-ordinal.sh`: when the package language is not Chinese it reports not-implemented and exits 77 instead of reporting "no collisions"; `HISTORY_ORDINAL_LANG` exists only to pin the sample language in selftests. The skip sentence for this stage in `gate.sh` is rewritten to match.
- `gate.sh`: refuse when `GATE_STAGED_TREE` is set without `--staged`; when checking whether another `--staged` run is alive, confirm that process's command line really contains `gate.sh`, and treat a reused process number as a leftover.
- `stage-selftest.sh`: stage names drop `.sh` in both layouts (`--item` still accepts `.sh`, and several names separated by whitespace in one value count as separate stages); a name collision between the flat and nested layouts goes red; an `expect` without `exit=<number>` is an error instead of being read as exit 0.
- `selftest.sh`, `claude-hooks/pattern-process-guard.sh`: a sample missing `expect`, or with a non-numeric `exit=`, goes red; `selftest.sh` adds `rules/`, `CLAUDE.md`, `GLOSSARY.md` and `.gitignore` to its admission inputs.
- `push-all.sh`: push to the remote that master tracks (origin when no tracking is set); a missing remote goes red during verification, not at push time.
- `i18n-sync.sh`: the shared set gains `.claude/abbreviations`, `.claude/settings.json` and `.claude/rules-lint-exclude`.
- `number-name-sync.sh`: before comparing short names, normalize them the way `doc-lint.sh` does (drop `*`, `` ` `` and extra whitespace); `NUMBER_NAME_SYNC_VERBOSE=1` lists every mismatch.
- `naming-lint.sh`: list each path registered in `.claude/naming-sweep-exclude` that has not been swept yet.
- `doc-lint.sh`: the GLOSSARY description column splits on `<br>`, `<br/>` and `<br />` alike.
- `rules-lint.sh`: also recognize a consequence that follows 「否则」 or 「不然」 after a comma.

## 0.0.66 — 2026-10-15

**Fix baseline fallthrough bug in `diff_base` after gate pass, eliminate visual false alarm on `inputs-unchanged`; share and guard `.gitignore` across translations; clean up exit code and exclusion list verification in `naming-lint` when no `.rs` files exist; harden argument parsing in `bump.sh`; add built-in selftest to `pattern-process-guard`; eliminate Python bytecode and dead variables**

Rules:
- `code-discipline.md`: new section "After fixing a bug, search the whole repository hard for places with similar logic or code" — split the defect into a code form and a logic form, search the whole repository, judge every hit, fix similar places in the same change each with a red-first test, and state in the commit message what was searched and the hit and fix counts; "Which half the gate handles" lists it as review.

Scripts and Gate:
- `lib.sh`: fix `diff_base` vulnerability. Previously on the default branch when `refs/sop/gate-ok` equaled `HEAD`, failing the `!= HEAD` check caused fallback to `HEAD~1`, which hid unbumped modifications in the worktree behind previous version bumps. Now returns `gate-ok` directly whenever it exists and is an ancestor of `HEAD`.
- `gate.sh`: capture stderr of `preflight.py check` in `stage_admitted`. When refused as `inputs-unchanged` (inputs unchanged since last success), eliminate the red `✗` visual false alarm and emit a yellow `warn` to skip; all other unmet conditions and malformed declarations print details and next steps as before.
- `i18n-sync.sh`: add `.gitignore` to `SHARED`, synced verbatim across translations; guard against missing shared items so sample fixtures without them are not falsely reported as differences by `diff -rq`.
- `naming-lint.sh`: emit `warn` instead of checkmark when no `.rs` files exist, eliminating the contradiction between a green checkmark and exit code 3; add existence and justification checks for `.claude/naming-sweep-exclude` entries to reject invalid or blank paths.
- `bump.sh`: use a `while / case` loop to parse `--root` and reject unknown options; add coverage test cases in `selftest.sh`.
- `claude-hooks/pattern-process-guard.sh`: add built-in `--selftest` driver covering 19 red/green test fixtures.
- `package-family.py`, `session-transcript.py`: set `sys.dont_write_bytecode = True`; ignore bytecode files in `.gitignore`.
- `relay-timing-lint.py`: remove unused dead variable `FROZEN_EVIDENCE_DIRECTORIES`.
- `templates/CLAUDE.project.md`: add documentation for `doc-lint.sh`.
- `selftest.sh`: add regression test case `version-discipline/门禁过闸后新改动不提版本要拦住` to lock down `diff_base` behavior when `gate-ok == HEAD`; selftest suite now covers 668 cases.

## 0.0.65 — 2026-10-13

**The reach of the naming and comment discipline widens to all code and text (every language, every directory, documents included); two new rules, "No ordinals or positions as names" and "Comments contain no abbreviations and refer to nothing by a code name", and this repository's scripts and documents in all three languages swept to follow them; when whoever dispatched the work does not respond, whoever reported may end a stuck process or subagent; a change that only touches comments in `.rs` files does not count as a code change; more argument and history removed from the rules**

Rules:
- `code-discipline.md`: the reach sentence now says "all code and text, in every language and every directory", documents named explicitly; the examples are in Rust and other languages follow the same criterion written the way that language does it; documents form names by "Names" and write text by "Comments contain no abbreviations and refer to nothing by a code name".
- `code-discipline.md` "Names": new row "No ordinals or positions as names": names such as `layer0`, `stream_0`, `step2`, `phase_1`, `first_item`, which only say which number, are not allowed; name what it does and what it handles. Instances that truly differ only by position go into one collection, told apart by a typed index.
- `code-discipline.md` "Comments, assertions, constants, duplication": new rule "Comments contain no abbreviations and refer to nothing by a code name": spell abbreviations out (registered domain abbreviations excepted); no stand-ins such as `a`, `b`, `c`, `layer0`, "layer 0", "the first item", and no shortening several things into a list. "Which half the gate handles" records both as review, and names, abbreviations and stand-ins in code other than `.rs` and in documents as not yet a check.
- `writing-discipline.md`: new subsection "No abbreviations, nothing referred to by a code name", pointing at those two places in `code-discipline.md`.
- `command-safety.md`: the section "…re-check it on a schedule, and do not force it to end" is renamed "…and end it only when whoever dispatched it does not respond". Tools that detect stuck or spinning work still only record and report and do not kill processes or stop subagents, except when whoever dispatched the work does not respond: if the same thing is reported several times in a row and is neither handled nor acknowledged, whoever reported (a person, an agent, or the detecting tool) may end it (a process with `scripts/proc.py stop <process id>`, a subagent with the tool that stops it), and an ending is reported.
- `show-me-test.md`: a change that only touches comments in `.rs` files does not count as a code change and needs no test; the criterion is that the code, with comments and whitespace removed, is token-for-token identical to before; code blocks that compile as doctests, doc comments and `// SAFETY:` comments count as code (`scripts/comment-only-change.py`).
- Documents in all three languages swept by the two new rules: single-letter placeholders such as "was X / now Y" become placeholders that say what they are, such as "<old approach> / <new approach>"; "item N" references gain the item's title; `rc`, `d`, `cmd`, `A`, `B` in examples become spelled-out names; in English, `i.e.`, `repo`, `spec`, `docs`, `config` and `VM` are spelled out.
- `CLAUDE.md`, `agents/INDEX.md`, `machine-first.md`, `sop-first.md`, `show-me-test.md`, `evidence-discipline.md`, `verify-before-claiming.md`, `writing-discipline.md`, `skills/decide`, `skills/gate`, `templates/CLAUDE.project.md`: more argument and history removed, criteria kept; the `evidence-discipline.md` section on hypotheses is renamed to say a hypothesis must name the observation that would refute it.

Scripts:
- Names in every script follow the new rules: single letters, abbreviations and ordinal names become names that say what they do, and abbreviations and code names in comments are spelled out. External interfaces keep their names: script file names, command-line options, exit codes, environment variables, the top-level names of `lib.sh` / `preflight.sh` / `claude-hook-lib.sh` / `preflight.py`, and names cited by the rules. What was left unchanged is registered line by line in `.claude/naming-sweep-exclude`.
- `comment-only-change.py`: `rust_code_tokens_and_doc_code` is renamed `rust_code_tokens_and_documentation_code`. It and `SAFETY_TAG` are imported directly by a consuming project's gate library, so from this version on they are treated as external interfaces; a rename is announced downstream first.
- `gate.sh`: the variable used to call stages, `SCRIPTS`, is renamed `SCRIPTS_DIRECTORY`, and the pattern `gate-overlap.py` uses to recognize this package's stages follows; `selftest.sh` gains the case "gate-overlap/--list 认得出本包 gate.sh 调的阶段", which goes red when the two disagree.
- `doc-lint.sh`: placeholders in the history-statement explanations and next steps become "（原为 <旧值>）" and "曾经 <旧做法> / 现在 <新做法> / 改动依据：<为什么改>"; the fixture assertions follow.
- New `comment-only-change.py`: decides which of a set of `.rs` changes only touch comments; `show-me-test.sh` calls it to take those files out and lists them one by one; break switch `SHOW_ME_TEST_BREAK=comments-count-as-code`.
- `rules-lint.sh`: two new lexical-explanation kinds: 「否则」「不然」 followed by a consequence (followed by an action it is a conditional branch and stays), and fixed phrases of argument and origin such as 「病根」「早晚」「第一次记」「用户原话」.
- `doc-lint.sh`: agent definitions are only the project's `.claude/agents/<name>.md` and this package's `agents/<name>.md`; other directories called `agents/` are not judged as definitions.
- `shell-lint.sh`: S5 looks for unguarded variable paths only in the `rm` segment itself, not in other commands on the same line; S7 does not judge `… || grep -q` "or" chains.
- `doc-lint-fix-names.py`: `--registry-root` may be given several times; without it, `.claude/kb-directories` is read; terms declared by `not-numbers` and numbers a page defines itself are not filled in.
- `manifest.sh`: a copy installed into a project does not carry `CLAUDE.md`, and the check leaves that line out on both sides.

This repository's configuration: new `.claude/abbreviations` (the 18 domain abbreviations used here) and `.claude/naming-sweep-exclude` (what this sweep left unchanged, and why).

## 0.0.64 — 2026-10-11

**An entry script with no arguments now does a pruned run of every item, and `--full` is the full run that reuses nothing; day to day, sampling never stands in for pruning; every commit picks one of a pruned run and a full run; all three runs can name items one by one. Positive controls are pinned per unit, and the registration writes per cell which run carries each control; every test target belongs to a tier; verdict reuse has no time limit; copies do not share a build directory, and copying keeps no modification times; comments cite no line numbers in other files; numbers passed on say whether they were measured or inferred; the archive checks registries before deleting evidence; a shared working tree has a lock. "Look for an existing one first" now reaches verification rigs and test entry points, not only gates and hooks. The copy's directory name is computed in `package-family.py` alone. The gate overlap check no longer counts comments and docstrings towards likeness. About thirty scripts have argument and history removed from their comments. The gate directory and the hooks directory can now be registered by the project; the defaults are unchanged. A project-local gate stage can now take a nested form, one directory per stage, with its cases as sibling `.case.sh` files; the old flat form and `fixtures/` sample directories still work during the transition. The kb directory can also now be registered by the project (`.claude/kb-directories`); doc-lint, history-entry numbering and the abbreviation-consistency check all read it.**

Rules:
- `test-script-discipline.md`: the section "Entry script: no arguments means the full run" is renamed "Entry script: no arguments means a pruned run of every item". No arguments is a pruned run (every item, pruning under "Reusable verdicts: stored by input, pruned by prefix" only what has a matching key and was already judged, and what is equivalent); the new `--full` is the full run (every item, reading no verdict store, judging everything now, and still writing the new verdicts back by key); `--item` together with `--full` reads no verdict store for those items. A pruned run and a full run judge the same domain, and a red in a pruned run is handled as a red from the full run; sampling is neither. Which one when: the quick tier after every change; day to day, a pruned run when the slow tier or the whole set is run, never sampling in its place; at every commit, one of a pruned run and a full run, recorded in the product; all three can name items with `--item`; differentials follow the same rule. The slow tier's timing, the completion marker, pinning back and which half the gate handles follow: the completion marker of either run does not accept a reduced scale, reds from either run are pinned back into the quick tier; the gate can judge "accepts `--full`" and "the product records whether the run was pruned or full", and review covers "sampling passed off as a pruned run" and "whether the run at commit was a pruned run or a full run".
- `sop-first.md`: new section "Before setting up a verification rig or a test entry point, look for an existing one too". Its scope is verification rigs, test entry points, and the gate stages and quick/slow tiers that run them: first list what each existing one judges; where one judges the same matter on the same batch of objects, merge the new one into it (another algorithm, acceleration hardware, one more stream or domain are written as its acceleration path or new items; no new name, no new stage, no second set of quick tier and full run); merge the overlapping part of a partial overlap; where two sets already exist, merge them first and run the full run only after the merge; one that must stand alone writes `# gate-similar:` in its head. The gate does not judge this section yet.
- `test-script-discipline.md` gains three more: every test target of the code under test (inline tests in an executable included) belongs to a tier and runs when that tier runs, and one in no tier is named when items are listed; verdict reuse looks only at the key, with no time limit; copies of the repository do not share a build directory and copying sources does not keep modification times, and a script building from a copy checks in the build output that every changed package was rebuilt, going red if not.
- `test-discipline.md` "The positive control must run against **every** arm under test": controls are pinned per unit (each cell of a cut by tier, family, domain and the like), not judged as a union; the pre-run registration writes per cell which run carries each criterion's control, and adds a run or drops the criterion in that cell where none can; formal runs match one for one across the registration, the unit test's unit table and the rerun registry.
- `code-discipline.md`: a comment pointing at a place in another file names a function, a heading or a unique anchor string, not a line number.
- `evidence-discipline.md` "Every number that enters a conclusion: was it measured, or guessed?": each number passed on to another session or agent is marked measured or inferred and says which quantity it is; the receiver records it only after checking, and treats an unmarked one as inferred.
- `evidence-discipline.md` "Evidence kept verbatim must not be edited afterwards": before the archive deletes the evidence the previous round left, check the paths named in the registries the checks read (gate registries, pin tables, mutation lists and the like); a named one is not deleted, or its registry rows change in the same commit.
- `session-wrapup.md` item 4: before applying a patch to, merging into, or starting a build or heavy work on a shared working tree, check the working-tree lock, queue and report the holder if it is taken, and hold it while merging.
- `GLOSSARY.md`: "full run" now means the run with `--full`, reading no verdict store; new entry "pruned run"; "slow tier" and "pin back into the quick tier" follow.
- `preflight-discipline.md`: a project moving its gate stages or hooks out of `.claude/` registers a file for each — the gate-stage directory in `.claude/gate-directory` at the project root, the hooks directory in `.claude/hooks-directory`; one line, relative to the project root, absent means the default (`.claude/gate.d/`, `.claude/hooks/`). The scope these places cover is reworded as "the project's registered gate-stage directory / hooks directory".
- `show-me-test.md`, `test-discipline.md`: the two `.claude/gate.d/` mentions under "which half the gate handles" and the final criterion are reworded as "the project's registered gate-stage directory (default `.claude/gate.d/`)".
- `test-script-discipline.md`: the same rewording under "which half the gate handles"; "self-testing uses … a red/green sample directory" is reworded as "a red/green case", adding the single-file form.
- `kb-discipline.md`: a new opening sentence — a project moving kb text out of `.claude/kb/` registers the project root's `.claude/kb-directories` (one per line, relative to the project root, with a `#` reason; multiple lines are fine); absent, it stays `.claude/kb/`; `doc-lint.sh`, `history-ordinal.sh` and `number-name-sync.sh` all read this same registration.

Scripts:
- `lib.sh` gains `project_gate_dir` / `project_hooks_dir`, `preflight.py` gains `project_gate_directory` / `project_hooks_directory`: they read the project root's `.claude/gate-directory` / `.claude/hooks-directory`, falling back to the default when absent; a registration with not one valid line goes red.
- `gate.sh`: computes `GATE_D` once (calling `project_gate_dir`); the local-stage scan, the script-mode check, the gate self-check and the local-stage self-test all use it instead of the hard-coded `.claude/gate.d`.
- `hooks-registered.sh`: the hooks directory now reads `project_hooks_dir`; the example path in its refusal messages follows.
- `preflight-lint.py`: the `PROJECT_DIRECTORIES` constant is replaced by a live call to `PREFLIGHT.project_gate_directory`; `category_of` now takes the gate directory and the hooks directory as parameters instead of matching a hard-coded string.
- `gate-overlap.py`: `Inventory`'s gate directory and hooks directory now read `project_gate_directory` / `project_hooks_directory`; `judged_pathspecs` follows.
- `link-targets.py`: the skipped `fixtures/` path is now the one under the project's registered gate-stage directory, not the hard-coded `.claude/gate.d/fixtures/`.
- `stage-selftest.sh`: the default stage directory, when none is given, now reads `project_gate_dir`; gains the nested form `<gate directory>/<name>/<name>.sh` with its cases as sibling `*.case.sh` files (header `# expect-exit:`, `# expect-want:`; the body is the scenario-building script), coexisting with the old flat form `<gate directory>/<name>.sh` plus `fixtures/<name>.sh/{red,green,…}/{setup.sh,expect}` during the transition — each judged on its own; `--list-items` and `--item` name items by stage name for both forms.
- `gate.sh`: "project-local stages" now also recognizes the nested `<name>/<name>.sh` alongside the flat `*.sh`; the two are merged and sorted by stage name before running.
- `preflight-lint.py`, `gate-overlap.py`: a new `nested_gate_stages_in` under the gate directory recognizes the nested-form stage script; `*.case.sh` is treated as a case's data, not a script that must declare conditions, and does not enter the gate-overlap comparison.
- `gate-lint.sh`, `shell-lint.sh`: the example path in the usage comment is reworded as "the project's registered gate-stage directory, default `.claude/gate.d/`"; the scan exclusion list adds `*.case.sh` (a case's scenario-building body may deliberately use an unsafe pattern).
- `selftest.sh`: adds fixture groups for "a registered custom gate / hooks directory gets scanned there" and "a malformed registration goes red", covering `preflight-lint.py`, `hooks-registered.sh`, `gate-overlap.py`, `link-targets.py` and `gate.sh`; also adds groups for a nested stage with cases judging correctly, the old and new forms coexisting, and a case with no `# expect-exit:` going red.
- `lib.sh` gains `kb_directories`: reads the project root's `.claude/kb-directories` (one per line, relative to the project root, with a `#` reason); prints nothing when the file is absent, leaving the caller to its own default. A line with a reason but no path, or a registered directory that doesn't exist, goes red. Also gains `die_to_stderr`: like `die`, but writes stderr — `project_gate_dir`, `project_hooks_dir` and `kb_directories` are all meant to be used as `X="$(fn ...)"`, and a refusal that went through the stdout-writing `bad`/`howto` would be swallowed by that capture, leaving only an unexplained exit code at the terminal; their refusals all go through this instead.
- `doc-lint.sh`: gains `is_kb_path`, `is_kb_markdown` and `kb_markdown_files`, reading the `kb_directories` registration; the several places that used to hard-code `*/kb/*` (classifying the rule-definition and history-registry markers, telling kb apart from normative text in section D, section C's history-section criterion, section E's invariant-number scan) now use them.
- `history-ordinal.sh`: the default scan directory when no file is named, and the path prefix compared against the `git ls-tree` baseline key pool, both now read the registered kb directory, falling back to `.claude/kb` when none is registered.
- `number-name-sync.sh`: the kb-directory registration is read without calling `lib.sh`'s `kb_directories` (this script only declares `run-condition: command python3`; sourcing `lib.sh` would add its hard GNU-awk requirement, a dependency this script never declared) — it has its own copy instead, with a `# gate-overlap:copy-kept` noting why. The registry scan (E/D numbers), `SKIP_PREFIX`, and the admission check all now use the registered directories.
- New `package-family.py`: the package's family name is read from the package's own `I18N`, falling back to the package directory's name; the copy's directory in the project, `.claude/<family>/`, is computed here only. `link-targets.py`, `number-name-sync.sh` and `preflight-lint.py` use it instead of each keeping a copy or hard-coding `.claude/singlefs-ai-sop/`; `preflight-lint.py` registers it as a loaded library.
- `gate-overlap.py`: identifier overlap is computed without comments (and without docstrings in Python), so files alike only in comments or docstrings are no longer "literally alike"; shell drops whole comment lines only.
- About thirty scripts have argument, dates and history removed from their comments and docstrings under `rules-discipline.md`, keeping criteria and pointers; behaviour unchanged.
- `selftest.sh`: new cells for a wrapper recognised by the copy's directory name when there is no I18N, a copy recognised by I18N's family and left unscanned, and likeness only in comments or only in docstrings not counting.

**What an upgrade needs**:
- Check the project's own test entry points against the new convention: no arguments is a pruned run, `--full` is the full run; ones that do not accept `--full`, or reuse no verdicts with no arguments, go into the debt table or get fixed.
- References to the old section name "Entry script: no arguments means the full run" change to "Entry script: no arguments means a pruned run of every item".
- A repository with two verification rigs judging the same matter records it in the debt table under the new `sop-first.md` section, with the merge scheduled before the next full run.

## 0.0.63 — 2026-10-01

**New rule test-script-discipline: how to write test cases and test scripts (atomic cases, no arguments means the full run, quick and slow tiers, reusable verdicts, hardware acceleration, reds from the full run pinned back into the quick tier, test scripts proven by their own self-test); one name, "self-test" (`自证`), across the repository; a knowledge-rot sweep; kb history sections judged by registration; the dead "consumer names" check and the `dmsetup` hard requirement removed**

Rules:
- New rule `test-script-discipline.md`: atomic cases (running one case by name gives the same verdict as inside the full run; one case, one scenario; random input carries a seed; on red, rerun only the red ones); an entry script runs the full run with no arguments, plus `--quick`, `--list-items`, `--item`, with a wrong item name exiting 2; a gate stage is not an entry script and names the tier explicitly when it calls one; exit codes 0/1/2/77/78 have fixed meanings; test scripts and their judging have a self-test, break switches are listed in the file head and switched on one by one, and the self-test starts no heavy work; two tiers, quick and slow, the full run being both with no scale variable set, with differentials, the pruning self-test and pinned reds always in the quick tier, and a kind split off by a compile switch that compiles in with 0 cases not counting as run; verdicts reused under a key over all inputs and pruned by shared prefix, pruning proven by its own self-test, a class left unjudged by registration not counting as pruning; optimised builds keep overflow checks and assertions, with `debug_assert!` decided by the project after measuring its cost; configured hardware or machines that cannot be used exit 78 instead of quietly falling back to the CPU or one machine; every red from the full run pinned into the quick tier and registered in a pin table. The three `CLAUDE.md` files and the `CLAUDE.project.md` template reference it.
- `command-safety.md`: cross-run caches include verdict stores, under `GATE_CROSS_RUN_TMPDIR` or a place the project sets; the degree of parallelism includes threads within a process, taken from an argument or environment variable and falling back to `nproc`; `shell-lint` judges seven items, adding S7 (a pipeline ending in `grep -q` under pipefail).
- `rules-discipline.md` clause 8: `I18N` has had no `consumers=` for a while, so the "consumer names" check is removed and clause 8 rests on review; the three `CLAUDE.md` files and READMEs no longer point at `consumers=`.
- `kb-discipline.md`: clause 8 is judged by `.claude/history-carriers` at the project root — registered kb files end with the revision-history section, unregistered ones may not have it and rely on git, and without the table every file ends with it; "dangling reference" is renamed "positional reference"; the time-reference criterion reads "a date on this line or on any heading above it".
- Knowledge-rot sweep: `machine-first.md` "Kept" now reads "invariants" and "external format and protocol compatibility"; `test-discipline.md` has two checks (adding "Relay timing"); the Rust exit-code line of `preflight-discipline.md` matches the shell and python sides (78 passes through, any other non-zero exits 1); `session-wrapup.md` points numbering collisions at the stage "History entry numbering"; `show-me-test.md` adds `crates/*/build.rs`; "image" in `verify-before-claiming.md` and the kb templates becomes a system-neutral wording; the sweep list in `evidence-discipline.md` becomes the debt table; `skills/decide` and the decisions template write history by `history-carriers`; the stage table of `skills/gate` is completed and its shell discipline gains S6 and S7; unresolvable references in `agents/INDEX.md` and `templates/kb/INDEX.md` are fixed.
- Terms: one name, `自证`, across the repository (the stage name `门禁自检`, `环境自检`, `包含自检` and the stop hook's "check yourself first" mean other things and stay); `GLOSSARY.md` adds quick tier, slow tier, full run, pin back into the quick tier, self-test, break switch and debt table, renames 准入判据 to 准入标准 and the dangling-reference and self-reference entries to positional reference and self-reference (自称), redefines "blind spot" as code no assertion or mutation watches, and drops nine entries that belonged to filesystem design.

Scripts:
- `rules-lint.sh`: the "consumer names" check and its two fixtures are removed.
- `stage-selftest.sh`: adds `--item <stage file>` (repeatable; feeds only the named stages) and `--list-items`; a wrong or missing name exits 2 and lists the nameable stages; no stage directory, or no stages in it, now says so before exiting 77.
- `gate-overlap.py`: the description column of `--list` no longer prints the `admission:` line.
- `gate.sh`: two next steps rewritten so that copying them works (the wrapper supplies the project root itself).
- `env.sh`: the `dmsetup` hard requirement, unused by this package, is removed.
- `script-modes.sh` (stage "Script executable bits"): an empty directory in scope is red, with the next step "put a `.keep` in it and `git add`". Git cannot store an empty directory, so the one the `rules-lint/empty` fixture needs never reached a commit and only passed in working trees, failing as soon as `gate.sh --staged` ran; it now has a `.keep`.
- `doc-lint.sh`: history sections judged by `.claude/history-carriers` (a missing path or a missing reason is red); a number that is part of an identifier or environment variable name is not a citation; messages say "positional reference". `doc-lint-fix-names.py` no longer puts short names inside backticks; when the number is the last word of the span, the short name goes after the closing backtick.
- About thirty comments, next steps and usage notes corrected to the present state: references to rule sentences that no longer exist, wrong counts (`shell-lint` seven, `doc-lint` A–M, `changelog-lint` five, four stages that run only in this package), the scan scope of `relay-timing-lint.py` and `number-name-sync.sh`, and `history-ordinal.sh` not judging in the English and Japanese repositories without reporting it as unimplemented.

**To do when upgrading**:
- Add `@.claude/singlefs-ai-sop/rules/test-script-discipline.md` to the rule list in the project's `CLAUDE.md`; doc-lint flags a rule that is not referenced.
- To separate kb files that carry history from those that do not, create `.claude/history-carriers` at the project root (one directory or file per line, reason after `#`); without it every file still ends with the revision-history section.
- Check the project's own test entry scripts and verification code against the new rule, and record what does not match in the debt table.
- Move any of the nine removed terms you use into the project's own glossary; if you still need `dmsetup`, check it in the project's own environment check.
- Put a `.keep` (and `git add` it) in any empty directory you need under the project's `.claude/gate.d/` or `.claude/scripts/` (usually in fixtures), or "Script executable bits" goes red. The exclusion written for that empty fixture directory when syncing the copy can be dropped.

## 0.0.62 — 2026-09-29

**A newly found trap still becomes a check that goes red, but when to add it is now decided in batches; progress reports no longer rerun the whole gate; sweeps are done in batches; the stop hook gate-reuse-check may be left unregistered; the project's light scripts no longer declare admission and run conditions; four philosophy rules are no longer `@`-loaded permanently in the project; new `doc-lint-fix-names.py` adds missing short names; `history-ordinal` recognises nested history sections; releases are batched weekly.**

Rules:
- `sop-first.md` "Boundary": what can become a check keeps its form (a check that goes red, not a reminder), but is added in batches: a trap is first recorded in the project's debt table and the batch is assessed weekly, merging checks that judge the same thing on the same objects; a trap recurring right now, or one that destroys data, is added on the spot. Every gate and hook states a retirement criterion. "Add the gate check first" and "newly found trap" in the same file, the section in `show-me-test.md` and item 1 of `session-wrapup.md` point to it.
- Item 0 of `session-wrapup.md` and "whether the gate passes right now" in `verify-before-claiming.md`: cite the summary of the most recent `gate.sh --staged` run (date and tree hash); with changes since, say "green last time; these later changes have not been run". Do not rerun the whole gate to report progress.
- `evidence-discipline.md`: sweeping for a new criterion or a withdrawn number is done in batches: each gets one line in the project's sweep list and is swept with the next stage sync; the two headings are renamed accordingly.
- `preflight-discipline.md`: on the project side only `.claude/gate.d/` and the directories registered in `.claude/preflight-dirs` are covered; light scripts such as `.claude/scripts/` and `.claude/hooks/` do not declare admission and run conditions.
- `sop-first.md` "Who checks": the stop hook `gate-reuse-check.sh` is optional; the overlap check rests on the "Gate overlap check" stage before commit.
- Item 5 of `kb-discipline.md`: for citations missing their short name, run `doc-lint-fix-names.py` first, then `doc-lint.sh`.
- `writing-discipline.md`: the section "Write plainly" is renamed "Keep the style simple and natural".
- `CLAUDE.md` in all three languages: releases are batched weekly. The zh `README`: the copy does not carry this repository's own `CLAUDE.md`.
- Template `CLAUDE.project.md`: engineering-philosophy, machine-first, design-doc-discipline and pushback-discipline are not `@`-loaded permanently; they are read in full once per session and registered in `<!-- doc-lint:read-once … -->`.

Scripts:
- `hooks-registered.sh` ("Tool-layer gates"): a hook of this package whose header has `# hook-registration: optional <reason>` may be left unregistered, and the success line lists each such hook; a reason under 8 characters is red; the line counts for nothing in the project's own hooks. `gate-reuse-check.sh` carries the line; `gate-overlap.py` treats it as a machine directive, not as the description.
- `doc-lint.sh`: the rule-list check (K) accepts rules registered in `<!-- doc-lint:read-once … -->`; the time-reference check (D-3) looks for a date in every ancestor heading, so `#### ` entries under a `### date` are recognised; a kb file that is a history registry throughout carries `<!-- doc-lint:history-registry -->` and is not matched against the reference, history-statement and style word lists from its first `## ` on (kb only; elsewhere it is red); when a file had so many citations without a short name that the output overflowed the pipe buffer, the step listing the first 3 made the whole script exit 141 and skip every later check — it now reads all of its input.
- New `doc-lint-fix-names.py`: from the two registration forms doc-lint recognises, adds "（short name）" to bare numbers, leaving numbers inside another number's short-name parenthetical alone; it only adds and never judges. It has `--selftest`, which goes red with the breakage switch `DOC_LINT_FIX_NAMES_BREAK=touch-registry`.
- `history-ordinal.sh`: scans every `.md` under `.claude/kb`; the position key is "`## ` section + `### date` + the named item", and only the same key with the same ordinal counts as a clash; the old `### date（其 N）` form is still recognised. Key extraction moved to the new `history-ordinal-keys.py` (its absolute path is taken before the `cd` to the repository root, so a relative invocation still finds it); the baseline pools keys over the whole kb tree.
- `preflight-lint.py`: the project directories are only `.claude/gate.d/`; wrappers laid down by install.sh in registered directories are not judged separately either.

**What to do on upgrade**:
- If the project `CLAUDE.md` follows the template and drops the `@` for those four rules, write `<!-- doc-lint:read-once engineering-philosophy.md machine-first.md design-doc-discipline.md pushback-discipline.md -->` in the same file, or doc-lint reports them as unreferenced.
- To drop the stop hook, remove `gate-reuse-check.sh` from `Stop` and `SubagentStop` in `.claude/settings.json`; if kept, it stays on both.
- Delete the lines in `.claude/preflight-exclude` that point into `.claude/scripts/` or `.claude/hooks/`: those places are no longer judged, and a leftover line is reported as excluding no script.
- Build the debt table and sweep list in whatever form the project uses.

Self-test grew from 600 to 608 cases; the three decisions of optional registration each got one mutation (optional declaration ignored, project hooks let through, reason length dropped), all caught.

## 0.0.61 — 2026-09-27

**The upstream no longer binds the consumer project's verification methods: the project registers its own methods for the unimplemented list, and shared rules, templates and skills no longer name them; every rule now states only criteria, steps, scope, defaults and pointers, with all explanation and argument removed.**

The upstream does not bind the downstream:
- The unimplemented list in `gate.sh` carries only two shared keys, "final criterion" and "naming discipline (shell)". The project registers its own verification methods in `.claude/gate-not-implemented.tsv` at the project root: one per line, tab-separated "key, what is missing, the reminder that still applies once covered (may be empty)". A missing column, an empty key or description, or a key that repeats a shared key or an earlier line is red (stage "project-registered unimplemented methods"). The closing coverage reminder is printed per key from the registry's third column.
- `rules/test-discipline.md` drops the three sections on crash-point replay, model-based differential testing and "the checker is the specification", and `rules/evidence-discipline.md` drops "the backward-reasoning gap specific to filesystems"; the consumer project keeps these in its own rules.
- `skills/crash-test` is removed; `GLOSSARY.md` drops the "crash-point replay" and "model-based differential testing" entries; the dmsetup description in `env.sh` becomes generic (it is still a hard requirement).
- The remaining mentions of model-based differential testing, crash-point replay and "the checker" in rules, templates, skills and a script's remedy become "the project's checks" and "the project's own rigs"; the column in the `kb/invariants.md` template is renamed "check state".
- The consumer project is no longer named: the "users" section and the licence line in `README`, "rules specific to filesystem design" in `templates/CLAUDE.project.md`, "another filesystem" in `verify-before-claiming`, and the experiment number in comments and fixture names of `relay-timing-lint.py`; `consumers=` is removed from `I18N`, so rules-lint's consumer-name check now records "nothing to judge".

Rules condensed:
- The three `CLAUDE.md` files gain one line: explanations and arguments are superfluous in `rules/`.
- Each of the 16 rules drops argument, history, measured cases and repetition, keeping only criteria, steps, thresholds, scope and exceptions, defaults and pointers; headings and numbering are unchanged, and everything referenced elsewhere is still there. The Chinese source went from 2438 to 1861 lines.
  An independent comparison of old and new afterwards restored lost criteria and meanings that had shifted (such as "may" turned into "must", or a prohibition that lost its condition), and the disposition "kept, reason rewritten" in the `code-discipline.md` tables became "kept". English and Japanese were changed file by file to follow the Chinese and re-stamped.

**What to do on upgrade**:
- If a local stage's `# gate-covers:` uses keys other than the shared ones (for example the project's own replay or differential-testing methods), first register those keys in `.claude/gate-not-implemented.tsv` at the project root; an unregistered key is judged "an item not on the list".
- If the project's `.claude/skills/crash-test/SKILL.md` is a stub pointing at the shared body, turn it into the project's own body; if `.claude/install-owned` lists it, delete that line (install.sh no longer lays it down, and a listing for it is judged invalid and the version stamp is not refreshed).

Self-test went from 598 to 600 cases; 5 mutations of the registry parsing, all red in the expected case (one of them reverts the column split to `IFS=$'\t' read`: two adjacent tabs merge into one, so with an empty second column the third is read as the description and the line is not red).

## 0.0.60 — 2026-09-27

**A gate stage whose admission or run condition is unmet is now red (only "inputs unchanged" is still recorded as not run this time); a shared stage with nothing to judge always exits 77, and a stage that ran only in part reports the skipped parts into the summary; the cargo commands in check.sh can run through a prefix the project registers (a wrapper such as a memory cap); the rules discipline and the document discipline gain the checks that can be judged in English and Japanese, and the English and Japanese translations are aligned with the source file by file.**

How the gate judges:
- `gate.sh` checks a stage's conditions before starting it: when the only unmet condition is "inputs unchanged", it does not start the stage and records "not run this time"; when any other condition is unmet, it does not start the stage, records it as failed, turns the gate red, and lists the unmet conditions with their remedies. `--force` is unchanged: the stage starts, is recorded as "run by force", and gate-ok is not advanced.
- `rules/preflight-discipline.md`: `run-condition: none` is only for scripts that really have no requirement on the environment; tools, devices and permissions are declared with `command` or `check`, not left for the script to check itself. This repository's `install.sh` now declares `command gawk` accordingly.
- `inputs-changed` gains `tool:<executable>`: the real path it resolves to on `PATH` and the output of `--version` count as inputs, and being absent from `PATH` is a value too; every line lists at least one path.
- A shared stage with nothing to judge in a round exits 77, and `gate.sh` records "not run this time" rather than a pass: spec version (the SOP repository itself), build and unit tests (no .rs in the project), version discipline (the spec body was not touched), rule manifest and language sync (translation repositories), the tool-level gate (no hooks at all), Show me test (no crates code in the diff), and others.
- When a stage runs only in part, the skipped part is reported with `report_not_run` from `lib.sh` (a stage that does not source `lib.sh` appends a line to `$GATE_NOT_RUN_FILE`, and writes nothing when that variable is absent), and `gate.sh` gathers it into the summary's "not run this time"; such a run is not recorded as the last success, and a local stage that reported one does not count as covering its `# gate-covers:` item.
- `gate-lint.sh`'s "scanning 0 items is not a pass" now judges the last success line in the script: it must carry a quantity counted in the script; a script that really scans no objects writes a line of its own, `# gate-lint:nocount <reason>`, with a reason of at least 8 characters.

`scripts/check.sh`:
- Every cargo command it starts (fmt, clippy, build, test) runs through the prefix registered in `.claude/cargo-command-prefix` at the project root: one line `<command and arguments>  # reason`, split on whitespace with no quoting, relative paths taken from the project root.
  If the file exists but yields no usable prefix, the stage is red and does not fall back to running without the wrapper: exactly one line, a reason, a first word that can be found, words that look like paths must exist (options and assignments do not count), and a dry run `<prefix> true` must succeed. Failure messages carry the exit code and say that the prefix's own exit codes are read by the prefix's own documentation.
- It reports how many test binaries and how many tests ran; cargo test exiting 0 with no test run is red.
- Under `gate.sh --staged`, a registration present in the source repository but missing from HEAD plus the index is red: the temporary tree would not have it, and the inner cargo would run without the prefix.

Other scripts:
- `stage-selftest.sh` runs, besides `red` and `green`, every other sample subdirectory that has an `expect` (red and green first, the rest by name); a subdirectory without `expect` is an error; stages without samples are each reported as not run this time.
- `lib.sh`: `changed_files` returns 1 with no output when any git call fails (callers judge "cannot judge" instead of "no changes"); in a repository with no commit yet, staged files count as changes. `rust_source_files` is shared, so naming discipline and build and unit tests use one scope.
- `gate.sh`: runs local stages that are symlinks; a `--staged` run that exits midway (including by INT or TERM) says so; a gate-ok that cannot be written says so; when the project root has no Cargo.toml, only .rs files with no Cargo.toml anywhere up to the project root are judged "never built", and if they all sit in subdirectories with their own Cargo.toml the stage is recorded as not run this time.
- `script-modes.sh`: a symlink is judged by the entry it points to in the index; directories in scope that cannot be judged are each reported as not run this time. `preflight-lint.py` judges symlinked stages too.
- `history-ordinal.sh`, `hooks-registered.sh`, `version-discipline.sh`, `link-targets.py`, `env.sh`, `number-name-sync.sh`, `relay-timing-lint.py`, `i18n-sync.sh` and three hooks: cases they cannot judge (an unresolvable base, unreadable registrations, a document that is not UTF-8, a missing repository root or transcript) are stated with a remedy instead of passing; `env.sh` compares the git version by major and minor number. `i18n-sync.sh --update` in a translation repository says it did nothing and exits 0, and `--stamp` points to the reference repository.

Rules discipline and document discipline in English and Japanese:
- `rules-lint.sh` judges, in English and Japanese, record sections, argument sections, dated lines, links without a deterrent and consumer names; for explanatory paragraphs and half-sentences it recognises only "label word plus colon" (`Observed:`, `実測：` and the like); the conjunction forms and the lexical explanations are reported as not implemented in those two languages. Chinese gets two more fixes: a label word in bold at the start of a paragraph (`**为什么**：`) is recognised, and text in backticks at the start of a paragraph (naming a field, as in 「`**依据**：` 只写指针」) is not taken as that paragraph's label.
- `doc-lint.sh` judges positional references and self-references in Japanese (dedicated words such as 上記, 前述, 本節, 本文書); temporal references, history statements and style remain not implemented in English and Japanese, and positional references and self-references remain not implemented in English.
- A fixture's language belongs to the fixture: `rules-lint/` (Chinese), `rules-lint-en/`, `rules-lint-ja/` and `doc-lint-ja/` are each judged in their own language (`RULES_LINT_LANG`, `DOC_LINT_LANG`, which announce themselves when set); all three language repositories run every fixture, so the English and Japanese repositories no longer miss those 17.

Text:
- The English and Japanese translations are aligned with the Chinese source file by file: measured cases, arguments and history that the source had long removed are deleted, missing criteria are added, and statements that had turned inverted or broader are corrected (a file-by-file comparison found 29 in the English rules and 21 in the Japanese rules, and 9 in other English files and 4 in other Japanese files; a second full comparison after the fixes led to 3 more English and 8 more Japanese corrections). These translations had carried current provenance stamps all along — a stamp only records that someone stamped, and whether the content matches still takes a comparison.
- Six fixes in the Chinese source: `design-doc-discipline.md` drops the "why" argument paragraph; `machine-first.md` drops a sentence pointing to a section that does not exist; in `evidence-discipline.md`, "the same file" becomes item 2 of `kb-discipline.md`; `command-safety.md` completes a truncated half-sentence and drops a reference to a deleted measurement; `rules-discipline.md` corrects the outdated statement that projects must wire up their own local stage (`gate.sh` itself starts "rules discipline (project-local)").
- The "build a sample that goes red" example in `skills/gate/SKILL.md` is now a kb document missing its closing history section, which goes red in every language's repository.

The two self-test cases that interrupt a gate midway now give the interrupted gate a TMPDIR of its own: when the whole group receives INT, a temporary directory the inner gate is creating at that moment (for the working-tree fingerprint) cannot be removed, and it used to leak now and then into the outer gate's TMPDIR, turning "no temporary files left after the run" red (run alone 10 times: 2 leaks before, 0 after).

**What to do on upgrade**:
- Put a gate stage's prerequisites (tools, devices, permissions) into the `run-condition` at its head (`command` or `check`) instead of writing `none` and checking inside the stage; an unmet condition makes the gate red.
- To wrap cargo with something like a memory cap, create `.claude/cargo-command-prefix` at the project root and commit it: `gate.sh --staged` must see it in HEAD plus the index.
- A project-local stage with nothing to judge in a round exits 77; one that ran only in part reports the skipped part into `$GATE_NOT_RUN_FILE` (guarded, as in `${GATE_NOT_RUN_FILE:+…}`) or calls `report_not_run`.
- A local stage that scans a batch of objects reports a counted quantity in its last success line; one that scans no objects writes a line of its own, `# gate-lint:nocount <reason>`.
- In a local stage's sample directory, subdirectories other than `red` and `green` also run, and each needs an `expect`.

Self-test went from 496 to 598 cases; 59 mutations (cargo prefix 5, gate judging and the English/Japanese word lists 18, the other batch of changes 20, fixes from the review and the downstream dry run 16), all red in the expected case.
One adversarial review hit 13 places (a local stage that ran only in part still counted as coverage, symlinked stages misjudged for exec bits and not judged for conditions, assignments in the prefix taken as paths, staged code missed in a repository with no commit, exit code and message swallowed when `--staged` was interrupted, several misjudgements in how gate-lint recognises counters, and others); each is fixed and watched by a case.

## 0.0.59 — 2026-09-26

**Every script states at its head when it should be called and when it must not be, and checks that before doing any work: an unmet condition makes it refuse (exit code 78), only `--force` makes it run anyway, and such a run is recorded as forced; for gate stages, gate.sh checks the conditions before starting the stage and does not start it if they are unmet.**

New rules:
- `rules/preflight-discipline.md`, "Admission and run conditions": the file head declares `admission:` (when it should be called — whether this call can tell anything new) and `run-condition:` (when it must not be called — whether the environment can carry it), at least one line of each; with several lines, all must hold.
  Forms: `always <reason>`, `inputs-changed <path…> [env:<variable>…] [arguments]`, `check <command> :: <remedy>`, `none <reason>`, `command <executable…>`, `single-instance`.
  An experiment's admission is `inputs-changed`, listing code, decisions and preregistration: if none of them changed since the last successful run, a rerun is refused; several `inputs-changed` lines are merged into one set of inputs.
- It covers every script: this package's `install.sh` and `scripts/` (hooks included), and the project's `.claude/gate.d/`, `.claude/scripts/`, `.claude/hooks/`, plus the experiment directories the project registers in `.claude/preflight-dirs` (.sh, .py and .rs are all judged).
  Libraries and fixtures are listed one by one in an exclusion table (`PACKAGE_EXCLUDED` for this package, `.claude/preflight-exclude` for the project); wrappers that only exec a shared script are not judged separately.
- `CLAUDE.md` in all three languages and the project template `templates/CLAUDE.project.md` include the rule; the glossary gains "admission condition", "run condition" and "forced run".

New scripts:
- `scripts/preflight.py`: parses the declarations, evaluates them, and records the input fingerprint of the last successful run (under `sop-preflight/` in the repository's common git directory) — the only place that does so.
  What is recorded is the fingerprint judged at the start; nothing is recorded if a recomputation at the end differs (the inputs were edited during the run), or if the run was forced or failed.
  The subprocesses that evaluate conditions do not read the caller's standard input (a hook's JSON and the refs git feeds pre-push are there) and do not inherit the `GIT_*` variables a git hook leaves behind; without git it carries on as "not in a git repository" instead of crashing.
- `scripts/preflight.sh`: the shell side, `preflight` and `preflight_record_success`, defining functions only and changing no shell options. lib.sh sources it;
  hooks and pre-push source it directly, so judging conditions does not add set -e and gawk to their dependencies. One line to copy at the head: `preflight "${BASH_SOURCE[0]}" "$@"; set -- ${PREFLIGHT_ARGUMENTS[@]+"${PREFLIGHT_ARGUMENTS[@]}"}`;
  the script path and the path of preflight.py are made absolute first, so a script that later cds elsewhere still records its fingerprint. Without python3 nothing can be judged, so it refuses (78), and `--force` runs anyway.
- `scripts/preflight-lint.py`, new gate stage "admission and run conditions" (`准入与运行条件`): whether both kinds are declared, whether the forms are recognised, whether they come before the code, whether the `inputs-changed` paths exist,
  whether `preflight` is called first (shell: lib.sh or preflight.sh sourced before it, and only set options / source / whole-line assignments; python: the first statement under `__main__`,
  with no top-level statement before it reading the arguments or standard input, starting a subprocess or opening a file; Rust: the first statement of `fn main`), whether a script with `inputs-changed` calls `preflight_record_success`, and whether the tables point at something; only the lines install.sh lays down count as a wrapper.

`gate.sh`:
- Accepts `--force`; before starting each stage it checks that stage's conditions, and if they are unmet it does not start it and the summary records "not run this time" with the unmet conditions.
- `gate.sh --force` passes `--force` to the stages whose conditions are unmet; such a stage is recorded as "run by force", not as a pass, and does not count as covering any not-implemented item.
- Whether a stage starts is decided by the gate's check alone: a stage that exits 78 after starting (including a 78 passed up from a script it called) is recorded as failed.
- If any stage ran by force, or was not started for a reason other than "inputs unchanged", gate-ok is not advanced and the closing line does not say "all passed"; the exit code only reflects whether any stage failed.
- When the project has no `.claude/preflight-dirs`, the summary records the experiment-script category as "not checked this time".

This repository follows it too: 28 scripts under `scripts/`, 4 hooks and `install.sh` all declare their conditions and check them first; `env.sh` also checks for python3.
The admission of `selftest.sh` is `inputs-changed ./ ../I18N ../install.sh ../VERSION ../templates ../agents ../skills`: if these are unchanged since the last pass, the gate records "discriminating power" (`门禁判别力`) as "not run this time" instead of rerunning it.
`stage-selftest.sh` feeds fixtures to local stages that declare conditions with `--force`: fixtures only test whether the stage judges correctly, so "inputs unchanged" must not block them, and such runs are not recorded as successes.

**What an upgrade needs**:
- Check every gate stage, project script, hook and experiment against `rules/preflight-discipline.md`: declare both kinds of condition at the head and call `preflight` first; experiments declare `inputs-changed` and record the fingerprint after a successful run.
- Create `.claude/preflight-dirs` registering the experiment directories (create it even without experiments, with one comment line); list libraries, fixtures and not-yet-converted scripts one by one in `.claude/preflight-exclude` with reasons, deleting a line as each is done.
- Add `@.claude/singlefs-ai-sop/rules/preflight-discipline.md` to the project's `CLAUDE.md` (without it the document-discipline stage goes red).
- Experiments that write artifacts write `PREFLIGHT_FORCED` into them; cite a forced run's artifact as forced. The project writes the `preflight` function for Rust experiments itself; the contract is in the rule's "Check first, at the head" section.

The selftest grows from 438 to 496 cases; mutations 38 (gate.sh 9, preflight.py 10, preflight.sh 5, preflight-lint.py 13, stage-selftest.sh 1), all turning the selftest red; 37 in the case they were aimed at, and 1 (the guard that skips recording a forced run) in the "--force runs anyway" case, since the fingerprint hand-off already covers the behaviour and only the message shows the difference.
One adversarial review round hit 11 points (inputs edited during a run recorded as tested, only the last `inputs-changed` line honoured, a 78 passed up after a stage started taken as "not started", fingerprints lost after a cd, a crash without git, and others); each was fixed and has a case watching it.


## 0.0.58 — 2026-09-26

**Before a subagent hands back, it deletes the build directories and repository copies it created, and a hook enforces it; a test harness deletes the images it created, judged by the gate stage "No temporary files left behind"; pushing master now verifies everything first and only then connects to the remote.**

New rules:
- `rules/session-wrapup.md` item 5, "Before a subagent hands back, it deletes the build directories and repository copies it created": delete the build directories created this time (`target`, `CARGO_TARGET_DIR`, caches carrying `CACHEDIR.TAG`) and repository copies (clones, copied repositories, git worktrees);
  do not delete reports, artifacts to be committed, replay material the main agent will check, what others created, or anything inside the project root. `du -sh` before deleting and write one line saying what was deleted and how big; for anything not deleted, one line each: "Not deleted <full path>: <why>".
- `rules/command-safety.md`, "Test images always go in a temporary directory": the harness that creates an image deletes it itself when the test ends (Drop guard, `trap … EXIT`), and keeping the scene is switched on explicitly;
  a cache meant to be reused across runs goes under `${GATE_CROSS_RUN_TMPDIR:-${TMPDIR:-/tmp}}`, not in `$TMPDIR`.
- `rules/sop-first.md` item 6: a hook that should fire only for a particular tool writes `hook-events` as `<event>:<tool name>` and is registered on a matcher that recognises that tool.

New scripts:
- `scripts/claude-hooks/handback-scratch-check.sh` (on PreToolUse of the handback tool `SubagentHandback`, and on `SubagentStop`), with the judgement in `scripts/handback-scratch.py`:
  ownership is decided by time window — a build directory, worktree or repository copy in a temporary directory, created while one of this subagent's own tool calls had not finished (statx birth time; a background command's window extends to its completion notice) and mentioned in its calls,
  that is still there at handback while the report has no line for it, stops the handback, with the list and how to delete each (`git worktree remove --force` for worktrees).
  Shared directories (the temporary root, `claude-<uid>`, the session and scratchpad levels) and anything inside the project root are not judged; an unreadable transcript is reported as "cannot judge", not passed as clean.
- `scripts/session-transcript.py`: the one place that reads Claude Code transcripts, shared by `gate-overlap.py` and the new judgement.
- `scripts/claude-hook-lib.sh`: the one place a hook takes fields out of its input; `gate-reuse-check.sh` now calls it.

`gate.sh`:
- Each run gives the stages a `TMPDIR` of that run's own (`gate-run.XXXXXX`); caches reused across runs use `GATE_CROSS_RUN_TMPDIR`, and a nested run inherits the outer one.
- New closing stage "No temporary files left behind" (`跑完没留下临时文件`): if every other stage is green and something is left, it goes red with names and sizes, and is deleted on exit;
  if some stage went red, this item is recorded as not judged this run and the whole directory is kept for the scene (with a `.kept-by-gate` marker); per project root only the latest 3 are kept, and an older one that cannot be deleted only warns and does not break the gate.

`hooks-registered.sh` ("Tool-layer gates"): recognises `<event>:<tool name>` in `hook-events` and checks the registration sits on a matcher that recognises that tool; `gate-overlap.py` takes the matcher into account when comparing triggers as well.

Pushing (merging changes another session had left in the working tree):
- `scripts/push-all.sh` is the only way to push master: it verifies every language repository first (on master, clean working tree, same VERSION, gate green), connects to the remote only after that, and pushes the verified commit of each one; if any repository's HEAD changed after verification, none is pushed.
- `scripts/githooks/pre-push` only blocks and no longer verifies: a direct `git push` of master is refused on the spot and pointed at push-all.sh; other refs pass as before.
  Previously it verified inside the hook: `git push` connects to the remote first and runs the hook afterwards, the three gates take over ten minutes, the idle SSH connection was cut, and in the 0.0.57 push zh did not make it.
- The push paragraph of `CLAUDE.md` in all three languages follows.

This repository itself is covered too: the `.claude/settings.json` of all three language repositories registers the new hook in both places.

**What upgrading requires**:
- Register `handback-scratch-check.sh` twice in `.claude/settings.json`: `PreToolUse` (matcher `SubagentHandback`) and `SubagentStop`, as written in its header; missing either one turns "Tool-layer gates" red.
- Caches meant to be reused across runs (build directories for mutation testing, download or conversion caches and the like) move to `${GATE_CROSS_RUN_TMPDIR:-${TMPDIR:-/tmp}}`; whatever is left in `$TMPDIR` is failed by "No temporary files left behind" and deleted.
- Temporary directories and images created by stages, self-tests and test harnesses are deleted by whoever created them when they finish.

The self-test grew from 427 to 438 cases; the handback hook carries its own self-test of 55 situations, and gate-reuse-check's 13 still pass.
Mutations: 14 on `gate.sh` and `hooks-registered.sh`, 47 on the handback hook's judgement and the transcript library; every one was caught.
Three rounds of adversarial review were run and everything they hit was fixed; a dry run over 60 real subagent transcripts stopped 4, each checked by hand and each rightly stopped.

## 0.0.57 — 2026-09-25

**Before adding a gate or hook, look for an existing one: a stop hook blocks the agent when it finishes and makes it self-check, and the gate stage "Gate overlap check" judges it again before commit.**

New rule (`rules/sop-first.md`, "Before adding a gate or hook, look for an existing one"):
- If an existing one covers the same thing, append to it; if two judge the same objects, merge them; extract shared logic into a library.
  If a new one really has to stand alone, write `# gate-similar: <existing> <why not merged into it>` in it for each one compared.
- A new hook lists every event it attaches to with `# hook-events:` in its header.

New scripts:
- `scripts/claude-hooks/gate-reuse-check.sh` (stop hook, on `Stop` and `SubagentStop`): when the main agent or a subagent finishes, it looks only at the gates and hooks
  that this session itself wrote since it started. A missing declaration, an unnamed existing one on the same trigger or with very similar text, or a wholesale copy
  blocks the stop. The same judgement blocks once per continuation; a changed one blocks again.
- `scripts/gate-overlap.py` (gate stage "Gate overlap check", `门禁查重`): all the judging lives here and the stop hook calls it. Existing files are left alone; only what
  is added or changed is judged. "Wholesale" means 8 consecutive identical lines after dropping blank, comment and short lines and collapsing whitespace.
  `--list` prints the existing gates and hooks with their triggers.
- `scripts/hook-registrations.py`: the one place that reads hooks from settings.json and decides which hook a registered command points to; shared by
  `hooks-registered.sh` and `gate-overlap.py`. `hooks-registered.sh` used to match by substring, so `guard.sh` counted as registered through `old-guard.sh`.

`hooks-registered.sh` ("Tool-layer gates", `工具层的闸`):
- When a hook declares `# hook-events:` in its header, every listed event needs a registration pointing to it. Registered on Stop but not on SubagentStop, the gate is
  simply absent for subagents.
- An unregistered hook is reported with the events it needs; a hook from the installed copy is only ever told to be registered, never deleted.
  An unreadable settings.json is reported as a broken file.

Sweep: the seven stages taken upstream in 0.0.56 fall inside this version's diff window, so each got its `gate-similar`. Two duplications that have not been
extracted are stated as they are: three diverged copies of the function that reads `.claude/doc-lint-exclude`, and registry-heading parsing written once here and once in doc-lint.

The package enforces it on itself: each of the three language repositories gets a `.claude/settings.json` registering the package's two hooks.

**Upgrade step**: consumer projects register `gate-reuse-check.sh` once on `Stop` and once on `SubagentStop` in `.claude/settings.json` (the lines are in its header);
until then "Tool-layer gates" is red.

Fixes from another session merged into this version:
- `gate.sh --staged` says on a green run that gate-ok was not moved forward this time, and how to move it.
- `script-modes.sh` resolves each directory against its own repository root: under `--staged` the project sits in a temporary worktree while the copy stays in the
  real repository, and running `ls-files` for one repository from the other's root reported "found none".
- `stage-selftest.sh` makes the stage directory absolute and clears `GATE_DIFF_BASE` for the samples.

Self-test grows from 395 to 427 cases; the stop hook carries its own 13-case self-test; all 21 mutations tried were caught.

## 0.0.56 — 2026-09-21

**The consumer's name is now gone from script comments too; twelve of its local checks are taken upstream; and a use-before-definition in 0.0.55 that cut downstream gates in half is fixed.**

Regression fix (`scripts/gate.sh`):
- The "agent definition discipline" stage added in 0.0.55 called `run_rules_lint` dozens of lines before it
  was defined. The SOP repository has no `.claude/agents/`, so that `if` was never entered — all three gates
  were green while any project with agent definitions died on that line: 121 items run, no summary, and not
  one of the later stages executed. That stage was redundant anyway, so it is gone; the project-local rules
  stage now also runs when only `.claude/agents/` exists.
- **New exit guard**: the summary line must be printed; exiting early now says so on stderr and returns the
  original exit code. "Did not run" and "ran and passed" used to look identical.

De-branding (clause 8 of `rules/rules-discipline.md`, carried through):
- 28 measurement provenance comments in scripts, 4 in gate fixtures, plus `README.md`, `install.sh` and
  `templates/` — all rewritten to name no one. The one occurrence in *code*: the git ref
  `refs/singlefs/gate-ok` is now `refs/sop/gate-ok`.

Twelve consumer-local stages taken upstream:
- `doc-lint.sh`: twelve history-tone patterns, each with its own reason and its own fixture line.
- `shell-lint.sh` gains **S7**: a pipefail pipeline ending in an early-exiting `grep -q` reads a hit as a miss.
  Upstream's own `lib.sh` had two of these; both fixed.
- New `script-modes.sh`: **upstream's own changelog-lint, show-me-test and version-discipline had lost their
  executable bit in the index**; fixed here.
- New `stage-selftest.sh`, `link-targets.py`, `history-ordinal.sh`, `hooks-registered.sh`,
  `relay-timing-lint.py`, `number-name-sync.sh`.
- `rules-lint.sh` gains one lexical pattern; `gate.sh` gains `run_stage_may_skip` (exit 77 = not run this round).
- The corresponding 10 local stages and 2 library scripts are deleted downstream; no criterion was lost —
  each was measured against the consumer project first.

Selftest grows from 373 to 395 cases.

## 0.0.55 — 2026-09-21

**0.0.54 widened the reference checks to normative texts and caught the work objects along with them; singlefs's temporal-reference check is taken upstream.**

Rules (`rules/`):
- `kb-discipline.md` clause 1 gains **temporal references**: "this round", "that round", "the previous
  round" are forbidden; write the anchor instead (a date plus "that round", or the experiment's number). The gate's
  criterion is whether this line, or the nearest heading above it, carries a date. Three are not checked:
  "the next round" is a generic; "this time" / "last time" hang on technical objects; history entries all
  hang under dated headings.
- "over" / "under" in clause 1 move from "outside the gate" to **checked in the two forms carrying 见**
  ("see above", "see below"). The bare 下一节 ("the next section") is added too, narrowed symmetrically
  with 上一节 so that "the next node" and "the next tick" are excluded.
- `rules-discipline.md` clause 7 now states how normative texts differ from kb: self-reference is judged
  only for words naming a document structure; domain objects ("this experiment", "this decision") are not,
  because a normative text is about how to handle those objects; temporal references are not judged either,
  since a rule holds for every round.
- `rules-discipline.md` gains clause 8, "The body carries nothing specific to one consumer": the body may
  not name a project that uses these rules, nor its paths or file names, nor use its decision or experiment
  numbers as examples. The consumer list is registered in `I18N` under `consumers=`. All three languages were
  swept against it: 3 named references rewritten, 5 downstream numbers replaced by the generic "number (short
  name)" form, and the project name in skill descriptions replaced by "this project".

Scripts (`scripts/`):
- The self-reference patterns in `doc-lint.sh` are split in two. 0.0.54 applied the kb set verbatim to
  normative texts and misjudged 5 places in singlefs's `.claude/agents/` and `.claude/rules/`.
- Two forms added to the contextual-reference patterns: "see above" / "see below" and the bare 下一节.
  Both were judged only by singlefs's local stage `20-kb-shape.sh`; upstream had missed them.
- **The temporal-reference check is taken upstream** from singlefs's local stage
  `.claude/gate.d/25-kb-deictic.sh`: the criterion is general (it governs how documents are written and does
  not depend on the filesystem), so it now lives in `doc-lint.sh`, for `kb/*.md` only. Compounds like 样本轮
  are excluded on the left boundary — measured against singlefs's gate fixtures.
- `rules-lint.sh` gains an eighth criterion: a consumer project's name in a rule body goes red. The list is
  read from **the scanned repository's** `I18N` (`consumers=`), with the package's own `family=` string
  stripped first — an upstream script does not hard-code a downstream name. A project root has no `I18N`,
  so the criterion has nothing to judge when a project scans its own rules, and the success line says so.
  New fixtures `rules-lint/consumer` (red) and `consumerok` (green).
- New fixtures `doc-lint/kbround` (red) and `kbroundok` (green); the `selfok` fixture gained a date anchor.

How these were shown to fail: run against singlefs's 443 files, every reference-class red disappeared with
no false positives; the temporal check was cross-checked against its predecessor on the same kb set. 371
selftest cases pass.

## 0.0.54 — 2026-09-21

**Freezing evidence binds this round only; a change that did not reach the whole repository must register every file it skipped; and the body of a normative text may not point at a position.**

Rules (`rules/`):
- Three paragraphs added under "Evidence kept verbatim may not be edited afterwards" in
  `evidence-discipline.md`: the freeze holds within one round — once this round is committed, the next
  commit deletes the batch the previous one left behind, this round's stays, and this round's verification
  still works; to find what was deleted, go to the version history. Old evidence is a reference, not a basis:
  when an earlier conclusion is in doubt, verify it again rather than digging through old evidence; to
  overturn it, run another round under the project's own inference discipline. The check that body text
  matches its artefacts is judged against **this change**, not against the whole repository.
- New section in `show-me-test.md`, "When a change does not reach the whole repository, every file left out
  must be registered": when a norm, an operation or a change covers only some files, each file not covered
  goes into an exclusion table, one per line, with the reason after `#`. **No exclusion table means the whole
  repository must be changed.** The criterion is "does this sentence become false, or does some gate stop
  working, if it is changed". An exclusion pointing at a path that does not exist goes red, and the table
  must be readable by a single command.
- New clause 7 in `rules-discipline.md`, "No positional references in the body, and no self-reference":
  the scope is `rules/*.md`, `CLAUDE.md`, `agents/*.md` and `skills/*/SKILL.md`; the criterion is the same
  one `kb/*.md` is held to, with the per-word scope in `kb-discipline.md` clause 1. Write the position as a
  name — a section becomes its heading, a table becomes the thing it judges, a fact elsewhere becomes a link
  to the file it lives in. In a rule file carrying the `<!-- doc-lint:rule-definition -->` marker, only the
  examples inside backticks and 「」 are exempt; the body itself is still judged.
- The closing line of `show-me-test.md` changed from "the quality of the gate is this project's ceiling" to
  "the quality of the gate is how high this project's floor sits": inference 3 in the same file says the gate
  is **a floor, not a ceiling**, and the closing line used the same word for a different quantity.
- All three languages swept against clause 7: `CLAUDE.md`, `command-safety.md`, `engineering-philosophy.md`,
  `evidence-discipline.md`, `kb-discipline.md`, `machine-first.md`, `show-me-test.md`, `sop-first.md`,
  `writing-discipline.md` and `skills/gate/SKILL.md` now name what they used to point at. Forms the gate's
  patterns cannot reach ("the second line", "the paragraph above", "this table", "this file") were fixed by hand.

Scripts (`scripts/`):
- `sb superblock` dropped from the abbreviation list in `naming-lint.sh`: an abbreviation exists for one
  concept; when the concept goes, the line goes — it is not repointed at a different expansion.
- The reference checks in `doc-lint.sh` (contextual references, self-reference) now cover normative texts as
  well as `kb/*.md`: `rules/*.md`, `CLAUDE.md`, `agents/*.md`, `skills/*/SKILL.md`. They scan the body with
  examples carved out, so the tables that enumerate these very words do not judge themselves, and the failure
  message now distinguishes "kb body" from "normative body". New fixtures: `fixtures/doc-lint/rulesref`
  (red — all 6 positional references across `rules/` and `CLAUDE.md` must be reported) and `rulesrefok`
  (green — in a marked rule file, examples inside backticks and 「」 are not judged).

Cross-language (`I18N`):
- The Japanese `show-me-test.md` regained the paragraph it was missing (evidence is the same measure for
  everyone, and the submitter can apply it in advance).
- The English and Japanese `CLAUDE.md` wiring tables gained the agents row, which only the Chinese one had.

## 0.0.53 — 2026-09-20

**Rule files carry the how only: a fourth document discipline, a check that fails, and history cleared out of the rules in all three languages.**

Rules (`rules/`):
- New `rules-discipline.md`, covering `rules/*.md` and a project's `.claude/rules/*.md`. The body carries four things only (how, what to do and not do, what to do by default, which rule lives where); the criterion stays, the argument moves out; measurements, arguments and decision records lifted out of the body are deleted outright, with no new home — a shared rule's history goes where it always did, `CHANGELOG.md`, one section per version; a link to history must carry the deterrent "do not read it unless you are tracing where this came from", with not one word dropped; rule files keep no history section.
- The third row of the three-document table in `writing-discipline.md` now points at it; the authoritative statement of "`CLAUDE.md` and `rules/*.md` keep no history section" moves from `design-doc-discipline.md` into the new rule.
- All 14 rules, `CLAUDE.md`, `agents/INDEX.md`, `skills/crash-test` and `skills/decide` swept against the new rule: measurements, argument sections, decision dates and gate-discrimination write-ups deleted from the body; the body keeps the how. Section structure aligned file by file across the three languages.

Gate (`scripts/`, one copy across the three repos):
- New `rules-lint.sh`, judging seven things: record sections, argument sections, dated lines, explanatory paragraphs and half-sentences, lexical explanations, and history links with no deterrent. Four exemptions: dates inside 「」, threshold dates inside backticks, table rows (exempt from the last three), and files registered in the exclusion list. Its patterns are Chinese, so a repository of another language reports not implemented (exit 77) rather than passing silently.
- Two `gate.sh` stages: "rule discipline" scans this package's `rules/`, "rule discipline (project-local)" scans the project's `.claude/rules/`. Both also scan `CLAUDE.md`, `agents/*.md` and `skills/*/SKILL.md` — they are executed the same way rules are. A project needs no stage of its own in `.claude/gate.d/`.
- `selftest.sh`: 15 new rules-lint fixtures (each red fixture breaks exactly one thing; the green ones sit on the edge of all four exemptions); `gate.sh`'s stubs and wants updated for the new stages.

## 0.0.52 — 2026-09-19

**The ban on finding processes by pattern now also covers commands typed in a session; a new `scripts/proc.py` does the same work by process ID; checks within one script go parallel where they can, while "a bare `wait` swallowing the failures" becomes a failing check; shell-lint's S1 loses two false reds.**

Gate (`scripts/`, one copy across the three repositories):
- The criteria for `pkill -f` / `killall` / `pgrep -f` move from shell-lint into `lib.sh` (`PATTERN_KILL_RE`, `PATTERN_PGREP_RE`) so they are defined in one place; expanded, they are byte-for-byte the old S2 and S3.
- New Claude Code PreToolUse hook `scripts/claude-hooks/pattern-process-guard.sh`: judges commands typed in a session with the same criteria, command positions only. Heredoc bodies fed to non-shell commands are not judged; heredocs fed to a shell and the strings of `-c` and `<<<` are. A hit exits 2 and gives the process-ID alternatives. 19 samples (`fixtures/pattern-process-guard/`), each shown to flip under a breakage aimed at it. What it cannot reach is written in its header: prefixes outside the command-position table (`timeout 5 …`, `nohup …`, `ssh host '…'`) slip through, and quoted text that happens to follow `( | ; !` is refused.
- New `scripts/proc.py`: `find` (exact executable-name match, never lists the branch that issued the command), `wait` (by process ID, timeout required), `stop` (TERM then KILL, refuses itself and its ancestors), with `--selftest` and three breakage switches; selftest gains four cases. The selftest's sleep argument now carries the process ID: with a fixed number, the three language repositories running selftest in parallel saw each other's processes.
- shell-lint's S1 (an assignment inside a subshell does not reach the parent) loses two false reds. For a function whose definition and closing brace sit on one line, searching downward for the closing brace took the next function's line-initial `}` and counted the top-level assignments in between as its body (all 14 false reds in singlefs's research scripts had this shape); it is now judged on that one line. A direct call indented inside another function body was not recognized; leading indentation now counts as a command position. Samples onelinefunc (green), onelinebody (red), indentcall (green).
- New shell-lint check S6: a `wait` with no arguments in command position turns red. Its exit code is always 0, so however many of the parallel checks went red the parent process never sees it — a gate that can no longer go red after being made parallel is worse than a slow serial one. Where the exit code really is collected elsewhere, `# shell-lint:exit-collected <how it is collected>` on that line lets it through, and the reason may not be left out (a marker with no reason is its own kind of red). Samples: parallelwait (red, one of each form) and a correct parallel block with the marker added to good (green); three mutations each flip the one spot they aim at.
- selftest's six batches of fixture cases (doc-lint, gate-lint, shell-lint, pattern-process-guard, changelog-lint, naming-lint) now run in parallel: when handing work out each item writes its exit code to its own `.rc` file, and collection judges them one at a time in the order they were handed out — no part of the judging is parallel. However many items go out, that many must come back; a missing `.rc` turns red. All 350 verdicts are case-for-case identical before and after, and the stage went from 24.8 s to 21.4 s, 66% CPU to 105%. Measured while writing it: with `set -e` in force inside the subshell, a sample going red exited on that very line and never wrote the `.rc` — 119 cases all missing their exit code; taking the exit code inside an `if` fixed it.
- doc-lint's archaic-phrasing word list loses one false red: `是故` was hitting the ordinary word 是故意的 ("deliberately"), now `是故[^意]`; sample stylefalse guards this exclusion and two others.
- selftest cases 323 → 351.

Rules:
- command-safety: the "`pkill -f` / `killall` are banned outright" section adds the `proc.py stop`, `find` and `wait` forms; "typed command lines are out of its reach" becomes: the hook refuses them before they run, a project registers it once in `.claude/settings.json` (the snippet is given), and in a session without it only this text applies.
- command-safety gains two sections: "Within one script, run the checks in parallel when they can be" (the criterion, the three cases that do not go parallel, taking the degree of parallelism from `nproc`; once a gate is slow nobody runs it locally and what `sop-first.md` asks for — "runs locally, judges the same as the remote" — fails on the spot) and "Parallelism must not swallow the failures" (the measured table of which four forms do and do not collect the exit code, output must not go straight to stdout, however many items go out that many come back, and after making something parallel prove again that it can go red). The opening "five failing checks" becomes six.

## 0.0.51 — 2026-09-19

**The kb reference check gains the bare positional forms; several lessons measured on singlefs on 2026-09-17 and 09-18 go into the rules; current-state sentences carry no date, without exception.**

Gate (`scripts/`, one copy across the three repositories):
- doc-lint's dangling-reference check gains the bare forms without "see" (上述, 下文, 下表, 以下是, 逐条如下：, 上面三条 and the like).
  The criteria were measured over 357 kb files in singlefs: 103 new hits outside the old criteria, and read one by one, every one was a genuine reference;
  上面 / 下面 ("above" / "below") match only the forms that point at a position in the document, and 前面 / 后面 and 上方 / 下方 are not checked. Fixtures dirref (red) and dirrefok (green).
- The dangling-reference and self-reference patterns are first compiled once by grep on their own, and a pattern that does not compile turns red on the spot:
  that grep is wrapped in `|| true`, so a compile failure (exit 2) looks exactly like "no match", and writing a range of circled numbers turned the whole check silently green for every kb file.
  New selftest case "a pattern that does not compile turns red on the spot"; cases 320 → 323.
- Downstream: scanning singlefs with this version's doc-lint turns two genuine references red (`.claude/kb/experiments/154-…` line 8, "下文 H5…",
  and `.claude/kb/milestone/02-second-txn.md` line 266, "下面的数" and "下面引的六家"); singlefs fixes them.

Rules:
- kb-discipline: item 1 gains the bare forms and the gate's reach for "above" / "below"; under item 8, new "A dated snapshot of the current state is history too, and stays stuck on that day":
  a current-state sentence carries no date, and an existing one has its date deleted and its fact kept. Item 2 now says "dates go only with events",
  and the sentence "the old line at least carries a date" in verify-before-claiming's "Putting it into practice" is rewritten to match — the three used to contradict one another, and are reconciled as the user decided: current-state sentences carry no date.
- evidence-discipline: "An independent count that matches only the total does not confirm a breakdown"; "Sweep by the old wording, not only by the new names".
- test-discipline: new sections "Time phases inside the process under test, not in the loop that relays its output" and "An experiment must state which decision it measures for, and when enough is enough";
  "a positive control's answer must not sit anywhere the side under test can read it"; the list of what runs on people under "Which half the gate handles" gains these three.
- show-me-test: "The reach stops at `.claude/gate.d/`": research scripts and hooks elsewhere in the project need their own local stage handing them to both gate-lint and shell-lint
  (singlefs's research scripts: 84 gate-lint findings, 18 shell-lint findings); corollary 5, "A handed-back list that a machine confirms is complete is not thereby judged right".
- command-safety: new section "Once you start a background task or a subagent, re-check it on a schedule, and do not force it to end". Record-and-report-only applies to tools that detect stuck or spinning work;
  a hook that refuses one specific dangerous form is not covered (read broadly, the original sentence clashed with session-wrapup item 4).
- session-wrapup: "Do not write it into a session's private memory".

## 0.0.50 — 2026-09-16

**One full audit: three real bugs on the `--staged` path, doc-lint exempting the rules proper wholesale, and a
batch of leftovers from after 0.0.48, fixed together.**

Gate (`scripts/`, one copy across the three repositories):
- The `--staged` handshake variable `GATE_STAGED_FROM` leaked into the child processes the inner run started: the
  `gate.sh` that selftest runs nested took it as its own project root when looking for sibling directories, and the
  "upstream older than copy" / "copy behind upstream" cases went red by mistake — on 0.0.49, `--staged` in singlefs
  could not pass. A user-set `GATE_BASE` leaked into selftest the same way, and two show-me-test cases exited 3.
  `gate.sh` now unsets `GATE_STAGED_FROM` as soon as it has read it, and selftest starts every child with both
  stripped (`env -u`).
- `--staged` could not run on the SOP repository itself: the inner run used the source repository's scripts while
  `ROOT` was the temporary tree, so it was treated as a consuming project and went red with "version stamp missing",
  and the three stages that run only in the SOP repository silently did not run. When the source repository is this
  package, the `gate.sh` inside the temporary tree runs, and i18n-sync finds the sibling language repositories from
  the source repository's parent directory.
- `--staged` used a diff base one notch narrower than a direct run: the temporary tree is a detached HEAD,
  `@{upstream}` does not resolve, and it fell back to `HEAD~1` — so the "split it into two commits and it slips
  through" hole was open on that side (measured: direct run `origin/master`, `--staged` `HEAD~1`). The base is now
  computed in the source repository and passed in.
- shell-lint's S3 went red on `pgrep -f` only when the same line also contained one of the substrings
  `xargs|kill|until|while|if`: `pids=$(pgrep -f X)` with `kill $pids` on the next line, or `while` and `pgrep -f`
  written on separate lines, were all green, while `pgrep -f notify` was judged a wait loop because it contains `if`.
  Now any `pgrep -f` in command position goes red, with the fixture `pgrepsplit`.
- "Version stamp missing" recorded a FAIL but printed it through `warn` with no remedy; gate-lint only recognises
  `bad` / `die` / `✗`, so it could not see it. Now `bad` + `howto`.
- doc-lint's `rule-definition` marker exempted the whole file: put padding phrases or "originally X" into `rules/`
  and doc-lint stayed green, while the same sentence in the README went red at once. The body is now checked; only
  the examples quoted in backticks and 「」 are cut out before the word list is applied. The 14 rule files and
  `CLAUDE.md` move from "skipped" to "checked" (checked 14 → 29). Fixtures `rulesprose` / `ruleshiststate` (red),
  `rulesexample` (green).
- doc-lint excluded the installed copy with the wildcard `*/singlefs-ai-sop/*` plus a "don't exclude when ROOT is inside the package"
  exception, so the scan set depended on where the package lives: the same fixture `projok` reported "checked 1" in the zh repo and
  "checked 2" inside the singlefs copy, and once synced there, selftest went red on one case at once. Now `$ROOT/.claude/<family>/*`,
  relative to ROOT; a new case copies the scripts under a path containing `/singlefs-ai-sop/` and runs the same fixture.
- **`--staged` was silently swallowed when invoked through the project wrapper**: the wrapper puts the project root in `$1`
  and appends the user's arguments, while gate.sh hard-coded `$1 == --staged`. The command the rules and the skill recommend
  never entered that branch; the gate ran against the working tree and said nothing. Arguments are now order-free, and an
  unrecognised argument is refused.
- **Heredoc detection treated three non-heredocs as an opening** (`<<<` here-strings, `# … <<PY` in a comment,
  `$((1<<SHIFT))`), and from that line on the whole file went unchecked — the bigger the script, the likelier the hit.
  The delimiter rule now lives once in `lib.sh` as `HEREDOC_RE` (the `CMD_POS` precedent), and comment lines are skipped first.
- **`… | grep -q` at the end of a pipe**: grep exits on the first match, the upstream takes SIGPIPE, and under `pipefail`
  the pipeline returns 141, so the condition reads false. Past the pipe buffer (64 KiB) the check silently stops running
  (measured: the same uncounted-summary script is red at 4 lines and green at 338 KB; a 108 KB new file carrying tests was
  judged to carry none). gate-lint's G3, both places in show-me-test, and doc-lint's invariant-id lookup now use `grep -c`.
- **gate-ok recorded the HEAD at the end of the run**: a commit another session lands mid-run gets stamped as verified and
  then sits outside every later diff window. It now records the HEAD from the start of the run, and records nothing when
  `GATE_BASE` was set explicitly (which includes the inner layer of `--staged`).
- **The diff base took the upstream tip instead of the merge base**: after a fetch without a merge, the upstream tip carries
  commits the local branch does not have, so a clean working tree was judged "crates code changed with no test changes".
  A false red pushes people into working around the gate.
- **`GATE_BASE` was not validated**: one wrong letter (`orgin/master`) made `changed_files` fall back to the empty-repo path,
  show-me-test report "nothing to judge", the gate go green, and gate-ok advance. It is now refused with a remedy.
- **"Is the thing under the gate the SOP repo itself" compared `pwd`**: run through a symlink it was judged a consuming
  project — red for a missing version stamp, with the three SOP-only stages silently skipped. Now `pwd -P`.
- **Running gate-lint / shell-lint standalone inside a project reported the copy's fixtures** as the project's own
  violations. Both lints now exclude `$ROOT/.claude/<family>/`, matching what doc-lint already does.
- **One trailing space after a kb `## Revision history` heading voided the whole rule**: body scanning no longer stopped
  there, and the file was still reported as missing the section. Trailing whitespace is now trimmed before comparing.
- **`x="$(sed -n … I18N)"` exits 2 when I18N is absent**, and `set -e` takes the script down with no output (six sites: gate.sh, gate-lint, shell-lint, two in doc-lint, push-all; round four found two more).
- **pre-push ignored which ref was being pushed**: a feature branch, a tag, even `git push --dry-run` pushed the other two
  language repos **for real**. Only a master push triggers it now; `CLAUDE.md` states the hook's reach and the `--dry-run` trap it cannot stop.
- **Files seeded by install.sh were 0600** (`mktemp` permissions preserved by `mv`); now 644.
- `env.sh` now checks the tools the gate itself depends on and never checked: gawk, sha256sum, timeout, plus
  git ≥ 2.28, bash ≥ 4.3 and `sort -V`. `manifest.sh` pins its sort to `LC_ALL=C`; selftest isolates
  the user's global and system git config.

Round three (the items the first two audits left open, folded in as well):
- **shell-lint S5 knew one spelling**: `rm -rf "$d"/x`, `rm -rf -- "$d/x"`, and an unguarded second argument on the same line were all green. Now two steps: pick out `rm -r`, then check each argument for an unguarded variable path.
- **`--staged` failed when run from a git hook**: the hook's GIT_DIR is relative, points elsewhere once gate.sh changes directory, and the remedy said "run git worktree prune". The GIT_* variables are cleared up front; a failed worktree add prints git's own words and points at `worktree remove --force`.
- **`--staged` cleanup lives in the EXIT trap only**, so every exit path removes the temporary worktree.
- **The version-mismatch rejection hit an unbound variable**: the family name was defined dozens of lines later. Moved above its first use; its remedy no longer tells people to run git log inside a copy that has no .git.
- **Local stages each chose their own diff base**: gate.sh computes it once and exports `GATE_DIFF_BASE` to every stage.
- **"Nothing to judge" is kept apart from "judged"**: naming-lint exits 3 when there is no .rs and the gate records "not run"; doc-lint gains `--not-impl`, and a language without a word list lists those checks under not implemented instead of PASS.
- **gate-lint scans .py too**, applying only "a directly printed ✗ needs a remedy" (13 such lines in singlefs's lib-*.py had never been checked).
- **doc-lint's two "deprecated" patterns shared one message**, so deleting either stayed green; split, each with its own fixture.
- **install.sh could write the version stamp downward** when the copy was older than the stamp, and the downgrade travelled with the commit. Now refused. The wrappers say what to do when the copy is missing instead of bash's bare "No such file".
- **i18n-sync accepted only a `.git` directory** in three places, refusing worktrees. This release was built on worktrees, which exercised all three.
- **Dates may not be invented**: three fixtures and one skill example said 2026-01-01, more than half a year before this repository's first commit, and the gate stayed green. All replaced with real dates: fixtures use their own creation dates, the skill example uses `date +%F`. doc-lint checks history entries and measured-on dates, changelog-lint checks section dates, selftest checks fixture dates. The lower bound is the checked project's own first commit minus 7 days of grace (git is asked only when the directory is itself a repository top level and not a shallow clone, never an enclosing one), falling back to this package's start, 2026-08-26; the upper bound is today in the latest time zone (UTC+14). Why both ends are set this way: see round four.
- Cases added for gate.sh's judgment branches (local stages handed to both lints, show-me-test exit 3, not running the installed copy, .rs without Cargo.toml, `--staged` copying the ignored copy), all of which could be flipped to PASS with no case going red; bump.sh and the i18n-sync `--stamp` rejections had no coverage and now do.
- lib.sh drops the unused `added_lines`.

Round four (three models audited this release, one each on forward derivation, backward derivation and cross-check, over two rounds; the problems they found are fixed here too):
- **The date check judged real dates impossible.** The upper bound was the date on the machine's clock, and that clock is UTC: a same-day date written in Tokyo between 00:00 and 09:00 was judged "later than today",
  and 8 of singlefs's 194 commits wrote history entries in that window dated later than the commit's UTC date. The lower bound was pinned to the first commit, while work done before git init enters the first commit carrying the dates it was done on:
  singlefs's initial commit already holds 5 history entries from the day before, and against 0.0.50 as it stood before the handover its gate was red at those 5 places (measured during the audit).
  The upper bound now follows the latest time zone and the lower bound allows 7 days of grace (measured: only one day early); something like 2026-01-01 is still stopped. Four cases pin both ends, with the clock fixed by a fake `date`.
- **The machinery that names retired wrappers was deleted along with QEMU**, while the same release produced a new retired wrapper: singlefs's `.claude/scripts/lkmm.sh` forwards to a deleted script,
  install.sh refreshed the stamp as usual, and running the wrapper gave the remedy "the copy is not installed". The machinery is back, made generic; see the handover section below.
- **The unimplemented list stopped mentioning the acceptance criterion**: once the two QEMU keys were deleted, a project with no final-criterion stage wired in got not a word about it in the summary. Replaced by `最终判据` (final criterion), which names no apparatus; see below.
- **Two zero-output sites remained for a missing I18N**: doc-lint reading `this=`, and manifest reading `this=` and `reference=`. Both get `|| true`, with one case each.
- **selftest threw the stamping output into `/dev/null` while building translation fixtures**: once the stamp and its read-back disagreed in form, lib.sh's `set -e` took the whole self-test down at case 245,
  the remaining 58 cases never ran, and all that was left was exit code 1. On failure it now prints the original message before stopping.
- **Content unrelated to VMs had been deleted by mistake; it is back**: the "Test images always go in a temporary directory" and "Look before running anything destructive" sections of `command-safety.md`, and `mkfs`, `dd` and `lsblk` in its table.
  Crash-point replay needs images and mkfs just as much, and singlefs's code and scripts cite "Test images always go in a temporary directory" by its heading. The dmsetup check in `env.sh`, which is for the block-layer write recording used by crash-point replay, is back too.
- Wording: the "skip list" paragraph brought into `show-me-test.md` said gate-lint already checks `noskip`; no such check exists, so it now says this is not done yet;
  doc-lint's file-header comment still said `rule-definition` skips the whole file; the pre-push comment put the `--dry-run` trap in the README, when it is in `CLAUDE.md`;
  of the two "irrefutable" in `test-discipline.md`, the previous round had fixed only one; the date item said "five fixtures" where there are three, and the one place in the `fence` fixture that said 2026-01-01 becomes its creation date;
  the "sort does not understand -V" example in env.sh is rewritten so it can be checked (0.0.9 → 0.0.10 would be judged a downgrade, measured during the audit).
- The second audit round then found:
  - **When the machine's date does not understand `-d`, the date lower bound silently disappears**, and 2026-01-01 passes: the date check is called inside an `if` condition, which `set -e` does not cover.
    doc-lint and changelog-lint now try `date -d` once at the start and stop if it fails; env.sh checks this too.
  - **In a shallow clone the "first commit" is where history was cut off**; used as the lower bound, it misjudges more the older the project is. In a shallow clone git is not asked, and the bound falls back to this package's start.
  - **Not one `Measured (<date>` or `実測（<date>` in the en / ja repositories was checked**: only the Chinese `实测（` was recognised, and the unchecked half was not on the unimplemented list either. All three forms are recognised now.
  - **Retired wrappers were recognised only in the current form**: the three-line wrappers laid by 0.0.49 and earlier went unrecognised, and the stamp was refreshed as usual. Both forms are recognised now; a wrapper a project added from the template around a shared script that still exists does not count as retired.
  - **30 days of grace let through too many invented dates**: measured: only one day early; narrowed to 7 days.
  - **No selftest case covered "the working-tree fingerprint does not touch the real index"**: with the fingerprint changed to run `git add -A` directly on the real index, the computed tree was byte-for-byte identical and not one existing case went red,
    while every gate run would quietly stage the user's unstaged changes. One case added, comparing `git status` before and after the call directly.
  - Wording: the merged-in "Write conjunctions as conjunctions" section forbids `⇒`, yet the rule lines newly written in this release had 7 `⇒`; they become conjunctions, and the section now states that the gate does not check this and older text has not been swept;
    the "skip list" sentence in `show-me-test.md` no longer describes an exemption syntax that is not implemented; the `最终判据` passage now says to write the acceptance criterion into the project's kb first, and a stage that does only part of it does not write that key;
    three sentences that said model-based differential testing also needs a recorded write stream are corrected; the measured record in `session-wrapup.md` states that what it hit was the kind that commits without paths;
    the gate skill's stage table gains "Working tree unchanged during the run"; two section headings stacked together in gate.sh are separated; several comments in doc-lint and changelog-lint follow the grace change.
- Evidence that they go red: the 8 fixes the first audit round found — date upper bound, grace period, not looking up to an enclosing repository, retired wrappers, a template wrapper around a shared script that still exists not counting as retired, the two I18N sites, final criterion —
  plus 6 from the second round — `date -d`, shallow clones, the en / ja measured-date forms, old-form wrappers, 7 days of grace, the fingerprint not touching the real index — were each reverted to the old form, and each time the case aimed at it went red.
  Printing the original message when stamping fails has no dedicated case: it was verified by breaking the stamp read-back and watching the self-test stop at the first fixture build and print the original message.

Changes from another session over the same period, folded into this release as well:
- **The gate goes red when the working tree changes while it runs**: gate.sh fingerprints the working tree at the start and at the end (tracked files plus untracked files that are not ignored, computed with a copied temporary index, never touching the real one),
  and goes red when they differ; the remedy is to wait until the edits stop, or use `--staged`. Two selftest cases: editing a file mid-run goes red, staging alone mid-run does not count as a change;
  the "gate-ok records the HEAD from the start of the run" case now writes its content before the run and only moves HEAD during it.
- `show-me-test.md`, two paragraphs: reporting how many were checked is not enough — what was not checked must be listed one by one, with the list computed on the spot; the number in a success line needs a fixture pinning it too.
- `evidence-discipline.md`, two paragraphs: every number that enters a conclusion — first ask whether it was measured or guessed; the list a withdrawal sweep turns up must not be replaced wholesale — first tell whether each hit states the present or what happened on one occasion.
- `writing-discipline.md`, one section: "Write conjunctions as conjunctions; unpack noun strings into sentences".
- `session-wrapup.md`, two items: running without `--staged` goes red if the working tree changes; "commit only these paths" is not `git commit -- <path>`.

selftest 268 → 320 cases: the three rounds of fixes added 58, round four added 12, another session's changes brought in 2, and handing QEMU and herd7 over removed 20 (see below). Evidence that they go red: across three rounds, each fix was reverted to its old form, and each time the case aimed at it went red.
Four of those cases were fake on the first try and stayed silent under mutation: filler lines written as comments in the large-file fixture, an absolute GIT_DIR, a manual cleanup before die, and a local stage failing on its own and masking the lint verdict. Two mutations had broken the case statement's syntax and were redone as whole-line replacements. All were fixed until they went red.

Rules and documents (every language together):
- `command-safety.md`: five failing checks, not four — `pgrep -f` added; the S3 description now matches the script
  (any command position goes red); one padding phrase.
- `sop-first.md`: rejection shapes "two" → three; the two historical sentences ("17 `die` sites were exempt",
  "all exempt until now") deleted or turned into measured records.
- `show-me-test.md`: the local-stages sentence "until now it was in neither lint's scan" becomes a measured record.
- `test-discipline.md`: two "irrefutable" aligned with the section heading's "unfalsifiable"; "this section's main
  point" now names the rule.
- `verify-before-claiming.md`: the heading "whether it is settled and what it actually says are two different
  questions" loses its inner quotes, matching its two citations.
- `kb-discipline.md`: states that "this file" is outside the gate and rests on people. `design-doc-discipline.md`:
  doc-lint scans only `.md`; the code-comment clause rests on review.
- `engineering-philosophy.md`: the howto requirement is in `sop-first.md`, not `show-me-test.md`; the criterion
  sentence now quotes `machine-first.md` verbatim. `machine-first.md`: the paragraph duplicated word for word from
  `engineering-philosophy.md` shrinks to one sentence plus a reference.
- `code-discipline.md`: three disposition labels ("this reason dropped", "kept, and stronger", "left to types")
  folded into the six declared ones.
- `writing-discipline.md`: "Which half the gate handles" adds that the rules proper are checked too, with only the quoted
  examples exempt.
- skills: gate adds the `--staged` usage, lists every failure cause for gate self-check and shell discipline, says
  the rule manifest does not apply under the en / ja copy, and carries the new `rule-definition` semantics;
  crash-test's `gate-covers` keys gain `命名纪律（shell）`; decide: "本工程" → "本项目".
- templates: the three kb templates' relative paths to the rules become `../singlefs-ai-sop/rules/…`, which
  resolves from `.claude/kb/`; the project template's shell-lint comment lists everything.
- README: "clone" → "copy"; the three-gate passage said both "enforced by gate-lint" and "judged by people" — now
  the gate covers only the form of gate 3.
- en / ja: wording inconsistencies in the 0.0.48 / 0.0.49 translations fixed along the way (English "remedy" had
  been used for both 出路 and 改法; Japanese had two spellings each for "literal pid" and "VM").
- Round three: `test-discipline.md` and `verify-before-claiming.md` gain a "Which half the gate handles" section stating what is a check and what rests on people; `command-safety.md` gains "Three silent failures at a process boundary"; `code-discipline.md` states that shell naming discipline has not been back-applied to existing scripts; `sop-first.md` drops a countable claim; in the English and Japanese repositories the "Which half the gate handles" section title had two renderings each, now unified into one.

QEMU and herd7 are handed over to singlefs entirely. Only singlefs uses them, so how to test them, how to verify them and whether to gate on them are its own decisions; this package no longer tests or verifies either:
- `scripts/lkmm.sh`, `scripts/fetch-deps.sh`, `scripts/fixtures/lkmm/` and `templates/litmus/` are deleted. The gate has no LKMM stage.
- The unimplemented list drops the two keys `QEMU 真实负载` (QEMU real workload) and `QEMU 崩溃注入` (QEMU crash injection), replaced by `最终判据` (final criterion), which names no apparatus: the acceptance criterion is set by the project,
  and the item becomes "covered by whom" only when a project stage meets it, declares `# gate-covers: 最终判据`, and ran and passed this round.
- `install.sh` no longer lays `.claude/scripts/lkmm.sh` or seeds `litmus/` at the project root. Naming retired wrappers is now generic: any file in `.claude/scripts/` that matches the wrapper template (its current form or the form from 0.0.49 and earlier) character for character
  and whose shared script is absent from this release is named, and the version stamp is held back, instead of recognising only a hard-coded `qemu.sh`. The full wrapper text is written only in `wrapper_text`, so laying a new wrapper and recognising a retired one compare against the same text.
- `env.sh` no longer checks qemu-system-x86_64, fio or `/dev/kvm`.
- `i18n-sync.sh` drops the `.litmus` form of the provenance marker, and `install.sh` no longer recognises it when stripping markers; `manifest.sh` no longer counts `.litmus` in the translated list or the coverage check;
  the remedy in `show-me-test.sh` loses its two lines on concurrency and memory ordering.
- Rules: in `show-me-test.md`, "The final criterion is QEMU/KVM stress testing" becomes "The final criterion is set by the project". `machine-first.md` premise two no longer names herd7 / LKMM,
  and states that the tool, its discriminating power and its binding to code are the project's own decisions, with the basis pointing at singlefs's kb; the two kinds of "model" in its table are written apart, and the one that gets exhausted is called the "formal model".
  `command-safety.md` drops the "QEMU virtual machines must write their pid to a file" section; in the sentence on waiting for a process to end, "things like VMs" becomes a process you did not start yourself;
  the result-collection sentence's "BIOS escape sequences, kernel logs, serial-port noise" is rewritten without naming a source; the measured record on subshell assignments no longer names a QEMU harness.
  `test-discipline.md`, `code-discipline.md` and `sop-first.md` follow.
- Skills: crash-test drops its LKMM and QEMU sections, and its `gate-covers` keys are `模型对拍` (model-based differential testing), `崩溃点重放` (crash-point replay), `最终判据` (final criterion) and `命名纪律（shell）` (naming discipline for shell); gate drops its LKMM row.
  The project template and README follow; GLOSSARY's "control case", previously defined in terms of litmus, becomes the umbrella term consistent with `test-discipline.md`: a positive control or a real baseline.
- selftest drops the lkmm fixtures and the litmus provenance markers, two groups, 20 cases in all; the 3 retired-wrapper cases are now built from lkmm.sh. Names like `stop_vm`, `HAS_KVM` and `KERNEL_PATH` in the shell-lint fixtures become neutral ones.
- The removed text as it stood is kept in singlefs under `.claude/handover/qemu-herd7/`.
- **This release does not bump the version, so the gate gives no sign that the rules changed**: singlefs's version stamp is already 0.0.50, the `规范版本` (spec version) and `副本与上游同版本` (copy and upstream at the same version) stages stay green, and syncing rests entirely on people.
  When syncing, install.sh stops at two places: the two litmus lines in `.claude/install-owned` (this package no longer lays those paths) and the `.claude/scripts/lkmm.sh` wrapper (its target is deleted);
  it stops at the first one first, and the second shows up only when you rerun after fixing it. The gate stops at one: the `# gate-covers: QEMU 真实负载` header of `gate.d/55`, a key no longer on the list.
  By what stage 55's header says, it runs a real workload plus two controls that must go red, with no crash injection, so the line should be deleted; once the acceptance criterion is written into the kb and the stage does all of it, write `最终判据`.
  Nothing shared judges `litmus/` any more; to keep judging it, wire the handed-over `lkmm.sh` in as the project's own stage. Other places that will not go red but no longer tell the truth after syncing are listed in the README of the handover directory.

Not touched: in `evidence-discipline.md`, "five such claims were found…" — the parenthesis counts only four; the
original record is in singlefs and cannot be verified here. Seven GLOSSARY terms unused anywhere in the repository,
pending verification; a batch of dates in the changelog-lint and doc-lint fixtures are earlier than the day the fixture was added (for example, a fixture added on 2026-09-10 says 2026-09-01), all within the bounds.
They are invented version sections and history entries inside fixtures, not placeholder dates like 2026-01-01; this release leaves them, and whether to change them is undecided.

Two more were deliberately left. The "Which half the gate handles" section for `evidence-discipline.md` was not added: this release takes in another session's two paragraphs in that file, and adding the section would need another round of audit. Trimming the case paragraphs and merging duplicated criteria in the rules was not done: what would be removed is evidence, and when in doubt it stays.

## 0.0.49 — 2026-09-14

**Four gate gaps found while wrapping up 0.0.48, fixed together.**

- `gate.sh --staged` leaked its temporary worktree whenever the inner gate went red: the outer script ran
  "inner; rc=$?" under the `set -e` from lib.sh, so a red inner gate made the outer one exit on that line and
  cleanup never ran — and red is exactly when you want the result. Measured on fresh repos: worktree
  registrations went 1 → 1 on a pass and 1 → 2 on a failure. The exit code is now taken inside an `if`.
- `project_root` only recognised a `.git` directory, while a git worktree's `.git` is a file; nine scripts use
  `${1:-$(project_root)}`, so run without arguments inside a worktree they walked up to `/` and exited 1 with no
  output under `set -e`. A `.git` file now counts, and when no root is found it says so and gives a way out.
- "Copy matches upstream" reported "copy behind upstream" even when the copy was newer, which pointed the wrong
  way (re-copy the copy, and get the old version back). It now splits by direction: an older upstream is reported
  as such, and the way out is to update upstream.
- `install.sh` re-seeded templates a project had deleted (`put` only refuses to overwrite existing files). A file
  listed in install-owned and deleted by the project is no longer laid down again.

selftest: 267 cases (+7: --staged cleanup on red, finding the root inside a worktree, saying so when there is no
root, the two version directions, and not re-seeding an owned-and-deleted file plus its read-back). Each of the five
fixes, reverted one at a time, turns red on the case written for it.

Two measured lessons another session had left uncommitted in the zh working tree are folded into this version as well
(they had no version bump, no manifest refresh and no translation):
- `command-safety.md`: `pgrep -f` inside a wait loop matches the loop's own command line and never exits; wait on the
  literal pid (`kill -0`) or with `wait`. The S3 check in `shell-lint.sh` extends to command position after `if` /
  `while` / `until` / `!` (`CMD_POS` in `lib.sh` is the one definition), with the fixture `pgrepwait`.
- `evidence-discipline.md`, "A criterion can be written wrong too", gains a fourth form: the remedies a pre-run clause
  offers do not reach the cells that were hit; the three questions to ask after a hit become four.

selftest gains one more case for this: 268 in total.

## 0.0.48 — 2026-09-14

**singlefs's `crates/` now has code, so the LKMM and QEMU gates change with it.**

LKMM (`scripts/lkmm.sh`):
- **Controls are recognised by content**, no longer by filename alone: with comments and the first line
  stripped, a control may only drop barrier lines from its Never, or relax `smp_store_release` /
  `smp_load_acquire` to `WRITE_ONCE` / `READ_ONCE`, at least once. By filename alone, a "control" with a
  different `exists` or reader passed; with colliding prefixes (`a` and `a-b`), `a-b`'s control was also
  counted as `a`'s.
- **Every Never must be bound to code**: its header states `singlefs-models: <path>::<function>`; the gate
  checks the file exists, the `fn` exists, and some `.rs` under `crates/` spells out the litmus filename.
  One that models no code writes `none — <reason>`. herd7 judges only the shape in the litmus, so if the code
  changed its order and the litmus did not, the verdict stayed Never. The template `commit-publish.litmus`
  is marked `none`.
- New `--static-only`: runs only the checks that need no herd7 and exits 3 even when they all pass. selftest
  feeds its fixtures through it, so their verdicts no longer depend on whether the machine has herd7.

QEMU:
- **Removed the shared `scripts/qemu/run.sh` and the gate stage "QEMU harness self-test" (`GATE_QEMU`).**
  It attached no disk, took only shell scripts and captured no results; singlefs wrote its own VM harness for
  that reason, and gate stage 55 uses that one — the shared harness's self-test proved something nobody used.
  The VM harness belongs to the project; the rules it must keep remain in `rules/command-safety.md`.
- `install.sh` no longer lays down `.claude/scripts/qemu.sh`; an untouched old wrapper left in a project is
  named, and the version stamp is not refreshed until it is removed.

`gate.sh`:
- **Projects declare coverage of the unimplemented list**: a local stage's header states
  `# gate-covers: <item>`; only when it ran and passed this round does the item become "covered by which stage".
  A key not on the list is red. The list splits "QEMU crash injection" (the final acceptance criterion) from
  "QEMU real workload". Before, the list was hard-coded: singlefs ran crash-point replay and the real-device
  stage on every gate run, and the summary still printed "nothing under test" and "crash consistency is not
  yet in the gate".
- A local stage exiting 77 is recorded as "not run this time" — not a pass, and not coverage.

Rules follow: `show-me-test.md` (the VM harness belongs to the project, coverage declarations, exit 77) and
`machine-first.md` (controls by content, litmus bound to code); the `crash-test` and `gate` skills and the
project template follow as well. The `gate` skill also gains the "Unimplemented stages" section the zh source
has carried since the first version and this translation had been missing.

## 0.0.47 — 2026-09-13

**Three-way consistency check on 0.0.46, fixing 4 translation issues and 1 drift in the zh source itself.**
Four agents each did a paragraph-by-paragraph semantic check of the zh / en / ja versions of
`evidence-discipline.md`, `show-me-test.md`, `test-discipline.md`, and `verify-before-claiming.md`
(show-me-test came back clean). Fixes: `verify-before-claiming.md`'s English had dropped a bold emphasis
("does not mean you know what it settled on"); the same file's "factual corrections from someone else"
had been narrowed to "the user" / "利用者" in both English and Japanese, inconsistent with
`pushback-discipline.md`'s rendering of the identical zh sentence ("someone else" / "他人") — restored to
match; `test-discipline.md`'s English had conflated "作废条款" (discard clause) with "失败条款" (failure
clause) at one site — restored to "discard clause"; `evidence-discipline.md`'s Japanese rendered "门禁" as
both "門番" and "ゲート" in different places — unified to "ゲート"; the English "判据" had drifted to
"Test" at one site — restored to "Criterion". Also found a drift in the zh source itself: the self-check
table had grown to 6 rows over past additions while the body text still said "这四条" (these four) —
corrected to "这六条" (these six).

## 0.0.46 — 2026-09-13

**Seven lessons measured on 2026-09-13 added to four rules; the gate is unchanged.** `evidence-discipline.md`: the
self-check table under "Never pick the conclusion first and then build a model for it" gains a row (is this number a
function of some parameter that was never swept); "An arm's definition is nailed down before the run too" gains a
paragraph — revising an arm or a criterion before the artifact runs is legitimate, but the pre-run registration must state
what changed, which unit-test reading it rests on, and that the moment was before the artifact; a new section "A criterion
can be written wrong too: when it fires, first decide which kind it is" lists three forms (the hit does not tell the arms
apart, the discriminator cannot be observed, the hit is filed under the wrong criterion) and the three questions to ask
first. `test-discipline.md`: a new subsection under the failure-clause section, "Do not write a criterion as a
conjunction; a threshold must not be a tautology of the arm's definition", and a new section "An endpoint is not a
trajectory: a quantity a clause feeds into a predicate must be reported as a trajectory". `show-me-test.md`: a
cross-apparatus check may pin only the value, not the quantity — two quantities get two registered names, each pinned to
its own value. `verify-before-claiming.md`: truncated output is a narrow claim too; before saying "only these places",
do not truncate — count first.

## 0.0.45 — 2026-09-11

**`gate.sh --staged` cleans up its temporary worktree when interrupted.** A Ctrl-C used to leave the worktree registered
in the repository, needing a manual `git worktree prune`; the worktree is now removed by an INT / TERM trap before exiting.
selftest gains a case: a project stage that sleeps 20 seconds gets INT sent to its whole group mid-run, and afterwards the
repository must hold exactly one worktree registration; with the trap removed the case goes red.

## 0.0.44 — 2026-09-11

**`gate.sh --staged`: run the whole gate on HEAD plus the index only.** When several sessions share a repository,
the working tree mixes in other sessions' unfinished changes and untracked files, and a red gate on the working tree
cannot say whose it is — `session-wrapup.md` item 4 could only ask you to check file by file. The gate now applies
`git diff --cached` onto HEAD in a temporary worktree and runs the whole gate there: other sessions' uncommitted changes
and untracked files stay out, and whatever goes red is what this commit brings in. An untracked SOP copy is copied into
the worktree as-is, and sibling upstream repositories are still looked up from the original project root. It came from a
singlefs wrap-up on 2026-09-11: the working-tree gate went red in five stages, three of them from another session, and
only a hand-built worktree told them apart. selftest gains three cases: an unstaged violation does not count under
`--staged`; without `--staged` the same violation must count (proving the stage would go red — without this case a green
`--staged` cannot tell "left out" from "never red"); a staged violation counts. `session-wrapup.md` item 4, second
bullet, gains a sentence on how to use it.

## 0.0.43 — 2026-09-11

**`i18n-sync.sh --update` refreshes each translation repo's `SOURCE-MANIFEST.sha256` itself; nobody copies it by
hand any more.** When 0.0.42 went out, `--update` was rejected as "behind" because en / ja still held the old
manifest, so none of the shared files were synced — that step used to rely on someone remembering to copy zh's
`MANIFEST.sha256` across. Now, when `--update` finds SOURCE-MANIFEST behind or missing, it first checks every
translation's provenance stamp: if all of them match the current source it refreshes SOURCE-MANIFEST from this
repository's manifest and reads it back; if any file is missing, unstamped or translated from an older source, it
does not copy and names those files. The per-file check is now a single function, `stale_articles`, shared by this
step and the existing check 5. The two howto lines that told people to copy by hand now say to run `--update`, and
the three READMEs say the same. `selftest.sh` gains 5 cases: after retranslating and stamping it copies and the copy
matches the manifest byte for byte; without retranslation it does not copy and SOURCE-MANIFEST is untouched; a
missing one gets created.

## 0.0.42 — 2026-09-11

**Pushing now checks and pushes every language repo together.** 0.0.41 was pushed for zh only, leaving en and ja
two commits behind: the remote carried three languages stating different versions of the rules, and nothing
complained, because the gate runs locally and cannot see the remote. New `scripts/push-all.sh` and the git hook
`scripts/githooks/pre-push`: set `core.hooksPath` once in each language repo, and from then on pushing any of
them first checks every language repo (on master, clean working tree, same VERSION, its own gate green); only
when all pass does it push the other language repos and then let this one through. If anything fails, nothing
is pushed; if a push is rejected halfway, it reports which repos already went out. When you push from a git worktree,
git gives the hook an absolute `GIT_DIR` for this repo, which overrides `git -C`, so the script clears it
first — otherwise checking and pushing the other language repos would land on this one (pushing from an
ordinary clone, the hook sees no such variable). `selftest.sh` gains 10 cases that go through a real
`git push` → hook path with local bare repos as remotes. `CLAUDE.md` says how to enable it.

**Four rule additions, from traps hit in singlefs this round.** `command-safety.md` gains "a script with a gate hands
over its output only after judging it": output first and judge later, and the caller's redirect file keeps an output
judged void that looks just like a valid one. `evidence-discipline.md` gains two: when an arm's definition says both how
it is done and what that achieves, the first must imply the second, or the legs judging by different sentences are
judging two different arms; and an extreme from a sweep that lands on the sweep's endpoint is not a measured number and
can only be written as "≤ endpoint". `session-wrapup.md` item 4 goes from three assumptions to four: creating a new file
may overwrite another session's freshly written uncommitted file, so create new files exclusively.

## 0.0.41 — 2026-09-10

**New `rules/code-discipline.md`: how machine-first lands in code.** There is one principle: past best
practice does not get to decide for us. `machine-first.md` said why the old rules need re-examining and
how to examine them, but not how to write code afterwards; the naming point (no length cap on names, no
abbreviations) lived in `engineering-philosophy.md` as a review criterion, not a rule. The new file turns
these into rules: names, branches, types, errors, functions and nesting, comments — plus a table grouped
by source: 85 popular practices in 10 groups from *Clean Code*, SOLID, *Refactoring*, *The Pragmatic
Programmer*, the Rust API Guidelines, the Linux kernel coding style and others, each with a disposition
and how we write it. The code-level conclusions moved over from the other two files, which keep only the
philosophy and the design- and process-level tables; the abbreviated names in the moved examples
(`dev`, `m`, `Lba`, `commit_txn`, `num_`) are spelled out.

The same version tightens six statements after review: path count measures control flow only and is not
the whole of verification difficulty — a loop's iteration bound, cross-iteration state and early exits
must be stated separately; the ban on wildcard arms applies to closed sets, and where the semantics allow
unknown values, "unknown" becomes an explicit variant and the `match` stays exhaustive; the unit of "one
concept, one name" is the semantic concept, not the word; a name that stands without its module path is
stated as a deliberate choice to carry namespace information in the name; `as_` / `to_` / `into_` are
conventions, not guarantees, with the C-CONV table as the authority; error variants are split by the
decision the caller must make, not expanded one per underlying cause. "A bounded path count means it can
be verified" in `engineering-philosophy.md` and `machine-first.md` becomes a necessary condition
accordingly.

**New gate stage "Naming discipline" (`scripts/naming-lint.sh`).** It scans the names we declare in
every `.rs` in the project and flags single letters and common abbreviations (a list of 144, each with
what to write instead). A project registers domain abbreviations in `.claude/abbreviations` — and may
register its own numbers as a class (`e<数字>`) — and declares directories or single files not to scan
in `.claude/naming-lint-exclude` (when sweeping old code, list files one by one and delete a line as
each is fixed); both need a reason. The in-line exemption is
`// naming-lint:external <reason>`. Method names in trait implementations, `extern` blocks and file
names fixed by Cargo are not judged. Names in shell scripts are not yet a check; `gate.sh` lists it
among the unimplemented stages.
12 fixture sets; 39 mutations applied to a copy (removing one exemption, one kind of declaration site,
one step of stripping comments or strings) were all caught by the fixtures.
A dry run on singlefs's research code (119 files, 16792 names, no abbreviations registered) reported
7246 hits; sampling each kind of hit found two kinds of false positive, both fixed: `lib.rs`, whose name
Cargo fixes, and the English article `a` in the middle of a name.

**`scripts/check.sh` runs clippy with seven more code-discipline lints**: `wildcard_enum_match_arm`,
`allow_attributes_without_reason`, `cast_possible_truncation`, `cast_sign_loss`, `cast_possible_wrap`,
`undocumented_unsafe_blocks`, `shadow_unrelated`. Measured on a sample crate: with one violation of each
planted, all seven went red; the version written per the rules passed all four steps — format, clippy,
build, unit tests.

**`doc-discipline.md`, `writing-economy.md` and `writing-style.md` are merged into
`rules/writing-discipline.md`.** All three govern text written for people (who it is for, how long, how
it is said). The merged text was compared line by line: no sentence of the three bodies was lost; only
the sentences pointing from one of the three files to another were dropped. Everything that referenced
them now points at the new file.

**doc-lint's rule-list check extends to the template and to projects.** It used to check only that the
SOP repository's `CLAUDE.md` and `rules/` match item for item; now `templates/CLAUDE.project.md`, and a
project's `CLAUDE.md` against its installed copy, are checked by the same criterion.
Two measured gaps forced this: the template has never referenced `pushback-discipline` since it was
added in 0.0.31; singlefs's `CLAUDE.md` has never `@`-referenced `engineering-philosophy`, `sop-first`,
`pushback-discipline` or `writing-style`, so those four were never loaded into context in singlefs
sessions. The template is now complete.

`GLOSSARY.md` revises the notes on "abbreviation" and "path count" and adds "abbreviation registry" and
"wildcard arm".

## 0.0.40 — 2026-09-10

**New gate stage "CHANGELOG continuity" (`scripts/changelog-lint.sh`): every version gets its
own section, and the newest section is `VERSION`.** Version discipline only asks whether the
spec proper changed without a `VERSION` bump; it never asked whether the CHANGELOG kept up.
Measured: in 0.0.39 `VERSION` went from 0.0.35 to 0.0.39 while the CHANGELOG in all three
language repositories skipped 0.0.36, so that version's two changes were recorded nowhere —
every gate was green, and it took a paragraph-by-paragraph read of the diffs to see it.

It judges the whole file, not a diff window: second-level headings may only be
`## x.y.z — YYYY-MM-DD`, and the last one may be an undated tail such as "x.y.z and earlier";
the newest section equals `VERSION`; each pair of adjacent sections must be immediate
successors (patch +1, minor +1 with patch reset, or major +1 with the rest reset) — a gap, a
duplicate or a reversed pair is red, and so is having no section at all. It runs only in the
SOP repository itself, and each language repository judges its own CHANGELOG. `CLAUDE.md` gains
one sentence on its first screen, and `skills/gate/SKILL.md` adds it to the stages that run
only in the SOP repository.

## 0.0.39 — 2026-09-10

**`rules/verify-before-claiming.md` gains a section: you checked the narrow claim and
then stated the broad one.**

The file previously covered two things: check external state before stating it, and
"is it settled" versus "what does it actually say". Both assume the failure mode is
**not having checked**. This section covers the other one — **you checked and it still
failed**: you did run the command, you did read the file, you are holding a verified
proposition, and **the error is that the sentence you then said is wider than it**.

The test: the sentence you are about to say — are its subject and scope exactly the
ones you just checked? You checked "this path is blocked", so you may say "this path is
blocked", not "it cannot be done". You checked "this file does not say it", so you may
say that, not "nothing in the repo says it". What to do: take the broad sentence as a
proposition to be proved, ask "what cases would I have to rule out for this to be
true", and rule them out one by one; if you cannot finish, shrink the sentence back to
the range you actually finished.

Measured in singlefs (2026-09-10, twice on the same day by the same person):
(1) checked "`sudo` is blocked by the sandbox" ⇒ wrote "root is unavailable, so this
observation cannot be made", while another path in the same repo **does not need that
privilege** and the docs say word for word that it was measured working ⇒ a whole round
with zero observations, and the recorded reason was false.
(2) checked "this object is not listed in that class rule's enumeration" ⇒ wrote
"nothing in the repo covers this cell" and framed an entire experiment on it, while
**the class membership is stated in two other files** and the class rule covered it all
along ⇒ the framing was void and the same owed-check entry got written wrong twice.

⇒ The section closes with one more note: "is this object covered by a clause" is
especially prone to this, because **a clause can live elsewhere and cover it by class**
while the object's own section says nothing; before judging, grep its name across the
whole repo and see whether it has been placed in some existing class.

## 0.0.38 — 2026-09-10

**Two additions, each folded into an existing section; both belong to the family
"the clause is still there but has stopped doing anything".**

**`rules/evidence-discipline.md`, under "After a re-run, check the prose back against it",
gains a second form: it is not the number that drifted, it is the qualifier that went
missing.** That section used to cover numeric drift only — the prose says 1.475x while
the artifact says 1.625x, and the interval assertion cannot catch it. But prose and
artifact can disagree another way: **every number is true, and the conclusion is wider
than the artifact supports**, because the table in the prose dropped a whole parameter
dimension. When a number drifts you still have two numbers to lay side by side; when
the qualifier is gone **there is nothing to compare against**. The test: when a
conclusion says "only A buys you this", go read the artifact for **the non-A arm at
every parameter point**; if the table in the prose has no column for that parameter,
the word "only" does not hold.

Measured in singlefs (2026-09-09): an experiment's prose said "the one thing only
clustering buys is the reclaim cell … neither other arm can free a single segment",
while in the same stored artifact another arm was **identical cell for cell** at the
non-interleaved point; the table in the prose had no interleave-step column. **The
harness's assertion scope had been right all along** — the unit test pinned that
parameter and said so in the assertion message — what shed the scope was the prose.
The rerun was byte-identical and **the gate was green**. That conclusion had already
been inherited in three downstream places, one of them the very decision item it settled.

**`rules/test-discipline.md`, under "a failure clause must not make the conclusion
unfalsifiable", gains the converse: the antecedent can be written backwards, and once
it is, it never fires.** The main rule covers "the clause makes the conclusion
impossible to overturn"; this one covers "the clause itself can never be triggered".
Written backwards does not look like **wrong**, it looks like **did not fire** — and in
a round report, "this clause did not fire" is indistinguishable from "this clause was
checked and the conclusion is fine". What to do: **after writing each failure clause,
immediately write one sentence saying what observation would trigger it**; if you
cannot, you wrote it backwards or you wrote it empty.

Measured in singlefs (2026-09-09): a pre-registered clause said "if some arm's benefit
appears only on the **non-interleaved** workload ⇒ record the condition as unknown",
while that round's finding was that the benefit appears only on the **interleaved**
one ⇒ the antecedent was identically false, it never fired once, and it should have.
The person who wrote the clause self-reviewed twice without seeing it; another leg
caught it by checking the antecedent word for word.

## 0.0.37 — 2026-09-09

**`rules/evidence-discipline.md`, under "Never pick the conclusion first and then build a model
for it", gains a section: an arm's definition is nailed down before the run too, and there is
exactly one admissible path when a failure clause fires.**

The existing text gave only prohibitions — criteria, thresholds and void clauses are fixed
before the run, "do not go back and change the criteria", "do not loosen the rule afterwards
and then declare victory" — but **no admissible path**. So when a failure clause actually
fires, only two options remain: pretend it did not, or throw the whole round away. And when
an arm is loosely worded, the attack hits **its weakest reading**; "clarifying" the arm into
the strong reading and declaring it the winner changes no criterion on paper and is post-hoc
modelling in substance.

The three steps added: **record the loss** under the weakest reading, **tighten only** (the
new form must be judged at least as harshly by the original criteria), and **state where it
tightened** (if you cannot say what it demands more of, it is a loosening). It also points out
that the first step is the one people skip, and that once skipped, an honest tightening and a
"loosen it, then declare victory" read identically on the page.

Measured in singlefs (2026-09-09): in a three-way round, a backward-reasoning leg ruled an arm
out under the failure clause written before the run, on the grounds that it did not cover field
order. On checking, the arm as registered had never said it projected scalars only — what was
hit was its weakest reading. The verdict followed the three steps, and the tightened form went
into that decision's write-up.

## 0.0.36 — 2026-09-09

**`rules/evidence-discipline.md` gains the converse of "Withdrawing a number or a conclusion
also means sweeping for who cites it": a withdrawal's rationale collapsing does not bring the
withdrawn conclusion back.** A withdrawal is a verdict; its rationale collapsing only means that
verdict lost its grounds, not that the opposite holds, and bringing the original back takes a
fresh argument. And after a withdrawal the slot usually already has another rationale holding it
up, which you miss entirely if you stare only at the withdrawn one. What to do: ask three
questions in order — which rationale holds the slot today, does it stand up on its own, and has
the re-argument for reviving the withdrawn one actually been done.

**`skills/decide/SKILL.md` gains item 7: an open item's question must have exactly one
reading.** Write out each reading separately; if they get different answers, the question is
not finished — settle the question before arguing the rationale.

Measured in singlefs (2026-09-09), both from the same slot: a rationale was withdrawn on
2026-09-06 for being "mutually exclusive with X", X was cancelled the next day, and the asker
asked for a re-judging, pointing toward revival. The three things the backward-reasoning leg of
a three-way argument hit have nothing to do with whether the exclusivity still holds: another
document had left a replacement rationale that does not depend on it that same day; each of that
replacement's two supports is broken; and the slot is not even asking what the withdrawn
rationale answered — its question, "does it need equal integrity", had two readings (the thing's
own bytes, or the target it points at), the withdrawn rationale answered the first and the
wording asked the second. The slot sat stuck for three days across two rounds of argument, and
closed on the spot once the question was pinned down.

## 0.0.35 — 2026-09-06

**`rules/show-me-test.md`, in "turn traps you have hit into checks that fail", gains a
subsection on reach: a check standing inside one apparatus does not govern the next one.**
Assertions and mutation testing only take effect inside the apparatus they live in; stand
up a second apparatus, model the same thing again from scratch, and that check will not say
a word.

Measured in singlefs (2026-09-06): a counting model took the "capacity × fill rate" budget
for the number of objects of one kind and added a second kind on top of it, which is 126%
of a disk's worth of objects; fixed the same day, with an assertion left behind to go red.
Hours later another model made the same mistake (135%), and that assertion, living in
another apparatus, said nothing — the new apparatus had its own unit tests green, every
mutation caught, the gate green, while the two models reported numbers 1.5× apart for the
same physical quantity with nothing comparing them, and the wrong number went into a
settled clause.

The criterion therefore changes from "was this trap turned into a check that goes red" to
"**which layer is this trap on**": a trap in the behaviour of one piece of code takes a
check next to that code; a trap in the **measurement basis** (how the same quantity is to
be computed) takes a **cross-apparatus** check that forces the two onto the same number.
The quick criterion is "stand up a second apparatus and do it again from scratch — would
you step into it twice?" The section also names where whoever fixes the trap stops most
easily: they really did turn it into a check that goes red, the evidence is complete and
the gate is green, so they never ask again how far that check reaches.

**`rules/evidence-discipline.md`, in "quote an artifact by copying the line whole", gains a
subsection: after a re-run, check the prose back against it — a green replay does not mean
the prose is right.** The replay pins which range the conclusion lands in, and the wider
that range, the further the prose can drift inside it. Measured: an experiment's prose said
1.475× / 22.33× / 5 123 506 ns while its own kept artifact says, verbatim, 1.625× / 30.36×
/ 5 199 857 ns; all three sit inside the range assertions and the gate was green. The same
subsection governs claims a single command could count — "N unit tests", "M mutations", "K
lines of artifact" — five of which were found disagreeing with the source or the artifact
in one repository on one day.

Both are rule text only, with no new gate stage: a cross-apparatus check first needs a
machine-readable annotation on artifacts saying which quantity a number is, and this
package has none; the machine-checkable place for counting claims is each project's own
local stages.

## 0.0.34 — 2026-09-06

**`rules/evidence-discipline.md`, in the section on sweeping a new criterion back over the
entries already on the books, gains a subsection: withdrawing a number or a conclusion
also means sweeping for who cites it.** Same discipline, different object, and it hides
better — whoever withdrew it usually did sweep a few places, so they have every reason to
believe they finished, and the one they missed surfaces days later.

Measured in singlefs (2026-09-06): when the width of a location entry was rewritten, that
decision's own text said "this item settles a number that never went through the decision
process and had already been consumed", and it named and swept two downstream derived
numbers. Three days later a third citation in another document still carried the old
value, was copied into the background material of a three-way argument, all three legs
inherited it, and every argument resting on that number was voided for the whole round.
Two places swept, one missed, and the one who swept did not know it.

The criterion is written as: you have finished withdrawing only when you can produce the
list of everything in the repository still using that number. The scope is stated as the
whole repository rather than memory, because memory hands you exactly the easy ones. The
section also states that this and the existing "background material fed to a multi-party
argument must itself be checked first" are two ends of one hole, and that both ends have
to be plugged.

Rule text only, no new gate stage: there is no machine-checkable form today, since
deciding that a number was withdrawn needs a withdrawal registry and this package has
none. A consumer that wants the check should put it in its own local stages.

## 0.0.33 — 2026-09-06

**`install.sh` learns to tell "the project has taken this file over" from "the project is
behind upstream".** It used to judge only "differs from the upstream template", and the two
look identical under that test. But the kb skeleton and the skill stubs exist to be edited
by the project — so **any project that touches its own kb can never refresh its version
stamp again** after the first install, and gate stage 0 stays red forever. Measured on
singlefs: all 12 "behind" files were the project's own edits (`.claude/kb/INDEX.md` carries
36 lines of the project's own wording).

A project lists the files it has taken over in `$ROOT/.claude/install-owned`, one entry per
line, `<relative path>  # why`. **The reason is mandatory**: taking a file over means
upstream changes to it will never reach you again, and the reason column is where that gets
faced head-on. The list is always reported in the output — quietly skipping a few
comparisons looks exactly like this guard never having been implemented.

Two things go red: no reason given; and a path `install.sh` does not lay down at all (such
an entry does nothing, while leaving people believing that file is already exempt). **A
broken list blocks on the spot**; the version stamp is not refreshed past it.

The `README.md` line claiming the version stamp "refreshes every time" was wrong and is
fixed here — it had long since parted ways with what `install.sh` actually does.

Five mutations run one at a time. One of them exposed a blind spot: deleting the "a broken
list blocks" branch left both existing fixtures **green together** — they also had content
behind upstream, and that was the path making them red. It took a fixture with nothing else
behind to isolate it. Self-test 182 → 188.

## 0.0.32 — 2026-09-06

**gate-lint gains the third rejection shape: a printed `✗`.** Until now it recognized only
`lib.sh`'s `bad` and `die`, while **a project's own local stages mostly do not source
`lib.sh`** — they `echo "  ✗ …"` directly, or put the criterion inside embedded python:
`print('  ✗ …')`. That whole class of rejection had never been checked.

Measured on singlefs's local stages: 46 such rejections, all exempt; with the check in
place, **14 of them have no next step at all** (`15-research-build.sh`'s "no cargo",
`70-citations.sh`'s "cannot find $S" — both `exit 1` without telling anyone what to do).
Rejections covered by gate-lint: 125 → 170.

Two parts of the criterion were calibrated on the real corpus:

- **The window is not 5 lines; it runs to the next rejection.** Python often prints one
  `✗`, then loops through the offending items, and only then gives the remedy — a 5-line
  window misjudges that whole batch (fixture `printrejok` watches this).
- **Heredoc bodies are not read as code, except interpreter heredocs.** The `print` inside
  `python3 - <<'PY'` really is shown to the submitter; skipping it as before would leave
  python-implemented stages blind as a group (fixture `printrejpy` watches this).

Both exemptions must be written out explicitly; nothing gets guessed. A per-item line
inside a loop carries `# gate-lint:detail`, a summary line carries `# gate-lint:summary`.

`rules/sop-first.md` gains a third row in its table of rejection shapes. Four fixtures,
four mutations run one at a time, each caught by exactly one case. Self-test 178 → 182.

⚠️ **This turns singlefs's gate red in 14 places**, all inside its own `.claude/gate.d/`.
The three upstream repos are unaffected — the shared package has no printed rejections at
all; everything goes through `bad`.

## 0.0.31 — 2026-09-06

**New rule `rules/pushback-discipline.md`: a proposal is not exempt because of who made
it.** A plan the user proposes goes through the same gate as a plan from anywhere else.
When it contradicts measured data, or a fact already checked, three things get said
*before* anything is touched: which item it contradicts (with its source), what goes
wrong if you follow it (and what observation would show that happening), and whether a
third path exists. If they restate it, do it and stop arguing — but **the warning gets
recorded**. **Finding the mismatch only after the work is done changes nothing: say so, and
withdraw the whole thing if that is what it takes** — cost is the user's to carry, code
answers for correctness, and "we already built this much" is not a reason to continue.
Among code changes nothing cannot be taken back: reverting used to cost human time, that
part is the machine's work now, and tens of thousands of lines is not a different order of
magnitude from a few hundred. What genuinely cannot be taken back — `git checkout`,
`rm -rf`, permanent outward commitments — is `command-safety.md`'s business.

**Warnings live in `.claude/warnings/<date>.md`**, one file per date, one `##` section per
warning, all four items present: Proposal / Objection / Known risk / Outcome. Everywhere
else links here and copies nothing (`kb-discipline.md` §4). One file per date exists so
that **no old file ever has to be edited** — a warning, once written, is the record of
that day. `install.sh` lays the directory out in the project.

**Two new doc-lint checks**:

- Files under `.claude/warnings/` must be named `YYYY-MM-DD.md`, and every `##` section
  must carry all four items. The item names are taken per language and all three run:
  the check recognizes fixed item names rather than guessing semantics from a
  character blacklist, so it does not fall into the "no word list, not implemented" tier.
- `rules/*.md` and the `@rules/` references in `CLAUDE.md` must match item for item. Both
  directions fail silently: an unreferenced rule never enters the context yet looks
  exactly like one in force, and a reference to a missing file simply does not expand,
  leaving CLAUDE.md reading as complete. This one is what this round itself needed —
  adding a rule file and forgetting to list it in CLAUDE.md went red nowhere.

Seven fixtures; five mutations run one at a time, each caught by exactly one case.
Self-test 171 → 178 cases.

## 0.0.30 — 2026-09-06

**The gate in the en and ja repos goes green again.** Two holes, both left by copying one
set of rules into several language repos:

- `doc-lint`'s fixtures are written in Chinese, while `scripts/` is copied byte-for-byte
  into every language repo. In the en repo those fixtures were then judged against
  `## Revision history` — 44 cases red at once, with nothing wrong in doc-lint itself.
  Language is a property **of the fixtures**, not of the repo: `selftest` now pins it with
  `DOC_LINT_LANG=zh`. That knob can swap the criteria out, so setting it **prints a line**,
  and a self-test case watches that the line is still there. The hole dates from 0.0.25,
  when the criteria became language-dependent; en and ja have been red ever since.
- The en repo translated the placeholder short names of both D1 and E1 in `templates/kb/`
  as `<name, 24 characters or fewer>`, colliding with "no short name may be shared by two
  numbers". Each now carries its own noun; zh and ja already had them apart.

**doc-lint gains an exclusion list: evidence kept verbatim must not be edited afterwards.**
Directories like `research/prompts/` hold the prompts as they were sent to the model; they
correspond one-to-one with the artifacts, and changing one character means the artifact no
longer corresponds to its input. A project declares them in `.claude/doc-lint-exclude`, one
entry per line, **each with its reason written out**. An entry pointing at a directory that
does not exist, or one that excludes no file at all, goes red — an exclusion that does
nothing leaves people believing those files are already steered around. Every exclusion is
reported in the output: quietly skipping two hundred files looks exactly like the check
never having been implemented. Rule in `rules/evidence-discipline.md`; seven fixtures,
including a control that carries no exclusion file.

## 0.0.29 — 2026-09-06

**The "superseded by X" pattern now fires only on the numbering schemes this SOP governs**
(`D` decisions / `E` experiments / `C` owed checks / `I` invariants / `A` premises / `O` oracles).
Measured false positive: a sentence about on-disk bytes — "to rebuild U1 you need U2's original
bytes — already overwritten by U9" — was reported as an in-place "superseded by" annotation.
There the word means bytes being written over, not a clause being overturned. The two senses
collide in one word, and the only thing that separates them is whether the thing doing the
overwriting is a numbered clause.

## 0.0.28 — 2026-09-05

**The item-count criterion now recognizes python f-strings.** Recognizing only shell's
`$n` made every python-implemented stage a false positive — their success lines are
formatted inside python (measured on two singlefs stages). Fixture `countpy`; `nocount`
still goes red, so the criterion is not hollowed out.

## 0.0.27 — 2026-09-05

**Fixes an infinite loop 0.0.26 introduced, and adds a timeout to selftest.**

- When `gate-lint` strips arithmetic expansion, the closing `))` is now sought only
  **after** the `$((`. Searching the whole line for the first `))` hangs: on a line like
  `if ((okc)); then …; pass=$((pass+1)); fi` the first `))` sits before the `$((`, so the
  remainder still contains `$((` and never gets shorter. Real prose triggered it at once —
  nine minutes without finishing, neither red nor green. Fixture `arith2` must run to
  completion and be green.
- Both fixture-execution points in `selftest` gain a `timeout` (60s default, override with
  `SELFTEST_TIMEOUT`). **A hung check is more dangerous than a red one**: in the gate's
  output it is nothing at all, it simply never comes back.

## 0.0.26 — 2026-09-05

**Project-local stages come under the gate's own governance, plus three disciplines
extracted from three days of singlefs work.**

**1. `.claude/gate.d/` is now scanned by both lints**

`gate.sh` hands the project-local stage directory to `gate-lint` and `shell-lint`.
Until now it was in neither lint's scan — those scripts reject submitters exactly like
shared stages do, yet had never been checked: the first run over them produced 7
rejections with no way out (measured in singlefs).

**2. gate-lint gains a third check: the success line must report how many items were checked**

"Scanned zero items" is not passing. Write a criterion's search scope a little too
narrowly and every object is skipped at the first step — neither pass nor fail, and the
tail still reports green (singlefs C114: one stage's third check sat green exactly like
that). Only scripts that **report success** are judged; scripts that genuinely scan
nothing write `# gate-lint:nocount <reason>`. Fixtures `nocount` / `countok`; this
package's own `show-me-test.sh` was the first thing it bit.

**3. gate-lint false positive fixed**: in `bad=$((bad + 1))` the `bad ` sits right after
`(`, which CMD_POS read as a rejection. Arithmetic expansion is now stripped before the
match; fixture `arith`.

**4. Rule additions** (each with its measured cost)

- `evidence-discipline`: **quote an artifact by copying the line whole** (the same
  difference misstated four rounds running); **sweep a new criterion back over entries
  already on the books** (the ruler was swung only at the newcomer); one row added to the
  sampling table ("does the same artifact hold a counterexample"); the straw-man section
  gains "carry an arm's definition along with its number".
- `show-me-test`: proving a check goes red **also governs design argument** — build the
  must-report-non-zero world first, then change the rule.
- `skills/decide` hard requirement 6: **touch a clause a person settled and you owe an
  open entry in `checks-owed.md`**.

## 0.0.25 — 2026-09-02

**The last of the Chinese left in the translation repositories is gone, and the
`agents/` layer is stood up.** Both landed as failing checks, not as notes.

**1. skills / templates move from "copied verbatim" to "translated per file"**

They used to sit in `i18n-sync`'s `SHARED` and were copied byte for byte, so this
repository's skill bodies, project skeleton and litmus comments were all in Chinese —
and `templates/CLAUDE.project.md` is what `install.sh` writes as the user's project
`CLAUDE.md`. Directly at odds with "someone working in English never has to read
Chinese".

- The manifest grows from 14 to 28 entries: `CLAUDE.md`, `rules/`, `agents/`,
  `skills/`, `templates/` (including `*.litmus`). One criterion: is there prose
  written for people in it?
- **New coverage check**: any text in neither list turns red on the spot. This is the
  machine-checkable form of "a blank" — add a `.md` and forget to decide whether it is
  translated, and the gate remembers for you.
- **The provenance stamp's position and comment syntax now depend on the file type**:
  a `SKILL.md`'s YAML frontmatter must start on line 1 (put the stamp above it and the
  skill silently fails to install); a `.litmus` must start with `C <name>`, or herd7
  reports `splitter error in sublexer first line` (measured by running herd7).
  The stamp is read back after writing, and both traps are now failing checks.
- **`install.sh` strips the stamp when laying files into a project**: it is the
  distribution layer's bookkeeping, and copied into a user's project it becomes a
  stale annotation that will never be updated, sitting on a file they are about to
  edit (found by actually running an install).
- 28 translated files (14 each for en and ja) rewritten. The litmus templates in all
  three languages were run through herd7: identical verdicts.

**2. `agents/` is governed**

`agents/INDEX.md` states what belongs there (the line against `skills/`: read, versus
delegated), how to write one, three disciplines, and how it is wired in. It is in the
manifest and translated per file, in `GOVERNED`, and `install.sh` lays down agent
stubs. Empty is a state and gets said out loud: while the directory is empty,
`manifest.sh` reports "governed, currently empty" rather than passing silently.
doc-lint now also requires an agent definition to keep no history section and to carry
`name` (matching the filename) and `description` — neither of which errors when
missing; they just silently do not take effect.

**3. Fixed along the way** — every one surfaced by feeding the self-test a fixture

- `manifest.sh`'s `gen()` lost its `cd` inside a pipeline; run from the repository root
  the cwd happened to be the package root, so it never showed.
- `find` against a non-existent directory failed the whole of `translated_paths`:
  `2>/dev/null` hides the message, not the exit code, so `--update` exited 1 printing
  nothing at all.
- `stamp_read` used sed, where BRE's `\|` collides with the delimiter; it silently
  matched nothing and was caught only by the read-back assertion after stamping.
  Now awk.

Discriminating power: cases 111 → 120. Every new check was mutation-verified — green
before, red after. Five of them were blind spots this round created itself (the
coverage check, "line 1 pushed down", stripping stamps on install, the agent `name`
check, `agents/` in `GOVERNED`); they only bite once their fixtures exist.

One note on process: both instances of "copied the manifest without retranslating"
this round were mine. A batch edit script aborted partway, one language never got its
edit, and both were stamped anyway — with the gate fully green. A provenance stamp can
only show that someone claims a file was retranslated, never that it was. Comparing the
content word by word is what caught it.

Still open: the `Note` column in GLOSSARY is still in the reference language — the last
language gap in this package, recorded explicitly at the top of that file.

## 0.0.24 — 2026-09-02

**This version was never released on its own; it ships in the same commit as 0.0.25.**
Downstream sees 0.0.23 jump straight to 0.0.25 — recorded here so nobody goes looking
for a 0.0.24.

Second adversarial audit, driven by mutation testing. **The theme is discriminating
power**: of the gate checks added last round, six could be deleted outright and
`selftest.sh` still reported 54/54 green — the check was there, the thing watching the
check was not.

- **Discriminating power**: single-purpose fixtures for doc-lint's history-statement
  pattern set / `CLAUDE.md` history section / kb history section, gate-lint's `howto`
  window value, lkmm's two static checks, and show-me-test's set of test annotations.
  The `blind` fixture's `want` was `"body must not"` — shared by six different checks —
  and is now split per check. All eight mutations now go red. Cases 54 → 69.
- **A dead pattern in doc-lint**: `'[〔【\[]已废弃[〕】\]]'` can never match under GNU
  grep — POSIX makes a backslash literal inside a bracket expression. Fixed.
- **`die` is no longer exempt**: `die` is `bad` + `exit`, so it is a rejection.
  `lib.sh`'s `die` now takes "message + remedy"; gate-lint fails a `die` carrying only
  one argument; 17 call sites got their remedy.
- **New `shell-lint.sh`**: turns two mechanically checkable rules from
  command-safety into failing checks — killing processes by pattern match, and
  carrying a value out of a subshell through a variable.
- **`$QEMU_LOG` in `qemu/run.sh`**: assigned only inside a function that always runs
  in `$( )`, so all six parent-scope references were `unbound variable` under `set -u`
  — **five failure branches died before printing their `howto`**. The caller now owns
  the work directory. This is the exact pitfall command-safety itself documents.
- **The gate skill's "prove it goes red" example measured green**: `>>` appends past
  the "Revision history" heading, where the body scan stops. Replaced.
- **The spec proper is defined once**: `GOVERNED` in `version-discipline.sh` is
  authoritative; `CLAUDE.md`, README and session-wrapup each carried a different list
  and now link to it. `README.md` and `I18N` are now governed.
- Deduplication and rot: the multilingual paragraph duplicated between `CLAUDE.md`
  and README (already drifted) now lives only in README; the installer does six
  things, not three (including writing `litmus/` at the project root); the gate
  skill's stage table went from 4 rows to 9; 15 places hard-coding "three languages"
  now follow `languages=` in `I18N`.
- `gate.sh`: "upstream freshness not checked" now appears in the summary's
  "not run this time" list — it used to warn once at the top while the summary
  reported "all N stages passed".
- Rule additions: sop-first's remedy requirement now covers `die`;
  design-doc-discipline carves out pitfall comments in checking code;
  kb-discipline states that `INDEX.md` keeps no history section;
  command-safety marks which two of its rules are now checks.
- Post-review round: the English `show-me-test.md` had lost a negation
  ("it guarantees nobody reaches correctness"); gate-lint and shell-lint now scan
  the package root, so `install.sh`'s four remedy-free `die` calls were caught and
  fixed; the `howto` window is 5 lines counting the `bad` itself, not 4.

## 0.0.23 — 2026-09-02

Batch of gate fixes following an adversarial audit (report in that session's log):

- doc-lint: unclosed code fences go red; a `##` section after "history" goes red;
  invariant definitions inside history tables no longer count; history sections in
  rules files go red; the rule-definition marker is restricted to CLAUDE.md /
  rules / skills; exempting a registered number via not-numbers goes red;
  compound words like 脚本文件 / 同上游 no longer false-positive as references.
- gate-lint: `bad` is recognized in all forms (single/double quotes, variables,
  after `;{|&` / `then` / `else`); `howto` inside comments doesn't count as a
  remedy; the summary exemption is tightened to "失败/未通过/未过：$counter".
- Show me test extracted into show-me-test.sh: `#[test]` in comments doesn't
  count; tests/ only counts `.rs` files; build.rs is code too; on the default
  branch the diff base retreats to HEAD~1, so commit-first no longer yields
  "nothing to judge".
- lkmm: every Never litmus needs its own `-nofence` paired control; one global
  Sometimes no longer covers all; static checks run before the herd7 probe;
  every rejection gained a howto.
- i18n-sync / manifest: the diff diagnostic pipelines in failure branches used to
  kill the script under set -e + pipefail (losing the howto and remaining
  languages) — guarded with `|| true`; i18n-sync now verifies manifest freshness
  first; GLOSSARY.md joined the shared (verbatim-copied) set.
- New version-discipline.sh: changing governed content without bumping VERSION
  goes red (was a reminder sentence).
- selftest generalized to all gate scripts: fixture dirs for doc-lint /
  gate-lint / lkmm plus scripted cases for show-me-test / version-discipline /
  manifest / i18n-sync — 54 cases.

## 0.0.22 — 2026-09-02

- session-wrapup gains "are other sessions flying in this repo"; show-me-test
  gains the mutation list; test-discipline gains "deterministic model × N runs"
  and "mutation testing proves assertions can go red"; GLOSSARY gains
  mutation-testing terms.

## 0.0.21 and earlier

See `git log --oneline` — each commit message is written as "version: what changed".
