---
when: You write a research note into a file
checked: 2026-12-27
---
# Where a note goes

Somebody named a path? Take it; then only the last section counts. Else a guess towards private costs one question later. A guess towards Git cannot be taken back once it is pushed.

## 1. Is there a place?

The project's rules name one, or Git already holds research notes that lie together (`git ls-files`). Notes that Git ignores make no place. Use the place and its form, unless both are true:
- other people work in the repository or can read it;
- the note is the user's own, or you cannot tell. **Their own:** they think over how to go about something or compare before they decide, or it names people, customers, money or a security hole. **For everybody:** somebody asked for a document of the team, or it describes the project itself.

## 2. No place, or their own

Do not ask first. The note lies in the main worktree, also when you work in another one: `MAIN` below is the full path in the first line of `git worktree list`. Write it out in every command. One folder for each question, `MAIN/research/SHORT_NAME/`:
1. **A new name,** only from the letters a to z, digits and hyphens, in every language: `gia-ve`, not `giá-vé`. The folder does not exist, and both of these print nothing: `git -C MAIN ls-files -- ':(icase)research/SHORT_NAME'` and `git -C MAIN log --all --oneline -- ':(icase)research/SHORT_NAME'`. Else take another name: Git could take the note along, or a switch of branches overwrite it without a word.
2. **Hide it, then check.** Write a file with the name .gitignore that holds only `*` inside the folder. `git -C MAIN check-ignore research/SHORT_NAME/README.md` must print that path before you write the note. A later yes to one note then lets out no other. No Git here? Leave this out.
3. **Write.** A small question: one file, named README.md, with the question, the answer, how sure it is, and the sources with the day you read them. Many findings or sources: also findings.md (what was found, how sure, shown by which source) and sources.md (number, link, day read, what it says).

You cannot or may not write there? Use the folder you are in, by the same three steps, and say in the question below: "It is gone when this worktree is removed." The check fails? Write no file, give the whole note in the reply, and say why.

## 3. Ask once, when the work is done

Only for a note from 2: "This note lies only on this computer, in `<full path>`, and has no copy: cleaning up the project can delete it. What shall happen with it?" In this order, without a recommendation, so that nobody lets it out by habit:
- **Keep it private.** No answer means this too.
- **Put it into Git.** Say who can read it then.
- **Always put such notes into Git here.** Leave this one out where other people work in the repository. After this yes, write one line on it into the project's `AGENTS.md` (optional integration: project-rules). No such file? Make it, with that line.

A subagent or a background agent asks nobody and hands the question on in its reply. Never offer it for a note with a secret, private data or an open security hole.

After a yes, move the note to the project's place, or delete its .gitignore file. Your branch is in another worktree? Copy the note there.

## What does not belong in a note, wherever it lies

- **Files of numbers:** in the project's folder "data", as they came in its subfolder "raw", after cleaning in "processed". Those of a private note stay in its folder.
- **A report that a company handed over** is a source: one line with a link. Neither the report nor anything it says goes into Git, no figure and no excerpt either, unless you know that the repository is not public. You cannot tell? Then it counts as public: put the finding into the reply only, and say so.
- **What was chosen because of it** goes where the project keeps decisions, such as `docs/decisions/` (optional integration: record-decision), with a link back. Link no private note; name the sources there.
