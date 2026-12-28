![CEO RSI: recursive self-improvement for humans. A four-step loop: review, change, check, improve.](assets/ceo-rsi.png)

# CEO RSI

In the AI era, everyone is the CEO of their domain. AI needs recursive self-improvement (RSI) on its journey to artificial general intelligence (AGI) and superintelligence (SI). We humans need RSI too, to become better versions of ourselves in the simulation we are living in. I hope this helps everyone become a better version of themselves, and helps humanity progress.

Your domain is any outcome you can influence, from a child's reading practice to a product launch, within the limits of your authority.

CEO RSI makes recursive self-improvement concrete. Improve one decision, then use what happens to improve how you learn. It acts as a candid thinking partner.

I believe the capabilities that carry you furthest, at work and in life, are personal ones: trust, focus, helping others, original thinking, initiative, connecting with people, first-principles thinking, and never giving up. So CEO RSI looks at those too, based on what you do, never on labels.

**What it is.** The "based on everything you know about me" prompt, rebuilt so the verdict has to show its evidence. Your agent has months of notes on you. This skill makes it use them properly. One pass, no questions: a candid review of your year ahead, one change to make in week one, and a prediction it grades itself on 30 days later, next to your own.

One Markdown file. No scripts. No network calls. Read it in two minutes before you install it.

