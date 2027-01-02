# Notes

One dated entry per day, written after the census has run. Facts only: what
moved, and what that does or does not let you conclude. Where an entry names a
repository, the claim is always about a date or a licence field, never about
the quality or safety of anyone's work.

---

## 2026-09-05

The scheduled 07:00 UTC run for today had not appeared in Actions history as
of 07:44 UTC, so the latest available snapshot is still 2026-09-04. The
`daily.yml` schedule trigger was only added to the workflow on 2026-09-04
14:21 CEST; today would be its first scheduled firing, and a first firing can
land later than the cron time. The only two runs on record (12:21 and 12:46
UTC, 2026-09-04) were both manual `workflow_dispatch`, not `schedule`.

The 2026-09-04 snapshot itself is the first census taken after the project's
scope was widened from MCP servers only to the broader agent-tooling
ecosystem (MCP servers, agent frameworks, skills) — total repositories went
from 16,106 to 36,593, and `churn.arrived_count` for that run is 20,487, more
than half the index. That is the widened query set producing first sightings,
not the ecosystem growing 56% in a day. Note that `churn.scope_changed` on
that snapshot reads `false`: the field compares the current query groups
against `groups` stored in the prior run's `servers.json`, and the
pre-widening `servers.json` predates the `GROUPS`/`scope_changed` schema
entirely, so there was nothing to compare against and the flag defaulted to
false. That is a one-time artifact of the schema transition, not a live bug —
now that `servers.json` carries the new schema, a future rescoping would be
detected correctly. Of the 36,593 repositories, 16.7% carry no licence file
and 7.8% (2,846) carry a licence GitHub cannot identify as a standard SPDX
identifier; 29.1% of repositories old enough to qualify (created 365+ days
ago) are abandoned.


---

## 2026-09-08

No census ran today. The last scheduled run was 2026-09-07 17:32 UTC and
neither the 07:00 nor the 12:00 UTC slot fired this morning, so the newest
snapshot is still 2026-09-07; a `workflow_dispatch` run was triggered
manually at 07:55 UTC to fill the gap. Against 2026-09-06, the 2026-09-07
census added 372 repositories (36,908 to 37,280) on 407 arrivals and 35
departures, with `churn.scope_changed` false — this is growth in the index,
not a change in what is measured. The share carrying no licence file moved
for the first time in the recorded window, from 16.7% to 17.1% (6,176 to
6,389): 213 of the day's 372 net additions had no licence file, so more than
half of yesterday's growth was repositories under default exclusive
copyright. Abandonment among repositories old enough to qualify held at
29.1% for the fourth consecutive day.

`collect.py` fixed: `newly_archived` did not require a repository to have
been in the previous index, so a repository first seen already archived was
reported as having been archived that day. On 2026-09-05 that mislabelled 2
of the 4 entries, and on 2026-09-04 at least 2 of 100. `newly_abandoned`
was already correct — a missing prior status reads as `None` — but
`archived` is a boolean whose `.get` default is indistinguishable from a
real `False`, so the membership test had to be explicit. Past snapshots are
not rewritten; the field is correct from the next run onward.

---

## 2026-09-09

No census had run by 08:51 UTC. The last snapshot is 2026-09-08, written by
yesterday's manually dispatched run; the 07:00 UTC slot failed to fire for the
second consecutive day, and a `workflow_dispatch` run was triggered at 08:51
UTC to fill today's gap. Against 2026-09-07, the 2026-09-08 census added 98
repositories net (37,280 to 37,378) on 123 arrivals and 25 departures, with
`churn.scope_changed` false — the smallest daily net addition in the five days
recorded so far, after +372 the day before. The share carrying no licence file
held at 17.1% (6,389 to 6,395): 6 of the day's 98 net additions had no licence
file, against 213 of 372 on 2026-09-07, so the step from 16.7% to 17.1%
recorded yesterday did not continue. Abandonment among repositories old enough
to qualify moved to 29.0% from 29.1%, its first movement in the recorded
window; 6 repositories crossed into `abandoned` and 3 were newly archived.

The dispatched run completed at 09:54 UTC and wrote `data/daily/2026-09-09.json`
with an empty `errors` list. Against 2026-09-08 it added 190 repositories net
(37,378 to 37,568) on 223 arrivals and 33 departures, `churn.scope_changed`
false. The share carrying no licence file held at 17.1% for the third
consecutive day (6,395 to 6,412), and abandonment among repositories old enough
to qualify held at 29.0% for the second. 14 repositories crossed into
`abandoned`, against 6 the day before, and 3 were newly archived.

---

## 2026-09-10

No snapshot existed at 08:05 UTC and a `workflow_dispatch` run was triggered
then; it is still collecting at the time of writing. The 2026-09-08 and
2026-09-09 entries above record that the 07:00 UTC slot "failed to fire", and
the run history contradicts that: every day since 2026-09-05 has produced
exactly two scheduled runs, and both arrive hours after their nominal slot.
The first run of each day started at 11:09, 11:32, 13:19, 12:00 and 12:11 UTC
on 09-05 through 09-09, against a `0 7 * * *` cron, and the second at 14:50,
15:10, 17:32, 16:17 and 16:12 against `0 12 * * *`. The 2026-09-06 and
2026-09-07 snapshots were written by those delayed scheduled runs
(`generated_at` 12:29 and 14:19 UTC), so the schedule does deliver the census
unassisted; on the other three days a manual dispatch at around 08:00 UTC got
there first and the guard step turned the delayed run into a no-op. The
mechanism is delay of four to six hours, not a dropped slot, which matches
GitHub's documented behaviour for schedules on the hour under load.

---

## 2026-09-11

No snapshot existed at 11:11 UTC and no scheduled run had started (the last
run of any kind was the 16:04 UTC no-op on 2026-09-10), so a
`workflow_dispatch` was triggered at 11:12 UTC; it is collecting at the time
of writing. This is a longer delay than the four-to-six-hour range recorded
yesterday, which makes 2026-09-11 the first day since 2026-09-05 with no
scheduled run by late morning UTC.

