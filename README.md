# CTF Outpost by NOXdev.

**College cybersecurity competition · Jeopardy pilot proposal**

In this capture the flag (CTF) competition, student teams choose cybersecurity puzzles and submit short answers called *flags* for points. For example, a team might compare log entries to reconstruct what happened and explain which clues led them to the answer.

**[Download the two-page faculty guide (PDF)](CTF-Outpost-Faculty-Guide.pdf)** &nbsp; · &nbsp; [Student experience](#what-students-do) &nbsp; · &nbsp; [College checklist](#what-the-college-confirms)

This proposal describes a pilot in development. The event date, challenge list, capacity and fee will be agreed with the college. Live challenges depend on a successful rehearsal.

## What the event fee would cover

**NOXdev. will provide the challenge authors.** The club can choose the topics and difficulty without having to recruit puzzle writers or operate cloud servers.

| Work included in the proposal | What the college receives |
| --- | --- |
| Challenge writing and review | Puzzles matched to the agreed student level, with instructions, hints and a tested solution for each one. |
| Hosting on Amazon Web Services (AWS) in India | A competition website for registration, team formation, submissions and scoring. Teams get private workspaces for live challenges. |
| Rehearsal and event support | A practice run to check access, downloads and scoring, followed by organisers who monitor the event, answer questions and handle issues. |
| Results and review | A final scoreboard for faculty review. Organisers check disputed results before the college announces winners. |

The main inputs to a quote are the number of teams, event length, amount of original content and how many live challenges must run at the same time.

## How challenges reach students

![NOXdev. authors write the puzzles. A second reviewer solves them. Organisers rehearse privately and release the approved set at the agreed time.](images/challenge-release.png)

1. **Write.** The club shares the students’ experience level and preferred topics. Our authors prepare each puzzle, its hints, the accepted answer and a private solution.
2. **Review.** A second person solves the puzzle from the student instructions. The author corrects unclear wording, missing files or scoring issues.
3. **Rehearse.** Organisers upload the reviewed files and live challenges to a private test event. We check access from the college network, team separation and scoring before agreeing on the final set.
4. **Release.** An authorised organiser makes the approved challenges visible at the scheduled time. Students see the tasks and any released hints. Answer keys stay private. If a task needs correction, organisers can pause it and notify every team.

## What students do

1. **Join.** Verify a college email address, sign in with an individual account and join a team.
2. **Choose.** Pick a puzzle from the challenge board. For a file puzzle, download the material and work on a local copy.
3. **Start a live challenge.** One teammate selects **Start**. The whole team receives the same private workspace and countdown. A teammate joining later sees the remaining time.
4. **Submit.** Enter the flag on the competition website. The first correct submission from a team earns that team credit. Repeating it earns no additional points.

### How a private workspace works

![One competition website on AWS routes Team A and Team B to separate copies of the same live puzzle. Each copy has its own files and timer.](images/team-workspaces.png)

A **container** is a separate running copy of a live puzzle. For example, two teams might work on the same practice website. If Team A changes a setting or stops its copy, Team B can continue from where it left off. Both teams submit answers to the same competition website.

AWS provides the computing capacity for these copies. We would prepare capacity for the opening rush and test how many copies can run together. File downloads use no live workspace.

**Proposed limits** — Each team may run two different live challenges at once. Each workspace starts with 60 minutes when ready. The team may add 30 minutes twice, up to the event closing time. Stopping a workspace or letting it expire frees a slot. Recorded scores remain.

## Oversight and fair play

- Students work only on the supplied files and designated practice systems. College systems are outside the competition.
- Authors and administrators use an additional sign-in check. Their responsibilities are separate from student access.
- Organisers record sign-ins, workspace activity and submission outcomes. The college and NOXdev. agree on the notice to students, who can review the records and when they will be deleted.
- Each puzzle uses the same answer for every team. Similar timing or a shared campus network alone cannot establish misconduct. A person reviews disputes. There are no automatic bans.
- If an outage affects play, organisers will notify teams and coordinate a pause or time adjustment with the faculty contact under the agreed rules.

## What the college confirms

- [ ] Faculty coordinator, proposed date, duration and venue or online format
- [ ] Expected number of teams, students per team and experience level
- [ ] Preferred topics, scoring rules, prizes and how disputes will be handled
- [ ] Access to laptops, college email and a campus network test before the event
- [ ] Budget, approval process and a date for the rehearsal

**Suggested next step** — Agree on the event scope and a rehearsal date. NOXdev. can then prepare a cost proposal and confirm the live challenge capacity after testing.

---

[CTF Outpost](https://ctfoutpost.noxdev.tech) · [NOXdev.](https://www.noxdev.tech) · Chennai, India