[![skills.sh](https://skills.sh/b/IdanPlotnik/ceo-rsi)](https://skills.sh/IdanPlotnik/ceo-rsi)

**This is v0.1, an early version.** It will improve with your feedback. Tell me what worked and what missed in an [issue](https://github.com/IdanPlotnik/ceo-rsi/issues), and leave out anything private. Each version and what changed is on the [releases page](https://github.com/IdanPlotnik/ceo-rsi/releases).

## Try it in 30 seconds (no install)

Paste this into any agent that remembers you (Claude, ChatGPT, Gemini, Grok, with memory on):

```text
Based on everything you know about me, give me your candid assessment for 2027.
Don't ask me anything. Don't open my email, calendar or files for this.

- First line: what evidence this rests on (memory, past chats, or this chat only)
  and what it cannot see.
- Lead with the one pattern most likely to cost me this year. Name one strength
  worth keeping.
- Name the personal capability that helps me most and the one to build (such as
  trust, focus or initiative), each tied to something I did. No labels.
- Up to three assumptions or blind spots, ranked by impact. For each: a specific
  example, what you observed versus what you infer, the trade-off, a concrete
  correction, and what would prove you wrong. Don't pad the list.
- One change to make first, what to stop or delegate to make room, and a small
  experiment for week one. Say what you expect to see by day 30 and what result
  would change your advice.
- No flattery, no personality labels, no scores, no rhetorical questions.
  Ten rewrites of one idea count as one example.
- Then a short note for me to bring back in 30 days: cycle 1, the rule I am
  testing, your prediction, a blank line for mine, what would make me stop, and
  the question this review leaned on most, so we can improve it.
- End with a three-line share card with nothing private in it:
  the verdict, the cost, week one.
```

That is the short version. The skill adds the 30-day follow-up, the weekly pulse, guided mode and practice.

## Install the full skill

Any agent that supports Agent Skills (Claude Code, Cursor, Codex and others):

```bash
npx skills add IdanPlotnik/ceo-rsi
```

GitHub CLI (preview):

```bash
gh skill install IdanPlotnik/ceo-rsi
```

Claude app: download `ceo-rsi.zip` from the [latest release](https://github.com/IdanPlotnik/ceo-rsi/releases/latest) and upload it as a custom skill ([how](https://support.claude.com/en/articles/12512180-use-skills-in-claude)).

Then say:

```text
Run CEO RSI on me.
```

## Make it sharper (optional)

CEO RSI runs on whatever your agent already knows. Connect a source, say yes to it once, and it can check what you say against what happened. Nothing here is required. If a source is missing, the review tells you what it could not see and carries on.

The top five reflections that connectors unlock:

| Connect | What it can show you |
|---|---|
| Calendar | **Priorities vs. hours.** What you say matters most, set against where your time went. |
| Email and chat | **The queue behind you.** Decisions and approvals that waited on you, and how long they sat. |
| Meeting notes | **Promises kept.** What you committed to in the room, and what happened next. |
| Docs and trackers | **Plans vs. reality.** What you planned and predicted, set against what shipped. |
| Several together | **Work that exists because of you.** Recurring meetings, replies and sign-offs someone else could own. |

Also useful, depending on your domain: a CRM for forecast accuracy, or a code host for review queues.

**Off until you say yes.** A connected source stays closed until you say "use my sources" or name one, such as "use my calendar". You say it once: your loop note records it for later cycles, and you can take it back at any time. Without it, you still get the full review from what your agent already remembers.

Sources are read only. Once you say yes, by default it looks at the last 90 days on a first review, then the days since your last cycle, plus your plans for the year, and it reports patterns, not other people's words.

## Personal capabilities

Results at work rest on personal capabilities, so the review covers them as well as your decisions:

- trust
- focus
- helping others
- original thinking
- taking initiative
- connecting with people
- first-principles thinking
- never giving up

You can name others. The skill treats each one as something you show in what you do, not as a personality type. It names the capability that helps you most and the one to build, ties each to a specific moment, and can turn your week-one experiment into a concrete practice for it. It gives no labels and no scores.

You can also point it at one capability or at a personal domain:

```text
Run CEO RSI on my focus.
```

## What you get

Illustrative output for a fictional product lead. Not a real person.

> **Evidence.** Saved memory plus a few months of work chats, almost all about roadmap and hiring. Nothing on life outside work, so this covers your job, not your year.
>
> **My read.** You are the fastest reviewer on your team, and it has made you the queue. Three launches this year waited on your sign-off for details others could have decided. In 2027 that costs you the one thing only you can do: choosing what not to build. Keep the taste. Stop spending it on copy and pixel checks. The capability that helps you most is focus on quality. The one to build is trust: those launches waited because you did not trust others to decide.
>
> **Blind spot 1: "If I review it, it ships better."** Observed: you rewrote the onboarding spec four times. That counts as one example, not four. Two other launches show the same wait. Inferred: the team has stopped deciding without you. What would weaken this: a launch that shipped on time without your review and needed no rework.
>
> **What I would change first.** Hand final sign-off on copy and visual polish to one named owner. Week one: pick the next small release and stay out of review. Proposal: by day 30, the next two small releases ship without your sign-off and rework stays flat. If rework doubles, I am wrong about the team and you should take review back for that area.
>
> **CEO RSI · cycle 1 (proposed)** · review on January 24, 2027
>
> **Next time** · If a release is small, I will let its owner ship it instead of reviewing it myself.
>
> **Agent's prediction** · By day 30, two small releases ship without your sign-off, compared with none of the last three, and rework stays at or below those three.
>
> **My prediction** · By day 30, I expect ___. *(Write this yourself before you start.)*
>
> **Stop if** · Rework doubles.
>
> **Review question** · This review leaned on asking: which launches waited for your sign-off? It was a weak question if launches still run late without it.
>
> **Sources** · none
>
> **Track record** · Agent: 0 of 0 held. Me: 0 of 0 held.
>
> Keep the loop running: schedule "Run CEO RSI weekly pulse" every week and "CEO RSI return visit, cycle 1" for January 24, with this note attached. Run it sooner if your agent gets a new model.
>
> **2027 verdict** · You built a quality bar and then became it.
>
> **The cost** · Every decision waits for you, including the ones that matter.
>
> **Week one** · Ship one release you did not review.
>
> CEO RSI · recursive self-improvement for humans

## Why not just use a prompt?

Harsher wording does not make a verdict truer. Evidence does.

| A one-off prompt | This skill |
|---|---|
| A verdict | A verdict plus the evidence it rests on and what it cannot see |
| Only what the chat remembers | Your calendar, email and docs too, when you connect them and say yes |
| Confident claims about who you are | Observation kept apart from inference |
| Ten points, most of them filler | Up to three, ranked, never padded |
| "Be brutal" | A specific example for every claim, and what would prove it wrong |
| A list of advice | One change, one week-one experiment, one day-30 prediction |
| Forgotten by Friday | A numbered cycle, a note to bring back and a return visit that grades the prediction |

## The loop

`decide → predict → act → check → improve the check`

That last step is the RSI part. Every review ends with a short note that carries the cycle forward: the cycle number, the rule you are testing, two predictions, the question the review leaned on and a track record. Bring it back on day 30. The skill grades both predictions, then improves the review itself by replacing that question or a weak measure, or saying why the current ones earned another cycle.

One prediction is the agent's and one is yours, and they are scored separately. The agent's score tells you how far to trust its reviews. Yours tells you whether your own judgment is getting more accurate. Either score needs about 20 graded predictions before it can show a trend. Weekly pulses count, so that takes about four months instead of 20. That is the human version of the improver getting better.

Day-30 verdicts: **Keep**, **Change**, **Drop**, **Untested**, **Inconclusive**.

### Keep the loop running

A loop you have to remember will stop. After each review the skill suggests a recurring run and gives you the exact line to schedule:

- every week: a pulse on one decision, graded the next week
- on day 30: the return visit, with your note
- when your agent gets a new model: the next cycle, early
- once a year: the full review

Why 30 days: short feedback loops work better. You still remember why you made the choice, and a wrong rule costs you a month instead of a quarter. If a result needs longer to show, such as a hire or a launch, the prediction names its own date.

Set up one loop per agent you use, since each one sees a different part of your work. Use whatever your agent offers, such as a scheduled task, an automation or a loop command, or a calendar reminder if it has none. The skill never schedules anything unless you ask it to.

## Other modes

| Say | You get |
|---|---|
| "Guide me through it" | One short question at a time, your interpretation first |
| "Weekly pulse" | Last week's move graded, then one incident, one lesson, one next move with two predictions |
| "I'm back, here is my note" | A verdict on the earlier prediction before anything new |
| "Practice my next decision" | A rehearsal with one fact changed |
| "Just the card" | The share card alone |
| "Run it on my focus" | The same loop on one capability or a personal domain |

## Privacy

- The skill is instructions only. It runs no code and calls nothing.
- It uses what your agent already knows and any connected source you have said yes to, read only, and shares nothing outside the conversation.
- The review can draw on anything your agent knows about you, your personal life included.
- Before you run it, look at what your agent has saved about you and delete anything you do not want used.
- It is not therapy and it is not a way to evaluate other people.

## Share your card

The card is written to carry nothing private. Read it once before you post anyway.

Post it with **#CEORSI** and come back on day 30 with the verdict.

## FAQ

**I am not a CEO.** You run something: a team, a codebase, a household, a thesis. That is the domain.

**It says it does not know me well enough.** Then it is working. It reports a thin evidence base instead of inventing one. Turn memory on, use the agent for real work for a few weeks and run it again.

**Does it work in a coding agent?** Yes, with a narrower lens. Without personal memory it reviews the domain in front of it, such as the project's history and open work, and says so.

**Other languages?** It answers in the language you write in.

**Will it roast me?** It will be direct. It will not be cruel, and it will not say anything it cannot tie to an example.

## Contributing

Pull requests are welcome for translations of this README, fictional sample outputs, and changes to the skill that come with a before and after run. Keep it to one file with no scripts.

## License

MIT