The 2026-09-10 snapshot (the newest available) is `complete` with an empty
`errors` list: 37,750 repositories, up 182 net on 219 arrivals and 37
departures, `churn.scope_changed` false. The share with no licence file
slipped from 17.1% to 17.0% (6,412 to 6,423 on a larger base) after three
days flat; abandonment among eligible repositories held at 29.1%. 13
repositories crossed into `abandoned` and 5 were newly archived. 11 of the 37
departures are matched by an arrival with the same repository name under a
different owner (for example `theagenticguy/erpaval` to
`laithalsaadoon/erpaval`, `kpavlov/tachyon` to `tachyonmcp/tachyon`): those
are renames or transfers, not exits, so real turnover that day was closer to
26 out and 208 in.

## 2026-09-12

No snapshot existed at 07:01 UTC and no run of any kind had started, so a
`workflow_dispatch` was triggered; it is collecting at the time of writing.
The 07:00 slot has not fired on time on any day since 2026-09-08.

Yesterday's 12:03 UTC scheduled run failed, and the failure is a defect in
the workflow rather than in the collector. The run was created at 12:03
while the 11:11 dispatch was still collecting, waited in the concurrency
group, and started at 12:17:13, seven seconds after the dispatch had pushed
the day's census. `actions/checkout` defaults to the commit the run was
created for, so the guard step inspected a tree from before that push,
found no snapshot, collected for an hour, and lost the result to a rebase
conflict on six files. Checkout now pins `ref: main`, so a queued run reads
the branch as it is when the run starts. The dispatch's snapshot is the one
in the dataset; nothing was lost.

The 2026-09-11 snapshot is `complete` with an empty `errors` list: 37,950
repositories, up 200 net on 242 arrivals and 42 departures,
`churn.scope_changed` false. Both figures are the highest since the
2026-09-07 scope-driven spike; the 7-day mean is 236 in and 34 out. The
share with no licence file held at 17.0% (6,454), abandonment among
eligible repositories at 29.1%. 12 repositories crossed into `abandoned`
and 5 were newly archived. 8 of the 42 departures reappear as an arrival
with the same repository name under a different owner, so real turnover was
closer to 34 out and 234 in.

## 2026-09-14

No snapshot existed at 07:16 UTC and no run had started, so a
`workflow_dispatch` was triggered; it is collecting at the time of writing.
The 07:00 slot did not fire on 2026-09-13 either: that day's census came
from the 12:00 slot (run started 12:34 UTC, snapshot generated 13:37). The
07:00 slot has not fired on time on any day since 2026-09-08.

The 2026-09-13 snapshot is `complete` with an empty `errors` list: 38,259
repositories, up 192 net on 230 arrivals and 38 departures,
`churn.scope_changed` false. Both figures sit on the 7-day mean of 228 in
and 35 out. The share with no licence file held at 17.0% (6,502),
abandonment among eligible repositories at 29.0%. 9 repositories crossed
into `abandoned` and 9 were newly archived, five of the latter under one
owner. 8 of the 38 departures reappear as an arrival with the same
repository name under a different owner or casing, so real turnover was
closer to 30 out and 222 in.

Total stars rose 118,138 to 18,792,783, the largest one-day rise in the
series against a 7-day mean of about 64,000. Two arrivals explain most of
it: `reactive-resume/reactive-resume` (42,666 stars, MIT, created
2020-03-25), which is the departed `reactive-resume/app` under a new name,
and `drawdb-io/drawdb` (39,507 stars, AGPL-3.0, created 2023-07-16), which
is new to the index. Neither is a new project; the star total moved because
the scope's topic queries picked them up, not because the ecosystem grew.

Addendum, 08:16 UTC: the dispatch finished and the 2026-09-14 snapshot
is `complete` with an empty `errors` list: 38,414 repositories, up 155
net on 175 arrivals and 20 departures, `churn.scope_changed` false. Both
are below the 7-day mean of 224 in and 34 out; 20 out is the lowest
since 2026-09-08. The share with no licence file held at 17.0% (6,538),
abandonment among eligible repositories at 29.1%. 9 repositories crossed
into `abandoned`, none were newly archived. Total stars rose 43,021, back
on the ordinary daily rate after yesterday's two-repository jump.

## 2026-09-21

No snapshot existed at 07:02 UTC and no run had started, so a
`workflow_dispatch` was triggered; it is collecting at the time of writing.
The 07:00 slot has still not fired on any day: every census from 2026-09-15
to 2026-09-20 came from the 12:00 slot, starting between 11:49 and 12:28
UTC, and the second scheduled run of each day landed at 15:37 to 16:33 UTC
and exited on the guard. No note was written for 2026-09-15 through
2026-09-20; those six snapshots exist and are `complete` with empty
`errors` lists.

The 2026-09-20 snapshot is `complete` with an empty `errors` list: 39,418
repositories, up 161 net on 191 arrivals and 30 departures,
`churn.scope_changed` false. Both figures are below the 7-day mean of 213
in and 43 out. The share with no licence file fell to 16.8% (6,637), the
first reading below 16.9% in the series; abandonment among eligible
repositories held at 29.2%. 8 repositories crossed into `abandoned` and 4
were newly archived, three of the latter under one owner. 11 of the 30
departures reappear as an arrival with the same repository name under a
different owner or casing. Total stars rose 64,664 to 19,264,153; the
largest arrival is `tonhowtf/omniget` (13,988 stars, GPL-3.0, created
2026-02-11), which is new to the index rather than new to GitHub.

## 2026-09-22

No snapshot existed at 07:56 UTC and no run had started: the new 03:23
slot (moved off the top of the hour in 078fbb3 on 2026-09-21) did not fire
on its first day, so a `workflow_dispatch` was triggered at 07:56 UTC and
is collecting at the time of writing. Yesterday's dispatch at 07:02 UTC
failed at 08:05 UTC in the push step: the push was rejected because
096744e and 078fbb3 had landed on `main` during collection, and the retry
rebase stopped on a content conflict in `docs/index.html`, a rendered
file that both sides had changed. The day was saved by the scheduled run
created at 15:56 UTC, which found no snapshot and collected. The push
retry rebases but cannot resolve a conflict in rendered output; re-running
`render.py` after the rebase stops would. Not changed here.

