# Methodology

This page explains what FPM measures and why it is built the way it is, without the math. The
technical detail, with the full bibliography, is in the
[design notes](https://github.com/filippospol/FPM/blob/main/docs/about/fpm-design.md).

## What it's trying to do

Every impact metric is really after the same thing: when a guy is on the floor, does his team win the
possession battle, and how much of that is actually him rather than the four teammates standing next to
him? FPM answers that with one number, in points per 100 possessions above an average player. Zero is
average. About +2.5 or better is a top 20 player, and the best reach +6 to +7.

## Why the obvious approaches fall short

You could just rate players off the box score. It's steady, since a guy tends to put up similar numbers
most nights, but it only sees what it bothers to count. A good screen, a rotation that snuffs out a
drive before it happens, the way a shooter bends a defense just by standing in the corner. None of
that lands in a stat line, and a lot of it is what wins games.

The other option is on/off: how the scoreboard moves when a player is in versus out. That catches
everything, including all the invisible stuff the box score misses. The problem is it's incredibly
noisy, and it can't tell a player apart from whoever he happens to play with. Stick a role player next
to two stars and his on/off looks great. Leave a star on a bad team and he looks ordinary.

So each view is blind in its own way. FPM's whole idea is to make them check each other, and that's where the
"fair" comes from.

## How it actually works

The on/off side gets cleaned up first. RAPM does the bookkeeping that pulls a player apart from his
teammates and opponents, so he's credited for his own effect and not his lineup's. That helps, but one
season of it still bounces around a lot, so FPM doesn't take it at face value. Last season's lineups
are kept in the calculation at a reduced weight, which helps most early in a season, when there are
too few games to tell teammates apart. Then it leans the number
toward what the box score would lead you to expect. If a player's on/off is miles better than his
production says it should be, that's usually a quirk of who he shared the floor with, so FPM pulls him
back toward what he's really doing; if the two line up, it trusts them. That's mostly what stops a bench
guy from topping the leaderboard off a hot three weeks.

From there the number splits into an offensive and a defensive half that add back to the total, so you
can see where a player's value is actually coming from. Plenty of guys are a clear plus on one end and a
minus on the other.

One thing it deliberately doesn't do is strip out shooting luck directly. An earlier version counted
what the shots were worth instead of whether they went in: a wide-open three was valued at the league
rate whether it swished or rimmed out. It sounded right and tested badly. In this league, making shots
and forcing misses are skills that carry over from one season to the next, and grading every shot at
the league average throws that away along with the noise. So the on/off side counts the real score,
and the box score anchor is what keeps one hot month from running away with a rating.

A couple of things keep the comparisons honest. The EuroLeague of 2009 barely resembles today's: the
three point line was pushed out further, the competition's format has been reworked more than once, and
teams shoot far more threes than they used to. So every player is judged against his own season rather
than some fixed yardstick, the way you'd grade each class on its own curve. And because a big and a
guard aren't doing the same job, especially on defense, FPM weighs the
right things for each and sorts players into guard, wing, forward, and big. It also tags everyone by
role, from star down to "too few games," which makes a decent sanity check: if a deep bench player shows
up near the top, that's usually worth a second look.

Last, it tries to stay current. Players peak in their late twenties and slide from there, quickly once
they hit their mid thirties, so a monster year at 27 isn't allowed to vouch for the same guy at 34, and
the rating quietly ages him down. Each season is also tied to a player's own recent form, with older
years fading out, more like a rolling memory than a flat career average. Early in a season, before
there's much to go on, the number leans on what we already knew about him, because six games don't tell
you much; as the year fills in, this season takes over. It behaves like a rubber band: real
improvement or decline drags the rating along, but one rough patch can't snap it to the top.

One group falls outside all of this: a player with no EuroLeague games yet has no rating at all. When
the model is checked against the following season, such a player is counted as a bit below average,
not as average, since that is what newcomers to this level usually are, and a player returning after
a year away is carried forward from his last rating.

## How it was built

None of these knobs were set by feel. Each one had to earn its place by making the model better at
predicting what a player does the *following* season, not at producing a leaderboard that looks tidy
today. A few ideas that sounded reasonable got cut for failing that test, like docking players who change
teams, or stuffing shot-location detail into the prior.

## The one thing it can't do

The quiet work of a great perimeter defender (pressuring the ball, chasing over screens, forcing an
ugly miss) barely registers in the numbers, FPM included. It does well with rim protectors and picks
up good guard defenders when the scoreboard backs them up, but every so often it'll shortchange an
elite guy guarding the ball. That's a limit of what the stats can see, and it's better to say so than pretend
otherwise.

## It can't fully separate a player from his team

This one is worth being plain about. FPM, like every RAPM metric, measures a player's impact inside his
team and its style of play, not in a vacuum. It pulls a player apart from the specific teammates he
shares the floor with, but it can't remove the simple fact that a good system and good teammates make a
player look better, and a weak setup makes him look worse. That's part of why names like Vezenkov and
Tavares turn up near the top across several seasons. They're genuinely excellent, but they also play in
strong, stable setups that feed their strengths, a shooter getting clean looks, a big getting fed at the
rim, and some of that team context lands in their number. A high FPM is best read as impact in a
situation, not a skill score stripped of context.

## The numbers underneath

All of this rides on one modelled number. If you'd rather see the material it is built from, the
[Stats page](../stats/) lays it out for the three most recent seasons: every player's box line and
shooting, each team's ratings, four factors and shot zone mix on both ends, and the lineups, five men at
a time, with their net ratings. You can hold any of it to a date range or the last few games, and read the
player numbers as totals, per game, per 36 minutes or per 50 possessions, which is about one EuroLeague
starter's game and the local cousin of the NBA's per 75, or as rate stats that set pace aside (usage, true
shooting, the rebounding, assist, steal, block and turnover shares). The efficiency numbers there (the
team and lineup ratings, pace and the four factors) strip garbage time; the box lines, the per game, per
36 and per 50 figures, the rate stats and the shot zone splits keep the whole game, so they stay tied
to the official box score. The [method notes](../about/) say exactly which is which and why.

## Bottom line

Put it all together and FPM is really one number trying to be honest about two things at once: what a
player actually did, and how much of it he'll keep doing. It trusts the scoreboard but checks it against
the box score, leans on that box score when the sample is thin, adjusts for era and position, and remembers that players age
and that this season counts most. No single piece is clever on its own. The point is that together they
cover each other's blind spots.
