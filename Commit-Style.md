## Table of Contents
- [Introduction](#introduction)
- [Message Format](#message-format)
- [Commit Header](#commit-header)
- [Commit Body](#commit-body)
- [Commit Footer](#commit-footer)
- [Notes](#notes)
- [Emoji List](#emoji-list)

## Introduction

Eve follows a custom commit style to provide **standardized workflow**, improved **readability** of commit history and **fun**! Unlike the standard commit convention that uses category keywords to help recognize relevant commit, we're using emojis. Using emojis on commit messages provides an easier way of identifying the purpose or intention of a commit with only looking at the emojis used.

This commit style is usually avoided in more serious and professional software development projects due to a lack of cross-compatibility, however it works pretty well in more casual projects like this.

Inspired by [Gitmoji](https://gitmoji.carloscuesta.me/), [Angular Style Conventions](https://github.com/kazupon/git-commit-message-convention) and [Git Commit Message StyleGuide](https://github.com/slashsbin/styleguide-git-commit-message).

## Message Format

```
<type> <subtype?> <subject>

<body>

<footer>
```
### Commit Header

Every commit header should start with up to two emojis indicating the commit's **type** and **subtype** followed by subject text. 

- The _subtype_ emoji should be used sparingly and only in situations where we really need it.
- When using a _subtype_ always remember to **separate** each emoji with **whitespace** to avoid incorrect parsing.

 Here's a few examples of when to use it:

- :arrow_right: :heavy_plus_sign: `Migrating code to a new file`  
- :children_crossing: :star: `Implement new user feature `

Alternatively you can write the commit type followed by a semicolon:
```
Format: core methods
Clean: tax rate code 
```

The subject text should follow these formatting guidelines:

- Capitalize first word in `<subject>`.
- Do **not** end the first line with a period.
- Describe your changes in **imperative mood**, as if you are giving orders to the codebase to change its behavior, e.g. "Fix an internal error" instead of "Fixed an internal error". 
- Try to make sure your explanation can be understood without external resources.

### Commit Body

The commit body is used to **shortly** explain the _what_, _why_ and _how_. Text spanning longer then a couple of lines should be placed in an issue and referenced in the footer. This commit element is **optional** and should only be used in the following situations:

- The diff log is too complex to quickly communicate the changes. 
- There is a reason to communicate the motivation behind the changes.

When the commit is implementing complex and important changes the body should provide a **meaningful** commit message, which:

- Explains the problem the change tries to solve, i.e. what is wrong with the current code without the change.
- Justifies the way the change solves the problem, i.e. why the result with the change is better.

### Commit Footer

The commit footer is used to attach references to issues and other commits. Each footer line should start with designated keywords that represent the reference category followed by a semicolon:

- Use `Resolves` to automatically close an open issue.
- Use `See` to reference other commits or issues. 

```
Resolves: #10
See: 50b7a68
```

Note that if the commit is in a non-default branch, the issue will remain open and the issue will be referenced with a tooltip. Read more about closing issues using keywords on [GitHub](https://help.github.com/articles/closing-issues-using-keywords/).

### Notes

- To use the advantages of this commit style you will need a Git client like [Github Desktop](https://desktop.github.com/) that supports emojis, otherwise the emojis will end up being parsed like strings. 
- Read more about official Git formatting guidelines [here](https://git.kernel.org/pub/scm/git/git.git/tree/Documentation/SubmittingPatches?id=HEAD#n133).

***

# Emoji List
| Emoji | Raw Emoji Code | Type | Description |
|-------|----------------|------|-------------|
:heavy_plus_sign: | `:heavy_plus_sign:` | `add` | add new game/project files 
:heavy_minus_sign: | `:heavy_minus_sign:`| `remove` | remove old game/project files
:abc: | `:abc:` | `rename` | rename variables or methods
:recycle: | `:recycle:` | `refactor` | do code **cleanup**
:art: | `:art:` | `format` | improve code **format/structure**
:truck: | `:truck:` | `move` | move or rename files
:arrow_right: | `:arrow_right:` | `migrate` | move code to new file
:rewind: | `:rewind:` | `revert` | revert previous set of changes
:package: | `:package:` | `consolidate` | **combine/merge** files
:wrench: | `:wrench:` | `config` | configure **mod/define** values
:pencil2: | `:pencil2:` | `change` | do **minor** code **changes/fixes**
:arrow_up: | `:arrow_up:` | `update` | update mod to new **game version**
:rocket: | `:rocket:` | `deploy` | deploy project **website**
:see_no_evil: | `:see_no_evil:` | `gitignore` | add or update **gitignore** file
:construction_worker: | `:construction_worker:` | `restructure` | do **architectural** refactoring
:construction: | `:construction:` | `wip` | work in progress commit
:star: | `:star:` | `feature` | implement new **framework** feature
:zap: | `:zap:` | `improvement` | update mod **framework** feature
:nut_and_bolt: | `:nut_and_bolt:` | `mechanic` | update mod **game mechanic**
:on: | `:on:` | `switch` | **enable/disable** code or game element
:beetle: | `:beetle:` | `bugfix` | fix **reported bug**
:bookmark: | `:bookmark:` | `bookmark` | mark **release** or version **tag**
:white_check_mark: | `:white_check_mark:` | `test` | add or update script tests
:horse_racing: | `:horse_racing:` | `performance` | increase performance
:lipstick: | `:lipstick:` | `gui` | customize **game** GUI
:icecream: | `:icecream:` | `vanilla` | add vanilla **files**
:bento: | `:bento:` | `asset` | add/update mod assets
:children_crossing: | `:children_crossing:` | `usability` | improve user experience
:memo: | `:memo:` | `document` | write **project** documentation
:bulb: | `:bulb:` | `document` | write **source code** documentation
:speech_balloon: | `:speech_balloon:` | `localisation` | update localisation **text**
:speaker: | `:speaker:` | `log` | add **logging** entries
:mute: | `:mute:` | `log` | remove **logging** entries
:round_pushpin: | `:round_pushpin:` | `trigger` | add/update **scripted triggers**
:scroll: | `:scroll:` | `event` | add/change game **events**
:books: | `:books:` | `policy` | add/update game **policies**
:ribbon: | `:ribbon:` | `decision` | add/update game **decisions**
:game_die: | `:game_die:` | `modifier` | change game modifiers
:guardsman: | `:guardsman:` | `army` | change military modifiers
:anchor: | `:anchor:` | `navy` | change navy modifiers
:dove: | `:dove:` | `diplomacy` | change diplomatic modifiers
:moneybag: | `:moneybag:` | `economy` | change economy modifiers
:crown: | `:crown:` | `court` | change crown modifiers
:tophat: | `:tophat:` | `government` | change government modifiers
:performing_arts: | `:performing_arts:` | `culture` | change culture modifiers
:balance_scale: | `:balance_scale:` | `stability` | change stability modifiers
:pray: | `:pray:` | `religion` | change religion modifiers
:mag: | `:mag:` | `espionage` | change espionage modifiers
:handshake: | `:handshake:` | `trade` | change trade modifiers
:bow: | `:bow:` | `estate` | change estate modifiers
:blue_book: | `:blue_book:` | `state` | game changes affecting states
:house: | `:house:` | `building` | change or add building