The 2026-09-21 snapshot is `complete` with an empty `errors` list: 39,627
repositories, up 209 net on 251 arrivals and 42 departures,
`churn.scope_changed` false. Arrivals are the highest since 2026-09-15
(289) and above the 7-day mean of 218; departures sit close to the 7-day mean
of 45. The share with no licence file held at 16.8% (6,643), licences GitHub
cannot identify at 7.8% (3,081), abandonment among eligible repositories
at 29.2%. 7 repositories crossed into `abandoned` and 2 were newly
archived. 6 of the 42 departures reappear as an arrival with the same
repository name under a different owner or casing. Total stars rose 78,291
to 19,342,444; the largest arrival is `TykTechnologies/tyk` (10,826 stars,
created 2014-05-07, `license_state` non-standard), new to the index rather
than new to GitHub, followed by `bostrot/wslmanager` (4,005, non-standard)
and `miqdadbadjuber/anti-slop` (3,438, MIT, created 2026-08-07).

## 2026-09-24

No snapshot for 2026-09-24 existed at 07:49 UTC and no run had started:
the 03:23 slot has not yet fired on time: it did not fire on 2026-09-22,
started 5 h 18 min late (08:41 UTC) on 2026-09-23, and has not fired today, so a `workflow_dispatch` was
triggered at 07:49 UTC (run 35971734327) and is collecting at the time of
writing.

The 2026-09-23 snapshot is `complete` with an empty `errors` list: 39,963
repositories, up 213 net on 253 arrivals and 40 departures,
`churn.scope_changed` false. Arrivals are above the 7-day mean of 197 and
departures match the 7-day mean of 42; 10 of the 40 departures reappear as
an arrival with the same repository name under a different owner or casing.
No licence file 16.7% (6,664), unidentifiable licence 7.8% (3,113),
abandonment among eligible repositories 29.1%; 10 repositories crossed
into `abandoned` and 5 were newly archived. Total stars rose 77,220 to
19,469,829; the largest arrival is `feder-cr/invisible_playwright_mcp`
(31,634 stars, MIT, created 2024-08-04), new to the index rather than new
to GitHub.

## 2026-09-28

No snapshot for 2026-09-28 existed at 07:13 UTC and no run had started;
the 03:23 slot has still not fired on time (over 2026-09-24 to 2026-09-27
the census commit landed between 08:53 and 10:26 UTC), so a
`workflow_dispatch` was triggered at 07:13 UTC (run 36390491416) and is
collecting at the time of writing. No notes were written for 2026-09-25 to
2026-09-27.

The 2026-09-27 snapshot is `complete` with an empty `errors` list: 40,745
repositories, up 222 net on 249 arrivals and 27 departures,
`churn.scope_changed` false. Arrivals sit above the 7-day mean of 216;
departures are the fewest since 2026-09-22 and below the 7-day mean of 35.
At least 6 of the 27 departures reappear as an arrival with the same
repository name under a different owner or casing (the arrivals list is
capped at 200 of 249), including `itigges22/ATLAS` to `inferstep/ATLAS`
(2,096 stars). No licence file 16.6% (6,775), unidentifiable licence 7.8%
(3,180), abandonment among eligible repositories 29.2%; 8 repositories
crossed into `abandoned` and 3 were newly archived. Total stars rose
42,391 to 19,782,351, the smallest daily rise since at least 2026-09-20;
the largest arrival is `jub0t/Concat` (3,763 stars, AGPL-3.0, created
2026-08-25).

## 2026-10-05

No snapshot for 2026-10-05 existed at 07:04 UTC and no run had started;
the 03:23 slot still fires late (the scheduled runs on 2026-10-03 and
2026-10-04 started at 09:16 and 09:56 UTC), so a `workflow_dispatch` was
triggered at 07:04 UTC (run 37275704548) and is collecting at the time of
writing. No notes were written for 2026-09-29 to 2026-10-04.

The 2026-10-04 snapshot is `complete` with an empty `errors` list: 42,375
repositories, up 193 net on 228 arrivals and 35 departures,
`churn.scope_changed` false. `active` fell 34 to 19,728, its first fall in
the last seven rows, while `slowing` rose 189 to 8,503, the largest one-day
rise in that window. `daytonaio/daytona` (71,670 stars) is among the 4
newly archived repositories; 14 crossed into `abandoned`, and abandonment
among eligible repositories holds at 29.2%. Total stars rose 58,606 to
20,304,324; the largest arrival is `milind-soni/OpenMausBot` (4,018 stars,
Apache-2.0, created 2026-08-11).

## 2026-10-12

No snapshot for 2026-10-12 existed at 07:01 UTC and no run had started;
the 03:23 slot still fires hours late (the scheduled runs on 2026-10-10
and 2026-10-11 started at 09:59 and 10:08 UTC), so a `workflow_dispatch`
was triggered at 07:01 UTC (run 38215528250) and committed the day's
census at 08:19 UTC; the scheduled run created at 11:04 UTC found it and
exited. No notes were written for 2026-10-06 to 2026-10-11.

The 2026-10-11 snapshot is `complete` with an empty `errors` list: 43,882
repositories, up 256 net on 284 arrivals and 28 departures,
`churn.scope_changed` false. Both churn figures sit below the prior 7-day
means (338 arrivals, 131 departures, the latter lifted by 337 and 317 on
2026-10-08 and 2026-10-09); 28 departures ties 2026-09-28 as the fewest
since 2026-09-27. `DSH-EAC/EAC-Desktop` left and `Ebony-Vinyl/EAC-Desktop`
(1,972 stars, MIT) arrived on the same day under the same repository name.
`active` rose 121 to 20,285, abandonment among eligible repositories is
29.0%, 9 repositories crossed into `abandoned` and 4 were newly archived;
total stars rose 86,506 to 20,883,557. The largest arrival is
`nirholas/fresh-start` (6,229 stars, licence GitHub cannot identify,
created 2026-03-31).

The 2026-10-12 snapshot is `complete` with an empty `errors` list: 44,069
repositories, up 187 net on 234 arrivals and 47 departures,
`churn.scope_changed` false. `active` rose 101 to 20,386, 8 repositories
crossed into `abandoned`, 2 were newly archived, and abandonment among
eligible repositories holds at 29.0%; total stars rose 124,727 to
21,008,284.

## 2026-10-13

