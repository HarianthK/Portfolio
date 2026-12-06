# Notes on the portfolio

Why the site says what it says. The README covers running it.

## Claims have to survive a click

The Registry Points entry once claimed authentication, time-series performance
tracking and real-time updates. Opening the site shows a public search with no
sign-in and nothing pushing live updates.

Someone who reads a feature list, clicks through, and finds something else is
being handed a reason to doubt every other claim on the page. The site's whole
argument rests on its claims being checkable, so the entry now describes what
actually loads: type-ahead search, points totalled per division, competition
history and eligibility. Both endpoints it names are real.

## A claim audit, 2026-11-08

Every claim a visitor can read was checked against its source: the project
repositories, GitHub's search for the pull request counts, and the live sites.
Ten failed. The worst was the first AI entry. It described a multi-agent
supply-chain system with news analytics, geospatial risk scoring and a ~60%
figure, and linked a repository that is a one-day agent which fills in a
business registration form. Nothing in the repository backed the description
or the number, so the entry now describes what the code does, under the name
LangGraph Form Agent, with no figure, and the ~60% node is gone from the
graph. If the supply-chain system exists somewhere else, it needs its own
link before it comes back.

The rest were smaller: deflate said incompressible input never grows (it can
grow by 5 bytes) and quoted a gap to gzip that later work closed, ember's
speed-up range stopped at 5x when its table reaches 6.7x, CHIP-8 said 86
programs where its own notes say 88, Resolve said an alias is chased from
scratch when it starts from servers it already knows, and Upstream said every
pull request was a bug fix. The ~35% figure was worded four ways, two of which
said faster when the measurement was time saved; it now reads as less search
time everywhere, as the résumé has it.

## The figure is the part worth arguing over

Each project carries one number. The temptation is to reach for the biggest one,
and the biggest one is usually coverage, which ages badly and says little.

**Trailblaze** shows roads scored rather than routes served, because anyone can
draw a line between two points. Deciding which line is prettier is the work, and
it is checkable against the roads Arizona already designates as scenic.

**Registry Points** shows dependencies removed rather than features shipped.

**CHIP-8** used to show that every program in the archive runs. It now shows the
86 that were quietly running wrong, because six instructions have two accepted
readings and the emulator had been ignoring which one each program asked for.
Coverage was the easier claim and the less honest one: an emulator that runs
everything can still be computing the wrong answers, and that is exactly what
was happening.

**Nibble** shows the byte count, because a compiler's output is the point.

Counts written into sentences go stale without anyone noticing. The archive
gained a program in September and the CHIP-8 entry had been claiming a total, so
the entries now avoid totals that the world can change underneath them.

## The two machine projects are one story

The emulator came first and was checked against a published instruction suite.
That is what made the compiler worth writing: when a compiled program misbehaves,
the machine is not the suspect. Each entry now names the other, because read
separately they look like two small projects rather than one arc.

## Layout

An asymmetric stack rather than a grid of equal cards. The grid was the shape
the template version used and it flattened every project to the same importance.

The figure alternates sides so the eye keeps moving, but only on entries that
have one. Without that condition the article became a grid with an empty cell
and squeezed the text into 16rem.
