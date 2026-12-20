# CTF Outpost by NOXdev.

**College cybersecurity competition · Jeopardy pilot proposal**

In this capture the flag (CTF) competition, student teams choose cybersecurity puzzles and submit short answers called *flags* for points. For example, a team might compare log entries to reconstruct what happened and explain which clues led them to the answer.

**[Two-page faculty guide (PDF)](CTF-Outpost-Faculty-Guide.pdf)** &nbsp; · &nbsp; [AWS overview](#how-aws-supports-the-event) &nbsp; · &nbsp; [Student experience](#what-students-do) &nbsp; · &nbsp; [College checklist](#what-the-college-confirms)

This proposal describes a pilot in development. The event date, challenge list, capacity and fee will be agreed with the college. Live challenges depend on a successful rehearsal.

## What the event fee would cover

**NOXdev. will write, test and publish every challenge in-house.** The club chooses the topics and difficulty with us. Our team takes care of the puzzles, cloud hosting and technical operations from rehearsal through final results.

| Work included in the proposal | What the college receives |
| --- | --- |
| Original challenge development | Puzzles matched to the agreed student level, with instructions, hints and a solution tested by our team. |
| Hosting on Amazon Web Services (AWS) in India | A competition website for registration, team formation, submissions and scoring. Teams get private workspaces for live challenges. |
| Rehearsal and event support | A practice run to check access, downloads and scoring, followed by organisers who monitor the event, answer questions and handle issues. |
| Results and review | A final scoreboard for faculty review. Organisers check disputed results before the college announces winners. |

The main inputs to a quote are the number of teams, event length, amount of original content and how many live challenges must run at the same time.

## How challenges reach students

![The NOXdev. team writes and tests the puzzles, rehearses the event privately and publishes the approved set at the agreed time.](images/challenge-release.png)

1. **Write.** The club shares the students’ experience level and preferred topics. Our authors prepare each puzzle, its hints, the accepted answer and a private solution.
2. **Test.** Our team solves each puzzle using the student instructions, checks the files and hints, and verifies that the correct answer earns the intended points.
3. **Rehearse.** We upload the files and live challenges to a private test event. We check campus access, team separation and scoring before finalising the set.
4. **Release.** At the agreed time, we publish the tasks on the competition website. Answer keys stay private. If a task needs correction, we can pause it, retest it and notify every team.

## How AWS supports the event

The proposed setup uses **AWS in Mumbai, India**. Students sign in to one competition website. The website handles team accounts, downloads, submissions and the scoreboard. Live puzzles run separately so the competition records stay outside the practice environment.

![Proposed AWS setup in Mumbai. The competition site manages teams and scores. A separate live challenge service provides Team A and Team B with their own private containers.](images/team-workspaces.png)

A **container** is a private running copy of a live puzzle. If two teams open the same practice website, Team A can change a setting or stop its copy while Team B continues working. Teammates share their own copy and countdown.

| What happens | How we plan to manage it |
| --- | --- |
| Many teams start together | Prepare computing capacity before opening and test the expected rush. AWS can add capacity as demand grows. |
| Students connect from campus | Test the live challenge connection with campus IT in advance, including any network permissions the college requires. |
| A workspace expires | End access and release the computing resources. Points already earned remain on the scoreboard. |
| A service is interrupted | Monitor availability, keep private backups and rehearse recovery. Coordinate any pause or time adjustment with the faculty contact. |

For example, **50 teams using two live slots each could require 100 simultaneous workspaces**. This illustrates how registrations affect hosting needs. We confirm the supported capacity through testing. Downloadable puzzles use no live slots.

## What students do

1. **Join.** Verify a college email address, sign in with an individual account and join a team.
2. **Choose.** Pick a puzzle from the challenge board. For a file puzzle, download the material and work on a local copy.
3. **Start a live challenge.** One teammate selects **Start**. The whole team receives the same private workspace and countdown. A teammate joining later sees the remaining time.
4. **Submit.** Enter the flag on the competition website. The first correct submission from a team earns that team credit. Repeating it earns no additional points.

**Proposed limits** — Each team may run two different live challenges at once. Each workspace starts with 60 minutes when ready. The team may add 30 minutes twice, up to the event closing time. Stopping a workspace or letting it expire frees a slot. Recorded scores remain.

## Oversight and fair play

- Students work only on the supplied files and designated practice systems. College systems are outside the competition.
- Authors and administrators use an additional sign-in check. Their responsibilities are separate from student access.
- Organisers record sign-ins, workspace activity and submission outcomes. The college and NOXdev. agree on the notice to students, who can review the records and when they will be deleted.
- Each puzzle uses the same answer for every team. Similar timing or a shared campus network alone cannot establish misconduct. A person reviews disputes. There are no automatic bans.
- After play closes, NOXdev. checks the results, shares the final scoreboard with the faculty coordinator and closes all temporary workspaces.

## What the college confirms

- [ ] Faculty coordinator, proposed date, duration and venue or online format
- [ ] Expected number of teams, students per team and experience level
- [ ] Preferred topics, scoring rules, prizes and how disputes will be handled
- [ ] Access to laptops, college email and a campus network test before the event
- [ ] Budget, approval process and a date for the rehearsal

**Suggested next step** — Agree on the event scope and a rehearsal date. NOXdev. can then prepare a cost proposal and confirm the live challenge capacity after testing.

---

[CTF Outpost](https://ctfoutpost.noxdev.tech) · [NOXdev.](https://www.noxdev.tech) · Chennai, India