No snapshot for 2026-10-13 existed at 07:12 UTC and no run had started
for the day; the 03:23 slot has not fired on time on any day since at
least 2026-10-10 (scheduled starts at 09:59, 10:08 and 11:04 UTC). A
`workflow_dispatch` was triggered at 07:12 UTC (run 38361259514). Until it
commits, the newest snapshot is 2026-10-12, already described above.

Over the seven days from 2026-10-05 to 2026-10-12 the index grew 1,524
to 44,069 repositories and `active` grew 695 to 20,386; the share
without a licence file fell from 16.3% to 16.0%, and abandonment among
eligible repositories stayed between 28.4% and 29.2%. Nothing else in
that window moved against the trend.

## 2026-10-14

No snapshot for 2026-10-14 existed at 07:12 UTC and no run had started;
the 03:23 slot again did not fire on time (the 2026-10-13 scheduled runs
started at 10:47 and 17:00 UTC). A `workflow_dispatch` was triggered at
07:13 UTC (run 38526892655) and committed the census at 08:27 UTC.

The 2026-10-13 snapshot is `partial`: one search page failed with HTTP 502
(`topic:mcp stars:30..39 page 3`), so up to 100 repositories in that band
were not seen, and some of its 206 departures (against 47 and 28 on the two
days before) are likely an artefact of the missed page rather than repositories
leaving. Some churn is renames: `AIAnytime/Awesome-MCP-Server` left as
`AIAnytime/Awesome-MCP-Servers` arrived, and `0xbosonax/poly-alpha-lab` as
`0xbsnx/poly-alpha-lab`. The index counted 44,208 repositories (+139 net,
345 arrivals), `active` 20,564, abandonment among eligible repositories
28.9%; `cloudflare/playwright-mcp` is among the 3 newly archived. The
collector now retries 5xx responses, which it previously re-raised at once.

The 2026-10-14 snapshot is `complete` with an empty `errors` list: 44,618
repositories, up 410 net on 482 arrivals and 72 departures,
`churn.scope_changed` false. The arrivals are partly recovery from the
previous day's missed page: 60 of the 200 listed arrivals sit in the 30 to
39 star band, and 140 of the 200 were created before 2026-10-01. `active`
rose 276 to 20,840, 13 repositories crossed into `abandoned`, 6 were newly
archived, and abandonment among eligible repositories is 29.0%; total stars
rose 118,886 to 21,358,586.

## 2026-10-15

No snapshot for 2026-10-15 existed at 07:12 UTC and no run had started;
the 03:23 slot did not fire on time for a ninth straight day. Over
2026-10-07 to 2026-10-14 the first scheduled run of each day started
between 08:51 and 11:04 UTC, five to eight hours after its cron time. A
`workflow_dispatch` was triggered at 07:13 UTC (run 38697263413) and
committed the census at 08:26 UTC.

The snapshot is `partial`: the connection dropped on
`topic:claude-code stars:80..119 page 8` (`RemoteDisconnected`), so up to
100 repositories in that band were not seen and some of the 91 departures
may be an artefact. The index counted 44,775 repositories (+157 net, 248
arrivals), `churn.scope_changed` false, `active` 20,905, abandonment among
eligible repositories 29.0%, no licence file 15.8%; 9 crossed into
`abandoned` and 7 were newly archived. The collector now also retries
dropped connections, which `urlopen` raises outside `URLError` and the
retry from 2026-10-14 therefore did not catch.

## 2026-10-20

The census is `complete` with no errors, but the 03:23 UTC slot again
started late: run 39395252229 was created at 08:41 UTC and committed at
10:00 UTC. The index counted 46,126 repositories (+275 net: 355 arrivals,
80 departures, against 33 to 51 departures on each of the previous four
days), `churn.scope_changed` false. `active` rose 259 to 21,923, 11
repositories crossed into `abandoned`, 8 were newly archived, abandonment
among eligible repositories is 28.7%, and the share with no licence file
fell to 15.4% from 15.8% a week earlier; total stars rose 114,433 to
22,020,377.

## 2026-10-26

The snapshot says `complete` with no errors, but it undercounts. Run
40297228877 started at 09:08 UTC, not 03:23, and committed at 10:30 UTC.
It recorded 1,016 departures against 40 the day before, which took the
index down 718 to 46,953 and total stars down 731,000. Of the departures,
974 are in the agents group and 607 carry `topic:claude-code`. The live
search API at 16:15 UTC still lists 80 `topic:claude-code` repositories
with 20,000 or more stars; the snapshot has 73, and six of the live
list are absent from it, all six in the departure list. In the 1,000 to 1,999 star band the live
API returns 250 and the snapshot has 194. Treat today's departures, the
fall in `active` to 22,851 and the fall in stars as a collection gap, not
movement in the ecosystem. `churn.scope_changed` is false. Tomorrow's
census will put the missing repositories back as arrivals.

The collector took a search page's results as they came. A search GitHub
cuts short still returns 200, with `incomplete_results` set and items
missing. It now retries such a page up to three times and records an
error if the flag is still set. It also checks that each drained slice
returned as many repositories as its `total_count`, up to 1,000, and
records an error when it did not. A short census will now say `partial`
in its status. This run did not log which slices came back short, so the
flag is the likely cause but is not proven.

## 2026-10-27

No snapshot for today at 08:12 UTC: the 03:23 slot had not started, and no
run was queued. Since 2026-10-18 the first scheduled run of each day has
started between 08:09 and 09:08 UTC, never near 03:23. Run 40471980420 was
dispatched by hand at 08:13 UTC; the concurrency group queues any late
scheduled run behind it. The newest data is still the 2026-10-26 snapshot,
whose 1,016 departures were a collection gap, so there is no new movement
to report. Today's run is the first with the retry on `incomplete_results`
and the per-slice count check; if those work, the missing repositories
return as arrivals.

The dispatched run committed at 10:14 UTC. The snapshot says `partial`
with 7 errors, which is the new check doing its job: five slices came back
short (the largest `topic:mcp-server stars:5`, 686 of 786) and two pages
stayed `incomplete_results` after three tries. Of the 1,016 repositories
missing on 2026-10-26, 934 returned, but 993 others left, so the index
rose only 270 to 47,223. The flagged slices explain about 108 of the 993.
The rest sit in slices the check did not flag: 601 are in the mcp group,
529 have 2 to 4 stars and 380 have 16 to 99. The census is still dropping
about a thousand repositories a day by a route the collector does not yet
see, so day-on-day arrivals and departures are not movement until that is
found. `churn.scope_changed` is false; abandonment among eligible
repositories reads 27.5% against 28.3%, inside the same noise.

