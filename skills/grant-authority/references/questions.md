---
when: The user is about to leave, before the grant starts
checked: 2026-12-25
---
# What to ask before they leave

Look where the plan and each skill you will need would stop and ask. What you can look up is no question.

## The first box, filled in

A choir site; the user leaves for the night. Its problems, numbers and defaults are made up: copy the shape, and show only what you found yourself. More than four ticks: "1/2" and "2/2", and question 4 opens the next box.

> **1. Until when?** Saturday 08:00, Lisbon time / Saturday 12:00 / another time
>
> **2. How far may finished work go?** Kept apart until you have looked at it / also put into the main version of your project ("merged"), so that later parts can use it, even where GitHub, the service that stores it, still asks for an approval. Visitors see nothing of it either way.
>
> **3. Which of these may I do?** Tick each one you allow. Not sure? Leave it empty: that is safe, and it waits.
> - [ ] Publish the concert page on choir.example. Anybody can see it, and tonight's repairs to it too; I can take it down again.
> - [ ] Delete the 214 pictures in `old-photos/`. There is no copy, they are gone for good.
> - [ ] Send the rehearsal mail to the 62 members, once. It cannot be taken back.
> - [ ] Put a finished part into the main version even if one thing in it still works wrongly and I could not repair it. Example: the archive shows two pictures in the wrong order. My report names it. Empty: that part waits for you, the rest goes on. Even with a tick it waits when data could get lost, somebody could see or change what they should not, something no longer works that worked before, or visitors would see it at once.
>
> **4. My allowance of AI use will run out before I am done. What should I do?** 20% is left until 02:00, the work needs roughly 35%, judging by yesterday. Nothing ticked: I wait until 02:00.
> - [ ] Go on with a second AI model, B, which may already read this project.
> - [ ] The advisor chooses.
>
> **Before you go:** plug in the laptop, the battery lasts 3 hours. Sign in to the mail service again, the login ends at 23:00.
>
> **Decided, change any line:** I use a free add-on for the gallery that passed my checks. If two reviews of this work find real faults, I try another way where you left that to me, then it waits for you, unless you ticked the last line of 3. If an online service does not answer, I try a few times, then do other work. If an AI model stops working, I take the next best one of a company you already allowed, and say so. Older faults that I find go into my report.
>
> **I do** the concert page and the archive, and what you ticked. **I leave** the rest. **I stop** on Saturday at 08:00.

## When something goes wrong

Ask none of this at `normal`: take a way on that [faults](components/faults.md#when-it-does-not-get-done) allows, or stop that part, do other work and report. Else ask only what can happen in this plan, at most four in a box. Question 9 comes always, and at `hardcore` or `extreme` the last tick of 8 too: without it, that part stops at the second review that finds a real fault.

> **5. I cannot finish the new page layout, which the archive needs. What about the archive?** Prepare it in the old layout; nobody sees it yet (my pick) / leave it / the advisor chooses
>
> **6. The AI that checks my work says, and a second one agrees: this fault cannot be repaired, or this part is not needed. What then?** Leave the part out, ready for you to look at (my pick) / try one other way first / stop it and wait for you
>
> **7. An idea of yours turns out not to work, such as sorting by singer when most pictures name none. What then?** Stop that part and show you why (my pick) / also build the nearest thing that works, unpublished / go on as you said
>
> **8. Which of these may I do without you?** Each can be taken back. Empty: it waits.
> - [ ] Put the old concert page back if the new one breaks the site. Until then visitors see it broken.
> - [ ] Change the finished layout if the archive shows a fault in it, once another AI has checked it, if it changes nothing you picked.
> - [ ] If two reviews of this work find real faults, ask another AI, of a company you already allowed, whether my way is right, and then try another. What it says is advice, never a yes.
>
> **9. Something comes up that nobody foresaw, and I would normally ask you. What then?** Decide what can be taken back, falls under no limit and changes none of your picks, and tell you (my pick) / leave it for you. Whatever your project's limits say I must ask you about waits in any case, such as money, passwords, settings, deleting or going public.

Second opinions never give a permission, and change what the user picked only if the user said so.

## The six looks

Give the numbers you found. Call an estimate rough, and invent none.

- **Quota** of each model and account, and its reset: wait / another model of a company already allowed / the most important part first / keep a share free.
- **Time** against the plan: which part first / a later end.
- **Logins and keys** that end before that: use them first. Renewing goes under "before you go".
- **The machine:** sleep, battery, restart, updates, disk space. Mostly "before you go".
- **Paid limits,** such as CI minutes and storage: stop there / up to <amount> more.
- **Others** on the same files, a reviewer or service that is down: leave that part / take the next strongest reviewer of a company already allowed / go first, and they tell the others.

## Signs for a tick under 3

Question 2 has only the two answers of the example. Say that visitors see nothing only if you checked that merging puts nothing online. Whatever reaches outsiders stands here, even when the merge sets it off. While the grant runs, a tick for something public also covers repairs and updates of the same thing, in the same place, for the same people. A message or package that cannot be taken back goes out only as named.

- **Going public:** who sees it, and can it be taken back? A tick of its own for each release, site or package.
- **A finished part with a fault you could not repair:** only when finished work will be merged, and with the four cases that wait in any case, as in the example.
- **Leftover faults as issues,** only in the user's own repositories, and when the project's line does not answer it. In somebody else's, each issue waits for a yes to its text: "Write down small faults that are left over as notes on the project's GitHub page ("issues"), at most three, none that is already there. Everybody who can see the project can read them; I can close them, but they stay readable. Never for security or lost data: those I tell only you."
- **A merge in somebody else's project, or of a fork:** each pull request by name.
- **Personal data reaches somebody new,** or a message goes out: what, to whom, how many at most.
- **Later sessions will do the same,** updates included: a tick with the exact line for the project's rules ("Later sessions" in `agents/cases/ask-the-user.md` (optional integration: project-cases)). It counts once it is merged, after a second agent has looked.
- **A company that may not read this project yet:** one tick each, with its line ("Another company's model", same page).
- **A password, a key, a live system, real data, an account or a setting:** for which purpose. Real data only after a backup that you have restored once. Live: may you put the old version back if the new one breaks?
- **The limits, the agents' own pages, CI or check tools change:** the exact words. It covers nothing that gives more. If the finished text needs the yes, it waits in any case.
- **An outside package** that costs money or fails a check, or any from `hardcore` on: by name. Below that, a free one that passed needs no tick.
- **Work of somebody you cannot place, or a download with agents or settings:** do they trust it? Otherwise work in a clean copy.

Not a permission, so a question of its own: a choice that is hard to change later (as recommended / let me pick / leave that part), and whether you may wake them. Commands at which your program will wait for a click go under "before you go".
