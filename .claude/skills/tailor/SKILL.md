---
name: tailor
description: Tailor the resume to a pasted job posting. Builds a local-<company> variant, verifies the PDF, and writes the matching cover letter.
argument-hint: "[Company: X | Role: Y | Start from: Z] <job posting>"
---

Tailor my resume to the job posting below.

$ARGUMENTS

## Inputs

All header fields are optional. If one is missing, work it out yourself:

- **Company / Role**: read them from the posting.
- **Variant name**: `local-<company>`, lowercase and hyphenated. If
  `content/local-<company>.tex` already exists, use `-2`, `-3`, and so on.
- **Start from**: if it is blank, pick the closest base from `content/`
  (`fullstack`, `python`, or an existing `local-*` variant) by comparing the
  posting's main stack and focus. Name your pick and give a one-line reason
  before editing anything. If nothing is close, use `fullstack`.
- **Application questions**: anything after the posting that reads as a form
  question.

## Steps

0. **Save the posting.** Before anything else, save the posting word for word
   to `jds/<company>-<role>.md` (lowercase, hyphenated; add `-2`, `-3` if the
   name is taken). Leave out the `[Company: ... | Role: ...]` header line and
   any application questions; do not reformat or trim the posting itself.
   `jds/` is gitignored.
1. **Gap check first.** List the posting's must-haves and nice-to-haves, and mark
   each one as:
   - (a) already on the resume
   - (b) true per my experience ground truth in memory, but not on the resume yet
   - (c) not claimable

   If anything is unconfirmed or missing from memory, ask me about it with
   AskUserQuestion before writing. Do not guess.
2. **Build the variant.** Copy the base to `content/local-<company>.tex`, then
   tailor the summary, skills, and bullet selection and wording. Follow my
   memory rules: at most 4 bullets per job, every bullet on one line, main
   stack listed first, exact built-vs-used attribution, plain voice, no skills
   that repeat a bullet. Use the posting's exact terms where they are true,
   for ATS.
3. **Verify.** Run `./build.sh`, then confirm that every bullet renders on a
   single line in `pdf/local-<company>.pdf`. Fix any that wrap and rebuild.
4. **Cover letter.** Write it per CLAUDE.md and paste it in chat.
5. **Application questions.** If there are any, answer them in my plain
   first-person tone.
6. **Wrap up** with:
   - the gap list, especially the (c) items, so I am ready if they come up in
     an interview
   - the PDF path
   - anything you were unsure about

`local-*` files are gitignored, so there is no commit command for the variant
itself.