The gap also rewrites `first_seen`. The collector takes `first_seen` from
the previous day's `servers.json` alone, so a repository missing for one
day returns as new: 934 repositories that the 2026-10-25 index dated
2026-09-04 or later now read 2026-10-27. Today's 993 departures will do the
same when they return. Not fixed here: keeping the date across an absence
needs a record of departed repositories, which is a change to what the
repository stores and belongs in `docs/PIPELINE.md` first.

## 2026-12-08

The 03:23 UTC slot did not fire: by 08:13 UTC no run had started for
2026-12-08 (the last scheduled runs started at 13:50 and 23:01 UTC on
2026-12-07), so the census was dispatched by hand (run 48017538933) and this
note reads the 2026-12-07 snapshot. The index grew from 53,931 to 55,941
repositories over the seven days since 2026-11-30, with 300 to 443 arrivals
and 41 to 93 departures a day after the 347 of 2026-11-30; on 2026-12-07,
329 arrived, 41 left, 13 became abandoned and 7 were archived, and
`churn.scope_changed` is false. Abandonment among eligible repositories eased
from 27.6% to 27.3% and repositories without a licence file from 10.4% to
10.2%, both within a slow drift rather than a step. Every snapshot this week
is `partial` because between 1 and 14 slices returned one result fewer than
`total_count` (11 slices and 11 repositories on 2026-12-07, several of them
the same slices each day); that is a dozen repositories, not the thousand of
October, and the cause is not established, so the check stays as it is.

## 2026-12-09

The 03:23 UTC slot did not fire for the second day running: by 08:13 UTC no
run had started for 2026-12-09 (the two scheduled runs for 2026-12-08 started
at 14:40 and 21:27 UTC, 11 and 12 hours after their slots), so the census was
dispatched by hand (run 48258870809) and this note reads the 2026-12-08
snapshot. Of the last ten scheduled runs one started within two hours of its
slot (04:33 UTC on 2026-12-04); the other nine started between 2 h 50 min and
13 h 38 min late. On 2026-12-08 the index reached 56,220
repositories: 346 arrived, 67 left, 17 became abandoned and 6 were archived,
with `churn.scope_changed` false. Abandonment among eligible repositories held
at 27.3% and repositories without a licence file at 10.2%; 12 slices again
returned one result fewer than `total_count`, the same order as the week
before.

## 2026-12-10

Today's census ran, but only because a run was late: the two scheduled runs
after the 2026-12-09 slots were created at 17:00 UTC and at 00:12 UTC on
2026-12-10, and the second, having crossed midnight, took today's snapshot at
01:51 UTC. That is 15.8 hours after the previous snapshot instead of about 24,
so the lower counts (234 arrivals against 409, 46 departures against 67) are
mostly a shorter interval: scaled to 24 hours they are 356 and 70, inside the
range of the past week. The index stands at 56,750 repositories with
`churn.scope_changed` false, 8 became abandoned and 5 were archived;
abandonment among eligible repositories is 27.2% and repositories without a
licence file 10.1%, against 27.5% and 10.3% on 2026-12-03. Nothing else
moved, and 10 slices again returned one result fewer than `total_count`.

## 2026-12-11

Today's census ran at 02:44 UTC, before the 03:23 UTC slot, so it was again a
late run from the day before; no run for today's own slot had started by 08:13
UTC. The index reached 57,072 repositories with 424 arrivals and 102
departures over 26.5 hours and `churn.scope_changed` false, but 54 of the
departures reappear among the arrivals under another name (same creation date,
same description, star count within 10% or 5 stars), 26 of them from a single
account. Set aside, that leaves about 370 arrivals and 48 departures; the same
match finds 14 to 34 pairs a day in the six days before, so the churn counts
include renames and transfers every day and today more than usual. Another 13
repositories became abandoned and 11 were archived, abandonment among eligible
repositories is 27.1% against 27.5% on 2026-12-04, and 14 slices each returned
one result fewer than `total_count`.

## 2026-12-12

Today's census ran on today's own 03:23 UTC slot, finishing at 04:08 UTC, the
first on-slot run after two days of late carry-overs. The index reached 57,422
repositories, net +350, with 398 arrivals and 48 departures over about 25.4
hours and `churn.scope_changed` false; 15 departures reappear among the
arrivals under another name by the same creation-date, description and star
match used yesterday, the low end of the recent 14 to 54 range. Another 18
repositories became abandoned and 6 were archived, abandonment among eligible
repositories held at 27.1%, repositories with no licence file held at 10.1%,
and 12 slices each returned one result fewer than `total_count`.

## 2026-12-13

Today's census was created at 01:19 UTC and finished at 02:55 UTC, before the
03:23 UTC slot, so it is a late firing of an earlier slot rather than today's
own; the snapshot is dated today either way. The index reached 57,662
repositories, net +240, with 288 arrivals and 48 departures over about 22.8
hours and `churn.scope_changed` false; 13 departures reappear among the
arrivals under another name by the same creation-date, description and star
match. Another 13 repositories became abandoned and 3 were archived,
abandonment among eligible repositories held at 27.1%, repositories with no
licence file fell to 10.0% from 10.1%, and 7 slices each returned one result
fewer than `total_count`.

## 2026-12-14

Today's census was created at 01:07 UTC and finished at 02:41 UTC, before the
03:23 UTC slot, so like yesterday it is a late firing of an earlier slot; the
snapshot is dated today either way. The index reached 57,965 repositories, net
+303, with 349 arrivals and 46 departures over about 23.8 hours and
`churn.scope_changed` false; 10 departures reappear among the arrivals under
another name by the same creation-date, description and star match. Another 8
repositories became abandoned and 10 were archived, abandonment among eligible
repositories held at 27.1%, repositories with no licence file held at 10.0%,
and 7 slices each returned one result fewer than `total_count`.

## 2026-12-15

