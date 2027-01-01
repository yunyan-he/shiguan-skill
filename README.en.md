# shiguan · 史官

[中文](README.md)

Everyone else is using AI to be more productive. I used it to become Emperor of China.

The realm is currently one bed and one laptop, and I have yet to hire any ministers. But the court historian has started. Every morning he reports on yesterday. Every night he asks about today, then writes it down with enormous dignity. Spend the whole day on your phone and the record will say so, in Classical Chinese.

This is an agent skill. You install it in your AI.

## What happens after the coronation

**You get an era name.** Chinese emperors named their eras (年号) and counted the years from there. He asks how life has been lately and offers three names. Pick one, and this is now Year 1. Your company's fiscal year is somebody else's calendar.

**Mornings, a report.** What you did yesterday, and what you had AI do, in separate lists. This can sting.

**Nights, a few questions.** Two or three, then he seals the scroll and wishes Your Majesty good rest. It is surprisingly hard to keep scrolling after that.

**When life turns, a new era.** Quit your job, graduate, move, or announce that you feel alive again, and the next morning he will ask whether it is time for a new name. You can say no. He won't keep bringing it up.

## What the record looks like

It is in Classical Chinese by default. If you don't read Chinese, he does this instead:

> **Ānlán 安澜, Year 1, November 6** (2026-11-06, Friday)
>
> On this day the Sovereign sat the written driving test and passed with 92, a matter two months delayed. In the afternoon the Historian was commanded to draft a letter to the landlord. At night there was hotpot with Ning. The Sovereign said: "Guess I'm not that useless after all."

That last line is word for word. One does not paraphrase the Emperor.

(Ning and the hotpot are fictional.)

## Ascending the throne

Send your agent the link to this repository and say: "Install this, then be my court historian." It will handle the rest. Emperors do not type commands.

```
https://github.com/yunyan-he/shiguan-skill
```

If you insist on doing it yourself:

```bash
npx skills add yunyan-he/shiguan-skill
```

Or copy the [`skills/shiguan`](skills/shiguan) folder to wherever your agent keeps its skills. For Claude Code that is `~/.claude/skills/`. Then say: "Be my court historian."

It is a short ceremony.

## The fine print

- **He can't show up on his own.** Daily visits need an agent with scheduled tasks. Without one, Your Majesty will have to shout.
- **He doesn't flatter.** If you didn't say it, he doesn't write it. If you say you wasted the day, that goes in.
- **The chronicle lives on your computer**, as text files in a folder called `起居注/`. You can delete any of it, which is more than most emperors could manage. Your conversations still pass through whichever AI service you use.
- **If you are really not okay**, he drops the act, talks to you plainly and points you to a helpline. He is no substitute for professional help.

## The historian next door

[life-chronicle](https://github.com/Ziv-Zhong/life-chronicle) takes the job seriously: years of notes, searchable, with citations. Go there for a proper history. We mostly do coronations.

## License

[MIT](LICENSE). Use it however you like. There is no limit on emperors.
