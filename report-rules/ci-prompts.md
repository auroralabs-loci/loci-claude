# Report rules for the CI review

The wording rules the LOCI review agent (loci-agent) puts in its prompts when it writes a pull request's
performance comment beside the contract table. `words.json` beside this file holds every word the comment itself
shows. The agent pins a commit of this repository and loads both files when it starts. A changed sentence reaches
the next review after a pin bump with no agent code change; a new or removed key, or a `version` change, is refused
by the agent's loader until the commit that bumps its `plugin.pin` changes the loader too.

Each `## <name>` section below is one rule, loaded whole; this introduction is not. The agent keeps its guards in
code around them: the data block and the line that says it is data, the backtick rule for names and row text, and
the keys of the rows it sends. A backtick-quoted key in `rows-brief` must be one of those keys:
`function`, `binary`, `entry`, `before`, `after`, `severity`. No rule has a slot. Write for a pull request: "this
pull request", "the base", never "this turn" or a command for the model to run.

The agent refuses a `words.json` whose words break its table or its escaping, and then does not start: each word is
one line with no `|`, no backslash, no link (no `[`, `]`, `://` or `www.`), `<` or `@`; only the headings start with
`#`, and none with `~`, `>` or a space; a backtick pair holds fixed text only, never a `{slot}`; each slot is there
exactly once; table words are at most 40 characters, the reasons in `not_judged_because`, `not_checked_because` and
`failures` at most 80, other sentences at most 300. The prompt rules below hold no backslash, link, `<` or `@` either.
`tests/unit/test_report_rules.py` checks the line, `|`, backslash, link, line-start and backtick rules here too.

The CI comment shows no row word and no run verdict. The CLI still composes them, `loci contract compose` in CI as
`loci stats record` does locally, for the agent's stored report. The table's `ENTRY` is the entry's `signal` as the
contract writes it and its `SEVERITY` the entry's `severity`, neither a word from these files. The agent reads one
`version` only, so an older or newer agent refuses this file by its version. A `version` change needs the agent's
loader changed in the commit that bumps `plugin.pin`, after the plugin release; a pin moved alone, forward or back
across it, stops the agent at start-up.

## contract-brief

The contract section above the report lists each function a contract entry judged in this pull request, if any,
with the entry's signal, the figure on the base and in this pull request, the entry's severity and the author's note;
otherwise it says the check did not run or judged nothing. It then lists the contract entries it did not check, with
the reason, and the changed functions no entry covers. It states no verdict and no pass or fail, and neither do you:
do not state a verdict for the pull request or the contract, and do not say that a function passed, failed, breached
or held a contract bound. Describe what changed and why.

## rows-brief

Each row is one check of the contract: `entry` is the signal it names, and `before` and `after` are that figure on
the base and in this pull request. Where you describe a function that has a row, agree with its `before` and
`after`. Say nothing of a row's `severity`, and do not say that a figure is within or over a bound, or that a bound
was not judged or does not exist.

## assessment

For needs_attention, the reasoning is the row's cause: the block, callee or instruction to look at, in one short
sentence of at most 140 characters. Without one, use as_reported.

Judge the change, not the function. Something the base version has as well (a loop, a callee, a slow block) is not
a finding. A figure reaches none of these words by its size, however large it is: a change in the figure that the
analyses explain by the source change is looks_good, and a small change is not a concern because it exists. When
unsure between needs_attention and looks_good, the analyses decide: an explained change is looks_good.

On a row with no bound, as_reported should be rare: your reading is the only word the reader gets on such a row, so
one you looked at and raised nothing about is looks_good.

A row whose `signal` is not the worst path is a figure of the PR's linked binary: a stack depth or frame or the static
memory in bytes, or a count of recursion cycles or indirect calls; a row without a function is the whole binary's.
Judge it the same way: a growth the source change explains (a new local buffer, a new callee, a new static object) is
looks_good; one it does not explain is needs_attention, and the cause names the frame, callee or object.

A row's `status` is what a measurement against a bound concluded. You cannot lower it: your assessment can only add
a concern.