Today's census was created at 06:49 UTC, 3 hours 26 minutes after the 03:23 UTC
slot, and finished at 08:32 UTC; no run had to be triggered by hand. The index
reached 58,360 repositories, net +395, with 518 arrivals and 123 departures over
about 29.8 hours and `churn.scope_changed` false; 35 departures reappear among
the arrivals under another name by the same creation-date and description
match, including all three departures above 1,000 stars, so the departure count
above the recent 41 to 102 range is mostly renames. Another 5 repositories
became abandoned and 9 were archived, abandonment among eligible repositories
fell to 27.0% from 27.1%, repositories with no licence file held at 10.0%, and
6 slices each returned one or two results fewer than `total_count`.

## 2026-12-16

Today's census was created at 04:25 UTC, 1 hour 2 minutes after the 03:23 UTC
slot, and finished at 06:03 UTC; no run had to be triggered by hand. The index
reached 58,632 repositories, net +272, with 344 arrivals and 72 departures over
about 21.5 hours and `churn.scope_changed` false; 20 departures reappear among
the arrivals under another name by the same creation-date and description
match, including two of the three departures above 1,000 stars. Another 17
repositories became abandoned and 13 were archived, abandonment among eligible
repositories held at 27.0%, repositories with no licence file fell to 9.9% from
10.0%, the first reading under 10% in `history.csv`, and 7 slices each returned
one result fewer than `total_count`.

## 2026-12-17

