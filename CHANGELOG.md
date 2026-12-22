# Release notes

<!-- do not remove -->

## 0.1.20

### New Features

- Inspect Bash commands, operators and write destinations in one pass ([#30](https://github.com/AnswerDotAI/safecmd/pull/30)), thanks to [@jph00](https://github.com/jph00)


## 0.1.19

### New Features

- Remove the unused as_dict argument from bash ([#29](https://github.com/AnswerDotAI/safecmd/pull/29)), thanks to [@jph00](https://github.com/jph00)


## 0.1.18

### Bug Fixes

- Validate matched commands and preserve shell edits ([#28](https://github.com/AnswerDotAI/safecmd/pull/28)), thanks to [@jph00](https://github.com/jph00)


## 0.1.17

### New Features

- Allow ship-export and ship-clean in default command config ([#27](https://github.com/AnswerDotAI/safecmd/pull/27)), thanks to [@jph00](https://github.com/jph00)
- Check commands in loops, conditionals, functions, tests and assignments; match dests by whole path components and always allow system temp dir ([#26](https://github.com/AnswerDotAI/safecmd/issues/26))


## 0.1.16

### New Features

- Improve prose docs across notebooks and treat >&file as a write redirect while ignoring fd duplication ([#25](https://github.com/AnswerDotAI/safecmd/issues/25))


## 0.1.15

### New Features

- Support time-prefixed commands in bash parsing by handling TimeClause nodes and traversing their nested statements ([#24](https://github.com/AnswerDotAI/safecmd/issues/24))


## 0.1.14

### New Features

- Allow /dev/null as a default safe destination ([#23](https://github.com/AnswerDotAI/safecmd/pull/23)), thanks to [@ncoop57](https://github.com/ncoop57)


## 0.1.13

### New Features

- Add `warn_cmds` for sed/cat, store cmd name in DisallowedCmd ([#22](https://github.com/AnswerDotAI/safecmd/issues/22))


## 0.1.12

### New Features

- Add `rg` ([#21](https://github.com/AnswerDotAI/safecmd/issues/21))


## 0.1.11

### New Features

- Discover bash AST op codes dynamically instead of hardcoding ([#20](https://github.com/AnswerDotAI/safecmd/issues/20))
- bash raise on error ([#19](https://github.com/AnswerDotAI/safecmd/pull/19)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)


## 0.1.10

### New Features

- TERM=dumb ([#18](https://github.com/AnswerDotAI/safecmd/issues/18))
- Add git merge-base to allowlist and alphabetize git commands ([#12](https://github.com/AnswerDotAI/safecmd/pull/12)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)


## 0.1.9

### New Features

- Add linenums support to sed and auto-create parent dirs in ex ([#17](https://github.com/AnswerDotAI/safecmd/issues/17))


## 0.1.8

### New Features

- Improve ex() docstring with usage tips and suppress E749 errors ([#16](https://github.com/AnswerDotAI/safecmd/issues/16))


## 0.1.7

### New Features

- Add mkdir dest validation, `as_dict` param to bash, fix run stderr concatenation, silence IndexError debug prints, improve ex cmd handling ([#15](https://github.com/AnswerDotAI/safecmd/issues/15))


## 0.1.6

### New Features

- Add `ex_str` and sed tools, update ex with linenums/`as_dict`, fix run() stripping ([#14](https://github.com/AnswerDotAI/safecmd/issues/14))


## 0.1.5

### New Features

- Add shiftwidth param and expandtab mode to ex command ([#13](https://github.com/AnswerDotAI/safecmd/issues/13))


## 0.1.4

### New Features

- Use `set noai` ([#11](https://github.com/AnswerDotAI/safecmd/issues/11))


## 0.1.3

### New Features

- Add /dev/null ([#10](https://github.com/AnswerDotAI/safecmd/issues/10))


## 0.1.2

### New Features

- Add positional exec/dest arg validation and ex tool ([#8](https://github.com/AnswerDotAI/safecmd/issues/8))


## 0.1.1

### Bugs Squashed

- Fix for loop support: handle Then/Else/Do as stmt lists and add WordIter type ([#7](https://github.com/AnswerDotAI/safecmd/issues/7))


## 0.1.0

### Breaking Changes

Refactor: Replace operator blocking with destination-based redirect validation

Major changes:
- Remove `ok_ops` allowlist; all operators now permitted
- Add `ok_dests` allowlist for output redirect destinations (default: ./, /tmp)
- `extract_commands`() now returns 3-tuple: (commands, operators, redirects)
- New `collect_redirects`() extracts write redirect destinations from AST
- New `normalize_dest`()/`validate_dest`() resolve paths to absolute before matching,
preventing path traversal attacks (./.. , ./subdir/../../escape)
- Rename DisallowedOps -> DisallowedDest

CmdSpec improvements:
- Detect denied flags in combined short flags (e.g., -xvfI matches -I)
- Match long flags with =value (e.g., --to-command=cat matches --to-command)

API changes:
- `safe_run`/validate: ops param -> dests param
- `add_allowed_ops`/`rm_allowed_ops` -> `add_allowed_dests`/`rm_allowed_dests`
- `bash`/`unsafe_bash`: `rm_ops` -> `rm_dests`, `add_ops` -> `add_dests`
- Extract validate() function for reusable command validation ([#6](https://github.com/AnswerDotAI/safecmd/issues/6))


## 0.0.6

### New Features

- Add `safecmd` console script ([#5](https://github.com/AnswerDotAI/safecmd/issues/5))


## 0.0.5

### New Features

- Add `ignore_ex` to `safe_run`, and add fd redirect ops ([#4](https://github.com/AnswerDotAI/safecmd/issues/4))


## 0.0.4

### New Features

- Add tools ([#3](https://github.com/AnswerDotAI/safecmd/issues/3))


## 0.0.3

### New Features

- Add `=` op; add deny lists for rg, tar, and curl ([#2](https://github.com/AnswerDotAI/safecmd/issues/2))


## 0.0.2

### New Features

- Add builtins; new params to add/rm cmds/ops ([#1](https://github.com/AnswerDotAI/safecmd/issues/1))


## 0.0.1

- init release
