---
name: 'Gridiron GM'
tech: ['TypeScript', 'React', 'Python', 'pandas', 'nflverse']
title: 'Gridiron GM'
date: 2026-10-19
order: -1
blurb: >-
  A browser NFL GM game with real rosters from 2010 to today. The AI teams only know what scouts
  thought at the time. You know how every career turned out.
lede: >-
  An NFL general manager game inspired by Retro Bowl
liveUrl: 'https://danielportuondo.github.io/nfl-gm/'
liveLabel: 'Pick a team'
liveNote: 'Runs entirely in your browser. No account, and your save stays on your device. Unofficial fan project; data from nflverse (CC BY 4.0).'
repoUrl: 'https://github.com/danielportuondo/nfl-gm'
shot: '/images/projects/gridiron-gm.png'
cardShot: '/images/projects/gridiron-gm-card.png'
shotAlt: 'Gridiron GM trade screen, 2017 Dolphins — Miami offers picks 22 and 54 plus its 2018 first-rounder to Kansas City for pick 10 and Tyreek Hill, and the deal meter reads 78%, likely'
shotCaption: 'the 2017 Dolphins trade screen · the Chiefs accept this 78% of the time'
draft: false
---

My dad and I have been Dolphins fans throughout our entire lives and we've witnessed some pretty
awful draft picks and roster decisions made by general managers over the years. My dad will spend
hours on Wikipedia draft pages going back through old draft classes and telling me who he would have
taken and what he would have done differently. I always tell him hindsight is 20/20 and he wouldn't
have made those picks at the time.

But what if you could go back to 2017 when the Dolphins picked 22nd and draft based on what has
happened since? The Dolphins used that pick on Charles Harris, who turned out to be a bust. What if
instead of drafting Charles Harris, the Dolphins traded the 22nd pick, the 54th pick, and next
year's first rounder to the Chiefs for their first round pick? The Dolphins could have ended up with
Patrick Mahomes + a pre-prime Tyreek Hill for good measure.

I built Gridiron GM so that you can play out what would happen if you made these decisions in
hindsight.

## How the game works

Gridiron GM is inspired by Retro Bowl with added features and rosters consisting of real NFL
players. The AI general managers only know what scouts thought at the time. In 2017, Mahomes is a 75
overall out of Texas Tech. Every rating in the game is the consensus, and the other 31 teams draft,
trade, and sign free agents based on it. Behind the scenes, each player follows his real career, and
games are simulated on how good players actually were.

You can start in any season from 2010 to 2025 with any team, and you get to choose how many seasons
you have as GM to win the team a Super Bowl. You run the draft, trades, free agency, and cuts, then
sim the season week by week. This all runs in your browser on public data from
[nflverse](https://github.com/nflverse).

## Building it with AI agents

I built Gridiron GM in about four weeks with Claude. I wrote the design and the rules, and a group
of agents each took one part: the game sim, the draft, trades, free agency and the salary cap,
player development, the data pipeline, and the UI. I reviewed their work and decided what went in.

The rule I cared about most was that AI teams can't see the future. The code for the screens isn't
allowed to read real career outcomes, and any build fails if it does. I also checked simulated
seasons against real ones, and wrote a script that plays as a GM who knows all of NFL history and
tries to rip off the AI teams hundreds of times. A trade like the Mahomes one should feel like good
scouting, not an exploit. Unsurprisingly, the scripted GM had the most stacked team of all time
within just two seasons while staying under the salary cap and making only deals that would have
been both possible and plausible at the time.

## Try it

Some places to start:

- 2024: trade for Sam Darnold. He's a backup on his fourth team and scouts rate him a 61. A
  sixth-round pick gets him 90% of the time. That year he led the Vikings to 14-3.
- 2022: draft Brock Purdy with whatever pick you want. He went 262nd, the last pick of the draft,
  and the AI teams don't rate him any higher than the real ones did.
- 2017: go get Mahomes.

I still don't think my dad would have taken Mahomes in 2017. But now he gets to see what would have
happened if he did.