The 03:23 UTC slot did not fire: by 08:12 UTC no run had started for
2026-12-17 (the last scheduled runs started at 14:36 and 19:30 UTC on
2026-12-16, after that day's snapshot was already taken), so the census was
dispatched by hand (run 50007824811) and this note reads the 2026-12-16
snapshot, already described above. Nothing in the data is new since that entry:
58,632 repositories, abandonment among eligible repositories at 27.0%, no
licence file at 9.9%, `churn.scope_changed` false, and the same 7 slices one
result short of `total_count`. It is the first morning since 2026-12-09 with
no snapshot for the day by 08:00 UTC; on 2026-12-11, 12-13 and 12-14 the own
slot also did not fire, but a late run from the day before had already taken
the snapshot after midnight.

## 2026-12-18

The 03:23 UTC slot did not fire for a second day running: by 08:12 UTC no run
had started for 2026-12-18 (the two scheduled runs since yesterday's snapshot
started at 10:07 and 15:53 UTC on 2026-12-17 and finished within 15 seconds,
after the snapshot was already taken), so the census was dispatched by hand
(run 50254732680) and this note reads the 2026-12-17 snapshot, taken by the
hand-dispatched run at 09:59 UTC. The index reached 59,030 repositories, net
+398, with 485 arrivals and 87 departures over about 27.9 hours and
`churn.scope_changed` false; 20 departures reappear among the arrivals under
another name by the same creation-date and description match, and the one
departure above 1,000 stars is not among them. Another 12 repositories became
abandoned and 3 were archived, abandonment among eligible repositories fell to
26.9% from 27.0%, repositories with no licence file held at 9.9%, and 6 slices
each returned one result fewer than `total_count`.

## 2026-12-19

The 03:23 UTC slot did not fire for a third day running: by 08:13 UTC no run
had started for 2026-12-19 (the two scheduled runs since yesterday's snapshot
started at 09:50 and 15:51 UTC on 2026-12-18, after the snapshot was already
taken), so the census was dispatched by hand (run 50463950829) and this note
reads the 2026-12-18 snapshot, taken at 10:02 UTC. The index reached 59,343
repositories, net +313, with 393 arrivals and 80 departures over about 24.1
hours and `churn.scope_changed` false; 24 departures reappear among the
arrivals under another name by the same creation-date and description match,
including 3 of the 7 departures above 1,000 stars, and `netdata/netdata`
(81,936 stars) is among the 4 that do not. Another 13 repositories became
abandoned and 6 were archived, 4 of them under one owner; abandonment among
eligible repositories held at 26.9%, no licence file at 9.9%, and 9 slices
each returned one result fewer than `total_count`.

## 2026-12-20

The 03:23 UTC slot did not fire for a fourth day running: by 08:13 UTC no run
had started for 2026-12-20 (the one scheduled run since yesterday's snapshot
started at 15:03 UTC on 2026-12-19, after the snapshot was already taken), so
the census was dispatched by hand (run 50600514907) and this note reads the
2026-12-19 snapshot, taken at 09:50 UTC. The index reached 59,612
repositories, net +269, with 313 arrivals and 44 departures over about 23.8
hours and `churn.scope_changed` false; 15 departures reappear among the
arrivals under another name by the same creation-date and description match,
and the one departure above 1,000 stars (2,990) is not among them. Another 7
repositories became abandoned and 8 were archived; abandonment among eligible
repositories held at 26.9%, repositories with no licence file fell to 9.8%
from 9.9%, and 12 slices each returned one result fewer than `total_count`.

## 2026-12-21

The 03:23 UTC slot did not fire for a fifth day running: by 08:13 UTC no run
had started for 2026-12-21 (the one scheduled run since yesterday's snapshot
started at 15:19 UTC on 2026-12-20, after the snapshot was already taken), so
the census was dispatched by hand (run 50757960243) and this note reads the
2026-12-20 snapshot, taken at 09:54 UTC. The index reached 59,852
repositories, net +240, with 289 arrivals and 49 departures over about 24.1
hours and `churn.scope_changed` false; 19 departures reappear among the
arrivals under another name by the same creation-date and description match,
and the one departure above 1,000 stars (`ZSeven-W/openpencil`, 7,668 stars)
is not among them. Another 15 repositories became abandoned and 5 were
archived; abandonment among eligible repositories fell to 26.8% from 26.9%,
repositories with no licence file held at 9.8%, and 8 slices each returned one
result fewer than `total_count`.

## 2026-12-22

The 03:23 UTC slot did not fire for a sixth day running: by 08:13 UTC no run
had started for 2026-12-22 (the two scheduled runs since yesterday's snapshot
started at 10:53 and 19:13 UTC on 2026-12-21, after the snapshot was already
taken), so the census was dispatched by hand (run 51008258660) and this note
reads the 2026-12-21 snapshot, taken at 10:06 UTC. The index passed 60,000 for
the first time at 60,234 repositories, net +382, with 457 arrivals and 75
departures over about 24.2 hours and `churn.scope_changed` false; 37
departures reappear among the arrivals under another name by the same
creation-date and description match, including 2 of the 3 departures above
1,000 stars, and `zzet/gortex` (2,982 stars) is the one that does not. Another
4 repositories became abandoned and 9 were archived; abandonment among
eligible repositories fell to 26.7% from 26.8%, repositories with no licence
file held at 9.8%, licences GitHub cannot identify rose to 8.2% from 8.0%, and
6 slices each returned one result fewer than `total_count`.

## 2026-12-23

The 03:23 UTC slot did not fire for a seventh day running: by 08:14 UTC no run
had started for 2026-12-23 (the two scheduled runs since yesterday's snapshot
started at 10:29 and 16:58 UTC on 2026-12-22, after the snapshot was already
taken), so the census was dispatched by hand (run 51284158191) and this note
reads the 2026-12-22 snapshot, taken at 10:01 UTC. The index reached 60,464
repositories, net +230, with 388 arrivals and 158 departures over about 23.9
hours and `churn.scope_changed` false; the departures are the most since
2026-11-30, and 69 of them are one block: repositories under 69 different
owners, all created on 2026-12-21, all with 70 stars and no forks, which
entered the index in that day's snapshot and were gone from the next. They
also account for 69 of the 457 arrivals reported for 2026-12-21. Of the other
89 departures, 26 reappear among the arrivals under another name by the same
creation-date and description match, and neither of the 2 above 1,000 stars
does. Another 19 repositories became abandoned and 8 were archived;
abandonment among eligible repositories held at 26.7%, repositories with no
licence file fell to 9.7% from 9.8%, and 9 slices each returned one result
fewer than `total_count`.

## 2026-12-24

The 03:23 UTC slot did not fire for an eighth day running: by 08:12 UTC no run
had started for 2026-12-24 (the two scheduled runs since yesterday's snapshot
started at 10:27 and 16:44 UTC on 2026-12-23, after the snapshot was already
taken), so the census was dispatched by hand (run 51543159124) and this note
reads the 2026-12-23 snapshot, taken at 10:01 UTC. The index reached 60,831
repositories, net +367, with 440 arrivals and 73 departures over about 24.0
hours and `churn.scope_changed` false; 19 departures reappear among the
arrivals under another name by the same creation-date and description match,
none of the departures had 1,000 stars or more, and `zzet/gortex` (3,033
stars), reported here as a departure on 2026-12-22, is back under the same
name. Another 11 repositories became abandoned and 9 were archived; abandonment
among eligible repositories held at 26.7%, repositories with no licence file
held at 9.7%, licences GitHub cannot identify rose to 8.3% from 8.2%, and 10
slices each returned one result fewer than `total_count`.

## 2026-12-25

The 03:23 UTC slot did not fire for a ninth day running: by 09:12 UTC no run
had started for 2026-12-25 (the two scheduled runs since yesterday's snapshot
started at 10:41 and 16:37 UTC on 2026-12-24, after the snapshot was already
taken), so the census was dispatched by hand (run 51760941512) and this note
reads the 2026-12-24 snapshot, taken at 09:57 UTC. The index reached 61,160
repositories, net +329, with 452 arrivals and 123 departures over about 23.9
hours and `churn.scope_changed` false; 42 of the departures share one of three
creation dates (19 from 2026-12-15, 12 from 2026-12-01, 11 from 2026-09-21),
and 21 others reappear among the arrivals under another name by the same
creation-date and description match. One departure had more than 1,000 stars,
`bouob/tickets_hunter` (1,139), with no match among the arrivals; the dataset
does not record why a repository leaves. Another 17 repositories became
abandoned and 7 were archived; abandonment among eligible repositories fell to
26.6% from 26.7%, repositories with no licence file held at 9.7%, licences
GitHub cannot identify held at 8.3%, and 9 slices each returned one result
fewer than `total_count`.

## 2026-12-26

The 03:23 UTC slot did not fire for a tenth day running: by 08:18 UTC no run
had started for 2026-12-26 (the two scheduled runs on 2026-12-25 were created
at 10:48 and 16:41 UTC and skipped collection because the dispatched census had
already covered the day), so the census was dispatched by hand (run
51920876585) and this note reads the 2026-12-25 snapshot, taken at 11:02 UTC.
The index reached 61,465 repositories, net +305, with 392 arrivals and 87
departures over about 25.1 hours and `churn.scope_changed` false; 17 of the
departures reappear among the arrivals under another name by the same
creation-date and description match, and none had 1,000 stars or more. Another
13 repositories became abandoned and 14 were archived; abandonment among
eligible repositories held at 26.6%. Repositories with no licence file fell to
9.6% from 9.7% (5,904 from 5,909), licences GitHub cannot identify held at
8.3%, and 10 slices each returned one result fewer than `total_count`.

## 2026-12-27

The 03:23 UTC slot did not fire for an eleventh day running: by 08:12 UTC no
run had started for 2026-12-27 (the two scheduled runs on 2026-12-26 were
created at 10:19 and 15:45 UTC, after the dispatched census had already covered
the day), so the census was dispatched by hand (run 52079822600) and this note
reads the 2026-12-26 snapshot, taken at 09:59 UTC. The index reached 61,767
repositories, net +302, with 349 arrivals and 47 departures over about 22.9
hours and `churn.scope_changed` false; departures are the lowest of the last
seven snapshots, and 16 of the departures reappear among the arrivals under
another name by the same creation-date and description match. Two departures
had more than 1,000 stars, `inkeep/agents` (1,519) and
`xingrui7878-crypto/LokoSpace-AI-Desktop` (1,489), neither with a match among
the arrivals; the dataset does not record why a repository leaves. Another 9
repositories became abandoned and 6 were archived; abandonment among eligible
repositories fell to 26.5% from 26.6%, repositories with no licence file held
at 9.6%, licences GitHub cannot identify held at 8.3%, and 7 slices each
returned one result fewer than `total_count`.

## 2026-12-28

The 03:23 UTC slot did not fire for a twelfth day running: by 08:13 UTC no run
had started for 2026-12-28 (the two scheduled runs on 2026-12-27 were created
at 10:30 and 16:21 UTC), so the census was dispatched by hand (run
52254536923) and this note reads the 2026-12-27 snapshot, taken at 09:53 UTC.
The index reached 62,095 repositories, net +328, with 393 arrivals and 65
departures over about 23.9 hours and `churn.scope_changed` false; 20 of the
departures reappear among the arrivals under another name by the same
creation-date and description match. Two departures had more than 1,000 stars:
`collabs-inc/collab-public` (3,090), which that match misses although
`collabs-inc/collab-canvas` arrived with the same creation date and star
count, and `deepcoldy/botmux` (2,532), with no counterpart among the arrivals;
the dataset does not record why a repository leaves. Another 9 repositories
became abandoned and 10 were archived; abandonment among eligible repositories
fell to 26.4% from 26.5%, repositories with no licence file fell to 9.5% from
9.6% with the count unchanged at 5,920, licences GitHub cannot identify held
at 8.3%, and 10 slices each returned one result fewer than `total_count`.

## 2026-12-29

The 03:23 UTC slot did not fire for a thirteenth day running: by 08:13 UTC no
run had started for 2026-12-29 (the two scheduled runs on 2026-12-28 were
created at 11:53 and 20:10 UTC), so the census was dispatched by hand (run
52479553674) and this note reads the 2026-12-28 snapshot, taken at 09:57 UTC.
The index reached 62,524 repositories, net +429, with 500 arrivals and 71
departures over about 24.1 hours and `churn.scope_changed` false; arrivals are
the most since 518 on 2026-12-15, 208 of them were created in the last 30
days, and 27 of the departures reappear among the arrivals under another name
by the same creation-date and description match. No departure had more than
1,000 stars; the largest, `lynote-ai/ai-study-agent` (517), is missed by that
match although `lynote-ai/ai-study-guide-maker` arrived with the same creation
date and 519 stars. Another 14 repositories became abandoned and 8 were
archived; abandonment among eligible repositories held at 26.4%, repositories
with no licence file held at 9.5%, licences GitHub cannot identify held at
8.3%, and 9 slices each returned one result fewer than `total_count`.

## 2026-12-30

The 03:23 UTC slot did not fire for a fourteenth day running: by 08:13 UTC no
run had started for 2026-12-30 (the two scheduled runs on 2026-12-29 were
created at 11:20 and 17:24 UTC), so the census was dispatched by hand (run
52709722864) and this note reads the 2026-12-29 snapshot, taken at 09:59 UTC.
The index reached 62,940 repositories, net +416, with 477 arrivals and 61
departures over about 24.0 hours and `churn.scope_changed` false; 227 of the
arrivals were created in the last 30 days, and 24 of the departures reappear
among the arrivals under another name by the same creation-date and
description match. No departure had more than 500 stars, and the largest
arrival, `Redocly/redoc` (26,084), was created in 2015, so it is new to the
index and not a new project. Another 18 repositories became abandoned and 13
were archived; abandonment among eligible repositories fell to 26.3% from
26.4%, repositories with no licence file held at 9.5%, licences GitHub cannot
identify held at 8.3%, and 9 slices each returned one result fewer than
`total_count`.

## 2026-12-31

The 03:23 UTC slot did not fire for a fifteenth day running: by 08:13 UTC no
run had started for 2026-12-31 (the two scheduled runs on 2026-12-30 were
created at 10:56 and 17:08 UTC), so the census was dispatched by hand (run
52929489113) and this note reads the 2026-12-30 snapshot, taken at 10:01 UTC.
The index reached 63,350 repositories, net +410, with 494 arrivals and 84
departures over about 24.0 hours and `churn.scope_changed` false; 239 of the
arrivals were created in the last 30 days, and 23 of the departures reappear
among the arrivals under another name by the same creation-date and
description match, the largest being `JetBrains/thinkrail` (8,647 stars), now
`thinkrail/thinkrail`; the largest departure without such a match is
`notinferred/keypaste` (2,855). Another 15 repositories became abandoned and 9
were archived; abandonment among eligible repositories held at 26.3%, repositories
with no licence file fell to 9.4% from 9.5% while their count rose to 5,974
from 5,957, licences GitHub cannot identify held at 8.3%, and 10 slices each
returned one result fewer than `total_count`.

## 2027-01-01

The 03:23 UTC slot did not fire for a sixteenth day running: by 08:13 UTC no
run had started for 2027-01-01 (the two scheduled runs on 2026-12-31 were
created at 11:16 and 17:21 UTC), so the census was dispatched by hand (run
53111609017) and this note reads the 2026-12-31 snapshot, taken at 09:57 UTC.
The index reached 63,717 repositories, net +367, with 450 arrivals and 83
departures over about 23.9 hours and `churn.scope_changed` false; 198 of the
arrivals were created in the last 30 days. Of the departures, 28 reappear
among the arrivals under another name by the same creation-date and
description match, the largest being `isair/jarvis` (2,538 stars), now
`ilyssa-software/jarvis`, and no other departure had more than 712 stars.
Another 15 repositories became abandoned and 8 were archived; abandonment
among eligible repositories held at 26.3%, repositories with no licence file
held at 9.4%, licences GitHub cannot identify held at 8.3%, and 10 slices each
returned one result fewer than `total_count`.

## 2027-01-02

The 03:23 UTC slot did not fire for a seventeenth day running: by 08:12 UTC no
run had started for 2027-01-02 (the two scheduled runs on 2027-01-01 were
created at 11:27 and 17:36 UTC), so the census was dispatched by hand (run
53270695968) and this note reads the 2027-01-01 snapshot, taken at 09:56 UTC.
The index reached 63,996 repositories, net +279, with 339 arrivals and 60
departures over about 24.0 hours and `churn.scope_changed` false, but
repositories pushed within 30 days fell to 32,428 from 32,434, the first fall
in that count since 2026-12-10, as 416 moved from active to slowing. Of the
arrivals, 154 were created in the last 30 days. Of the departures, 20 reappear
among the arrivals under another name by the same creation-date and
description match; the largest departure without such a match is
`bytedance/UI-TARS-desktop` (39,588 stars). Another 10 repositories became
abandoned and 10 were archived; abandonment among eligible repositories fell
to 26.1% from 26.3%, repositories with no licence file held at 9.4%, licences
GitHub cannot identify held at 8.3%, and 6 slices each returned one result
fewer than `total_count`.
