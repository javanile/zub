---
title: Noslop
description: A set of rules to aid LLM-based agents in writing technical documentation without insulting the intelligence of the (human) reader.
license: Apache-2.0
author: Reserve-Bank-Innovation-Hub
author_github: Reserve-Bank-Innovation-Hub
repository: https://github.com/Reserve-Bank-Innovation-Hub/Noslop
keywords:
  - docs
  - docs-as-code
  - document-analysis
  - documentation
  - documentation-tool
  - fuzzy-finder
  - fuzzy-matching
  - linting
  - linting-rules
  - linting-tool
  - linting-workflow
  - regex-match
  - regex-tester
  - static-analysis
  - text-analysis
  - text-classification
  - text-processing
date: 2026-12-08
updated_at: 2026-12-08T14:23:09+00:00
last_sync: 2026-12-08T14:23:09Z
package_kind: library
has_library: false
has_binary: false
has_distributable_binary: false
binary_count: 0
distributable_binary_count: 0
multiple_binaries: false
is_sponsor: false
sync_priority: normal
sync_source: zigistry
permalink: /packages/Reserve-Bank-Innovation-Hub/Noslop/
---

# Rule Directory

`RULE_DIRECTORY.md` is a reference for writing technical documentation for a technical
audience. It is useful when you are producing large amounts of text with a language model
and want the result to read like documentation rather than like a chat transcript.

## What it helps with

- **Less "LLM-like" prose.** Avoids the inflated phrasing, vague claims, and rhythmic
  patterns that make generated text sound like ChatGPT.
- **No overexaggeration.** Prefers concrete statements, accurate wording, and claims that
  are supported by the surrounding text.
- **Technical documentation.** Aimed at readers who know the subject: procedures, safety
  instructions, reference material, and descriptions of systems and their behavior.

## What it does not do

- **It is not a detector-evasion tool.** This does not claim to help text pass any
  LLM-text detector, and it makes no claim about whether generated text can be identified.
- **It is not the right style for everything.** LLM-like text is still useful for marketing
  copy, promotional material, and other applications where a more conversational or
  persuasive tone is appropriate. Use the right style for the audience and purpose.

## What it actually claims

Only this: following these rules helps LLM-generated text waste less of the reader's time.
The goal is text that says what it needs to say, without padding, and that a technical
reader can use.
