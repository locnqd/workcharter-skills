---
when: A check or a review found something, a fix did not hold, or a second review still finds a real fault
checked: 2026-12-25
---
# Faults

## Does it have to be fixed?

First ask [who meets it](#who-meets-it).

| What was found | Then |
|---|---|
| It breaks one of the project's limits: data lost, a secret or a security hole, more than the user allowed, a check that never ran reported as done | Do not merge it. [Merge](merge.md) says what the user can decide |
| What was asked for is missing or wrong, or something that worked is broken | Fix it before the merge, unless the user [wants it merged](merge.md) |
| It works but is fragile, unclear, seems superfluous or could be nicer | One line in the report, no fix needed |
| Paperwork or old evidence is missing | The reviewer fills it in. No fault |
| It was there before the change | Tell the user, of a secret or a serious hole at once. Fix it only when the change makes it worse or easier to reach. A secret has to be replaced; do not rewrite history unasked |
| The wording can be misread | A fault only when an ordinary reading leads somebody to break a limit |

**The user chose a level?** It moves only the line between "fix" and "note":
- `prototype`: the main thing has to work, the rest is noted;
- `usable`: the table above, also when nobody chose. Somebody tries it by hand only when no test can show it;
- `solid`: fragile things are fixed too, and somebody tries the result on a real task beside the old way;
- `polished`: remarks are fixed too, and two different models try it. Only the user, or the advisor where it decides, may drop a remark.

No level relaxes a limit.

## Who meets it?
"I made it happen" shows that it is possible, not that it matters. Name who gets there, and by which step. "Anybody with such a file" is nobody, if you made it by hand and cannot say how else it comes about.
- **In ordinary use:** a person, machine, language or agent that this is made for. What is certain for one of these is not rare. A crash or a full disk can happen to anybody, two runs at the same moment only where several people, agents or jobs share the place.
- **On purpose:** somebody who can reach it and use it to harm others or to get at what is not theirs, with or without a gain. Not sure whether they can? Then they can.

| You can name | Then |
|---|---|
| Somebody | The table above holds |
| Nobody, after you looked for both | A remark that names the odd state it needs. Lost data or a leaked secret always gets a line in the user's report |
| You cannot tell, for example without seeing the data | An [open doubt](#who-decides) if the harm cannot be undone. A cheap guard is enough, such as a copy before. Else a remark. Say where you looked |

**Name the kind, not the example.** Cases with one cause are one fault, closed by one guard against them all, such as "stops when the target exists". Once it holds, another example is a remark, unless you can name who meets it.

## Who decides
- The reviewer says how serious a fault is, for whom, and how to see it happen. If it stops the merge, also:
  - **Closed when:** what must then work, in which similar places too, and what must keep working.
  - **Is the part needed?** The smallest part it sits in that could be left out, held against the words of the request. Yes, no or cannot tell, and why.
  - **Can it be solved** while that part stays? Same answers. No means by nobody, or only at a cost out of proportion, whatever the approach.
  - Optional: a direction for the repair, marked tried or not tried. Only a small fault may carry a tried repair itself. A security review owes a direction, or "I see none, I looked at ..."; it reports the hole at once either way.
- Neither a no nor the cost of a repair lowers a fault or removes anything. Only an ordinary reviewer's (Tier 1) no has to be confirmed first, by the user or, without asking, by a fresh session of the strongest model you may use.
- The builder may answer with evidence. Whoever leads passes both on word for word, lowers and leaves out nothing, and marks its own idea as a suggestion. No merge while they disagree: a fresh session looks at that one question, or the user decides. Only the reviewer changes its verdict.
- A finding that reads a sentence against its plain sense does not count once its reviewer withdraws it or a second reader agrees, with one line why; never on the builder's word alone, and never when it is about a limit or was shown by running it.
- **An open doubt** stops the merge like a fault: you cannot tell whether something happens or who meets it, and it would be a security hole or harm that cannot be undone. It ends when shown to be unfounded, or closed by a guard. Rare is not unknown: what nobody meets is a remark, however bad.

## Fixing
1. Find the cause and all it breaks, and fix that at once. If one fix did not hold, look the cause up first.
2. A suggested repair is one candidate: pick the best, with one line why. Take away before you add, but nothing the user asked for.
3. For code, first write a test that shows the fault.

## Does the repair cost more than the part is worth?
Whoever repairs says what it costs, and the cheapest way that still stops the harm: refuse with a clear message, leave the part out, or promise less. For lost data, a leaked secret or a hole, a note about the limit is not enough.

`normal` or no level: the lead takes that way and reports it, but asks before the user gets less than they asked for. From `thorough` on: ask the user which, also after a no because of the cost.

## When it does not get done
Count the reviews of one goal that found a real fault, over all pull requests and reviewers.

- **After the second:** one more small fix is fine if all old faults are closed and only that is left.
- **Otherwise stop patching.** Ask a fresh session whether the approach is right: give it the goal, the change and the faults, not your own idea. Whether the idea is worth it, the user decides. If the user chose `hardcore` or `extreme`, ask them first; a tick in their grant counts. Then change the approach, or split off the part that fails when the rest can stand alone. One more review follows.
- **Still a real fault, or a confirmed no, even at the first review?** Stop repairing that part at once. Ways on: another approach, split the part off, promise less and note the limit. Merging with it takes the user's yes. Who picks:
  - `normal` or no level: whoever leads. Nothing is deleted, and the report names it. Giving the user less than they asked for, or dropping a part, they ask. Under a grant or in handed-over work the agreed plan or the user's own words may settle that; else it waits as below.
  - `thorough`: the lead picks the technical way, the user decides on "not needed", on a repair that costs too much, and on less than promised.
  - `hardcore`: the user decides each such fault, all of one review together. Other repairs go on without a question.
  - `extreme`: as `hardcore`, but first a fresh session tries to refute each no. Hold all faults against the plan, and ask whether to plan a part again that one disproves.
- **Ordinary faults left over** go into the report, and where the project's line "Issues for leftover faults" or the user allows it, into issues, at most three at a time, after a search for the same one. Security and lost data only in private.
  - No answer there yet? From `thorough` on, ask at the first one, with the exact words, and store the answer in that line. At `normal`, end the report with one line that offers it.
  - Somebody else's repository: ask for each issue, with its text.
- **The user decides, but is away or wants no questions?** Unless their grant covers it, that part waits as a draft with its question, nothing is merged in its place as if it were whole, and the rest goes on.
