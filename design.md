# Your Project Design

**Author:** Pragyam Tiwari
**Course:** CSC 59866  
**Selected project and option:** Reproducible distributed systems lab platform 
**Current assignment:** 2  
**Submission deadline:** Nov 13<br>
**Presentation:** Nov 16<br>
**Last updated:** Nov 13  
**Document status:** Proposed

## Progress note

Assignment 2 adds the requirements (Section 2) and a draft comparison of five approaches (Section 3), and responds to Tanvir Islam's feedback: the evidence did not show that setup differences change results, "comparable results" was undefined, the cut mechanism was unnamed, and the scope was too large. I ran the lab 12 times ([results](evidence/experiment/results.csv)). With a controlled start the final state always agreed, but catch-up time ranged from 1.1 s to 6.1 s when only the cut moment changed, and starting replicas before the primary left no replica running. I defined comparable results as proposed targets, chose `docker network disconnect` as the cut, and marked the minimum scope and required YAML fields. Open: data from real students, and Windows/Linux checks.

## Contents

- [1 Problem research and scope](#1-problem-research-and-scope)
- [2 Requirements and system specification](#2-requirements-and-system-specification)
- [3 Alternatives and selected solution](#3-alternatives-and-selected-solution)
- [4 Architectural design](#4-architectural-design)
- [5 Component design and interfaces](#5-component-design-and-interfaces)
- [6 Data structure design](#6-data-structure-design)
- [7 Algorithm design and execution](#7-algorithm-design-and-execution)
- [8 Failures and security](#8-failures-and-security)
- [9 Implementation and feasibility](#9-implementation-and-feasibility)
- [10 Testing and verification](#10-testing-and-verification)
- [11 Operation maintenance and future work](#11-operation-maintenance-and-future-work)
- [12 Revision history and references](#12-revision-history-and-references)

## 1 Problem research and scope

**Problem and affected people:** In a distributed systems course, students run a small multi-machine program on their own laptops and trigger failures such as a network cut. Two students who follow the same instructions can see different results, and neither can tell whether the difference comes from their code or their computer. Students may spend hours debugging correct code or learn the wrong lesson. Instructors cannot describe one expected result for the class, cannot compare work fairly, and end up fixing laptops one at a time. (A distributed system is a program split into parts that run on different machines and talk over a network. A container is a lightweight package holding a program and what it needs to run.)

*Concrete scenario.* A student starts a three-node database (a primary copy and two replica backups, each in a container). A replica starts before the primary is ready and never syncs. The student then cuts the primary-to-replica link for ten seconds and sees that replica stay stale, and concludes "replicas do not catch up after a cut," which is wrong. A classmate whose replica started correctly sees it catch up. The lesson only works if events happen in the same order every time.

| Stakeholder | Need | Pain today |
|---|---|---|
| Student | Run the lab, trigger a failure, and trust what they observe | Cannot tell a bug in their code from an environment quirk |
| Instructor | One expected result per exercise, easy to compare work | Fixes machines one at a time; results differ per student |
| Lab author (instructor or TA) | Add a new lab or failure without writing new tooling | Each lab needs its own hand-written setup and failure scripts |

**Current workflow:** (1) Student starts each service by hand or with a shared Docker Compose file. (2) Student waits and guesses when the services are ready. (3) Student types a command to cut the network link at whatever moment they choose. (4) Student reads logs and decides what happened. (5) Student removes containers; old data may remain for the next run. Difficulty occurs at steps 2, 3 and 5: readiness is guessed, failure timing depends on typing, and leftovers carry over.

**Evidence:** *Sources (Section 12).* Labtainers (Irvine et al., 2017) is about cybersecurity labs, so it only supports the general point that environment differences make lab exercises hard to share. Docker documentation says Compose waits only until a container is running, not ready, unless a health check is added, and that `docker compose down` keeps named volumes unless `-v` is used. The NSF CyberTraining page shows only that funding exists for training materials. None of these shows that students see different outcomes from a network cut, so I tested that directly.

*My experiment (revised for Assignment 2).* I wrote a small three-node replicated log ([node.py](evidence/experiment/node.py)) and ran it 12 times with [run_trials.py](evidence/experiment/run_trials.py) on one machine (macOS, Docker Desktop 29.2.1). Each run wrote about 5 values per second for 20 s and cut the primary-to-replica1 link for 10 s. Raw rows: [results.csv](evidence/experiment/results.csv).

| Condition (4 runs each) | Cut start | Final agreement | Catch-up time after reconnect | Missing on replica1 at end of cut |
|---|---|---|---|---|
| Primary ready first, cut at the scheduled moment | 4 s | 4 of 4 | 5.8 to 6.1 s | 49 |
| Primary ready first, cut started at a varying moment (4.7 to 8.8 s, as a student typing it would) | 4.7 to 8.8 s | 4 of 4 | 1.1 to 5.4 s | 49 to 50 |
| Replicas started before the primary, no readiness wait | 4 s | 0 of 4 | never (both replicas had exited) | not measurable |

What this shows: (1) when only the moment of the cut changed, catch-up time varied by a factor of five (1.1 s to 6.1 s), because the backlog is replayed while new writes still arrive; a student comparing with a classmate would see a different "catch-up time" with identical code. (2) Start order alone decided whether any replica existed at all. (3) With a controlled start and timing, the numbers were nearly identical across runs (catch-up spread 0.3 s). Limits: the node program is my own simplified model, not student code; replicas that exit when the primary is not yet reachable is my assumption about a naive implementation; all runs were on one laptop; no students were involved. Planned and not yet done: ask two or three students or a TA what differences they saw in distributed systems labs, and rerun on a second operating system. The remaining unchecked assumptions are listed in Section 2.

**Cut mechanism and its limits:** The runner will cut the link with `docker network disconnect` and `docker network connect` on the target container (here replica1), using the Docker command line that students already have. It needs no proxy, no extra privileges and no change to the application, and it runs on macOS, Windows and Linux with Docker, unlike Pumba, which its documentation says targets Linux only. Limits: it isolates one container from the whole lab network rather than cutting a single pair of services (acceptable here because replicas do not talk to each other; I will check this in the design); timing is only accurate to about 0.3 s (the 10 s cut measured 10.3 s); I have tested it only on macOS Docker Desktop, so Windows and Linux behaviour is unverified. Fallback if a lab needs a per-link cut or added delay: Toxiproxy, which requires pointing the services at the proxy.

**Six-week contribution:** A small runner driven by a YAML lab file, demonstrated on one lab (the three-node database, a ten-second network cut). The runner reads the file, starts the services, waits until each is healthy, cuts the link on schedule, records results, and cleans up. Because six weeks is short, I separate the minimum from the stretch:

- *Minimum (must work):* one lab file for the three-node database; start, wait for health checks, one `network_cut` failure at a scheduled time for a set duration, a results file with the measurements below, and cleanup that removes containers, network and volumes.
- *Stretch (only if time remains):* repeated-trial mode, a second failure type (stop a container or add delay), a second lab file to prove reuse.

The measurements are values saved during the cut, values the replica missed, catch-up time, and whether all nodes finally agreed. A sketch of the lab file (illustrative; the exact format is decided later). Fields marked `# required` must be present; the others have defaults:

```yaml
lab: replicated-kv                 # required: lab name, used in the results file
services:                          # required: at least one service
  primary:  {image: kv-node, role: primary, health: /ready}   # image and health required
  replica1: {image: kv-node, role: replica, health: /ready}
  replica2: {image: kv-node, role: replica, health: /ready}
failure:                           # required for a lab with a failure
  type: network_cut                # required: only network_cut in the minimum
  target: replica1                 # required: service isolated from the lab network
  start_after_seconds: 10          # required: seconds after the workload starts
  duration_seconds: 10             # required
measure: [writes_during_cut, missing_on_replica, catch_up_seconds, final_agreement]  # required
workload: {writes_per_second: 5, total_seconds: 30}   # optional, default shown
cleanup: {remove_volumes: true}                       # optional, default true
```

**Semester II scope:** Make the YAML format general enough for other labs and failures, support more nodes and workloads, add repeated trials to find which setup details (readiness, cut timing, versions, container resources, leftover data) must be controlled, and add instructor-friendly output for comparing runs.

**Exclusions:** This semester: one lab (the replicated database), one failure type (network cut), student laptops with Docker. Not included: other exercises or failures in the prototype, cloud setups, grading, and a user interface.

![Workflow of a student running the lab today versus with the proposed runner. Today: start services by hand, guess readiness, type the cut command, read logs, leftover data remains. Proposed: read YAML lab file, start services, wait for health checks, cut link on schedule, save results file, clean up.]](assets/workflow.svg)

Figure 1. Current manual workflow (top) and proposed runner workflow (bottom). The three manual steps that cause inconsistent results (guessing readiness, typing the cut, leftover data) become automatic steps driven by one YAML lab file.

## 2 Requirements and system specification

| ID | Required behavior and conditions | Acceptance check | Design and test reference |
|---|---|---|---|
| F1 | Given a valid YAML lab file, the runner starts every listed service and reports it ready only after its health check passes. No fault is injected before all services are ready. | Start the three-node lab with the replicas listed first; the log shows the primary healthy before any replica is started or the cut scheduled. | Add as design develops |
| F2 | The runner cuts the connection between the primary and the target replica at `start_after_seconds` after the workload starts and restores it after `duration_seconds`. | Run with start 10 s and duration 10 s; the recorded cut start is 10 s (within the Q1 tolerance) and the recorded length is 10 s (within tolerance). | Add as design develops |
| F3 | The runner writes one results file per run with: values saved during the cut, values missing on the cut-off replica at the end of the cut, catch-up time after reconnect, and whether all nodes finally agree. | The results file exists after the run and every field has a value, or an explicit "not measurable" with a reason (for example, a replica never started). | Add as design develops |
| F4 | After a run, the runner removes the lab's containers, network and volumes, so the next run starts empty. | After two runs in a row, the second run's first read from every node returns no data from the first run, and no lab containers, networks or volumes remain. | Add as design develops |
| F5 | The lab (services, failure, measurements, cleanup) is defined only in the YAML file; changing the failure duration or the target service needs no change to runner code. | Change `duration_seconds` from 10 to 5 in the file only; the recorded cut length is about 5 s. | Add as design develops |
| C1 | After the cut is restored and the workload has stopped, every node that is running must end with the same stored values (no value lost, none applied twice or out of order). | Cut during the workload, reconnect, and compare all three nodes' contents; a violation would be a replica that skips a value written during the cut. | Add as design develops |
| Q1 | **Comparable results (proposed targets, unmeasured).** Two runs of the same lab file on different laptops are *comparable* if all of these hold: final agreement is the same (true) in both; the recorded cut length is within 10 ± 0.5 s; the cut starts within 1 s of its scheduled time; writes during the cut differ by at most 2; and catch-up time differs by at most 1 s when the cut starts at the same scheduled moment. | Run the lab 10 times on one laptop and 3 times on a second laptop with a different operating system; compute the spread of each quantity and report the share of run pairs that meet all five conditions. Target: at least 90% of pairs. | Add as design develops |
| Q2 | One command runs the whole lab (start, wait, cut, record, clean up) on a student laptop in under 3 minutes for the 30 s workload (proposed). | Time the command from start to finished results file on a laptop with Docker installed. | Add as design develops |

**Why these thresholds.** They are proposals, set from my 12-run experiment (Section 1): with a controlled start and the same cut moment, catch-up time varied by 0.3 s and values missing by 0 to 1, while changing the cut moment alone moved catch-up time by about 5 s. The tolerances in Q1 are therefore tight enough to detect an uncontrolled cut moment but loose enough to allow normal timing noise. They will be revised after more runs; until then they are not results.

**Inputs and outputs:**

- *Ordinary example.* Input: `lab.yaml` for the replicated database (start 10 s, duration 10 s, 5 writes per second for 30 s). Output: a results file such as `writes_during_cut: 49`, `missing_on_replica: 49`, `catch_up_seconds: 5.9`, `final_agreement: true`, plus the lab name, start and end times and tool versions (values are from my experiment, not from the final tool).
- *Unsuccessful example.* Input: the same file, but the replica service fails to become healthy within the readiness timeout. Output: no failure is injected; the run stops with the error "replica1 not ready after 60 s", the results file records `final_agreement: not measurable` with that reason, and cleanup still runs. A second unsuccessful input is a file missing a required field (for example `duration_seconds`); the runner rejects it before starting anything and names the missing field.

**Assumptions:** (A1) Students have Docker installed and can run it on macOS, Windows or Linux; check by running the setup on one laptop of each type (macOS checked, others not). (A2) `docker network disconnect/connect` behaves the same on the three systems; check with the Q1 cross-laptop runs. (A3) Instructors want one expected result per exercise; check by asking a TA or instructor (not yet done). (A4) Differences in setup change what students see; supported by my experiment on one machine, still to be checked with students (not yet done). (A5) Replicas do not need to talk to each other in this lab, so isolating one container from the network equals cutting the primary-to-replica link; check in Assignment 3's design.

**Constraints:** One student, about six weeks for the prototype, free tools only (Docker, Docker Compose, a scripting language), a normal laptop with 8 GB of memory, one lab and one failure type in the prototype, no cloud, no grading and no user interface.

## 3 Alternatives and selected solution

| Approach and source | Useful behavior | Limitation | Evidence or assumption |
|---|---|---|---|
| 1. Manual setup (simple baseline): student starts each container and types the cut command | Needs no extra tools; full control | Readiness guessed, cut moment depends on typing, leftovers stay; fails F1, F2, F4, Q1 | My experiment: varying the cut moment changed catch-up time 1.1 to 6.1 s; starting replicas first left none running |
| 2. Shared Docker Compose file ([Docker docs](https://docs.docker.com/compose/intro/compose-application-model/)) | Same services and settings for every student; one command to start | No readiness wait without health checks; named volumes survive `down`; no scheduled cut or results file | Docker documentation (startup order, `compose down`); my two-service test |
| 3. Compose plus Toxiproxy ([Toxiproxy](https://github.com/Shopify/toxiproxy)) | Cuts or delays a connection through an HTTP API; works on any operating system Docker runs on | Services must be pointed at the proxy, changing the lab; still no readiness, results or cleanup | Project documentation; not yet tried |
| 4. Compose plus Pumba ([Pumba](https://github.com/alexei-led/pumba)) | Stops containers, adds delay and loss | Documentation says it targets Linux, not Windows; no readiness, results or cleanup | Project documentation; not tried |
| 5. YAML-driven runner using Compose and `docker network disconnect` (candidate) | One file defines the lab; runner covers readiness, scheduled cut, results and cleanup (F1 to F5); no proxy or extra privileges | More code to build and test; cuts a whole container, not one link; timing accurate to about 0.3 s | My experiment used this cut mechanism on macOS; Windows and Linux untested |

**Choice and reason (draft, final in Assignment 3):** Approach 5, because it is the only one that can meet all of F1 to F5 and Q1 with free tools on any operating system Docker supports, and because the YAML file gives the reuse across labs that the platform needs. It carries more build effort than approaches 2 to 4, which is why the minimum scope is limited to one lab and one failure type. Approach 1 is kept as the baseline to compare against, and approach 3 as the fallback if a per-link cut is needed.

### Decision 1

**Context and requirement:** Why is a choice needed?  
**Options:** Plausible alternatives.  
**Decision and reason:** What you selected and why.  
**Consequences:** Benefits, costs, and limitations.  
**Status and revisit condition:** Proposed or accepted; what might change it?

### Decision 2

**Context and requirement:** Replace.  
**Options:** Replace.  
**Decision and reason:** Replace.  
**Consequences:** Replace.  
**Status and revisit condition:** Replace.

## 4 Architectural design

**Boundary and outside participants:** Replace.

**Main parts and messages:** Explain responsibilities and labeled arrows.

**Where parts run:** Identify shared machines and dependencies.

**What I build reuse or simulate:** Replace.

## 5 Component design and interfaces

| Component | Responsibility | Input | Output or state change |
|---|---|---|---|
| Replace | Replace | Replace | Replace |

**Critical operation:** Name and purpose.

**Input:** Fields, types, allowed values, caller identity, and example.

**Output:** Fields, meanings, and example.

**Errors:** Conditions and appropriate caller actions.

**Repeated or overlapping calls:** Define the behavior.

## 6 Data structure design

| Record or structure | Fields and example values | Relationships and rules | Persistence |
|---|---|---|---|
| Replace | Replace | Replace | What survives restart? |

**Ownership:** Identify the authoritative place for important facts.

**Invalid combinations:** Explain how they are prevented or detected.

**Retention and deletion:** Explain how long data is needed and what deletion changes.

## 7 Algorithm design and execution

```text
ALGORITHM NAME(inputs)
    replace with input checks
    replace with decisions and state changes
    replace with output and error behavior
```

**Normal sequence:** Numbered steps or an explained sequence diagram.

**Interrupted sequence:** Failure point, surviving state, and recovery.

**Overlapping activity:** A conflicting execution and the mechanism that handles it.

**Resource estimate:** A small justified estimate if it affects the choice.

## 8 Failures and security

| Scenario | State that may survive | Expected behavior | Planned check |
|---|---|---|---|
| Replace | Replace | Replace | Replace |

**Selected adverse case for the prototype:** Name the case and why it matters.

**Excluded conditions and consequences:** Replace.

| Possible misuse and affected asset | Response | Remaining limitation and check |
|---|---|---|
| Replace | Replace | Replace |

## 9 Implementation and feasibility

**Minimal path:** The smallest useful end-to-end operation.

**Feasibility experiment:** Question, procedure, evidence, finding, design consequence.

**Current implementation:** Distinguish implemented, reused, simulated, blocked, and deferred.

**Run instructions and CI:** Link README.md and the recorded check.

**The Finals presentation only:** Use the already-submitted design for the demo. Put the AI-generated demo code in `finals/src/` and the recording in `finals/video/finals-demo.mp4`. **Only the code and video are required; no README, additional writing, or supporting-evidence files or links are needed.** Upload the code and video by December 21, 2026, at 6:00 p.m. New York time. The same video must include both the Assignment 6 presentation of the submitted design and the high-level demonstration of the running core prototype, with a combined duration of at most 10 minutes. Explain the expected inputs, main actions, expected outcomes, and how the observations align with the design; source-code review, debugging, and a full implementation walkthrough are not required. No feedback recap is required in The Finals video. This does not require revising or resubmitting DESIGN.md.

## 10 Testing and verification

| Test and requirement | Setup and procedure | Expected result | Status and evidence |
|---|---|---|---|
| T1 normal operation | Replace | Replace | Planned until run |
| T2 correctness rule | Replace | Replace | Planned until run |
| T3 adverse scenario | Replace | Replace | Planned until run |

**Baseline and comparison question:** Replace.

**Workload and environment:** Inputs, counts, timing, overlap, versions, machine, and reset.

**Measurements:** Units and populations, including unsuccessful operations.

**Actual results:** Explain what happened and what the evidence supports.

**Limits and next test:** State remaining uncertainty.

## 11 Operation maintenance and future work

**Startup and diagnosis:** How to run the system and recognize a problem.

**Recovery:** Action, preserved state, and verification of recovery.

**One future change:** Effects on components, interfaces, data, and tests.

**Update and rollback:** How to change versions and recover a working configuration.

**Responsible design:** Connect people, data, access, reuse, and resource use to choices.

| Risk | Early sign | Response or fallback |
|---|---|---|
| Replace | Replace | Replace |

| Semester II milestone | Dependency | Completion evidence | Essential or optional |
|---|---|---|---|
| Replace | Replace | Replace | Replace |

## 12 Revision history and references

### Feedback received and incorporated

| Feedback source and date | Feedback or issue | Response and revised section | Status and remaining action |
|---|---|---|---|
| Tanvir Islam, on Assignment 1 | Central claim (setup differences change results) is not supported; Labtainers is about security labs and NSF shows only funding; own test showed only that Compose does not wait for readiness. | Ran the lab 12 times varying start order and cut moment; results in a table with limits ([Section 1 Evidence](#1-problem-research-and-scope), [results.csv](evidence/experiment/results.csv)). Labtainers and NSF are now described as general or funding evidence only. | Partial: shown on one laptop with my own code. Still to do: ask students or a TA, run on a second operating system. |
| Tanvir Islam | Ask a few students or a TA about their experience. | Added as assumptions A3 and A4 with the check named ([Section 2](#2-requirements-and-system-specification)). | Deferred: not done yet. |
| Tanvir Islam | Define "comparable results" (for example catch-up within X seconds). | Requirement Q1 with five measurable conditions and a 90% target; thresholds explained from the experiment ([Section 2](#2-requirements-and-system-specification)). | Addressed as proposed targets; revise after more runs. |
| Tanvir Islam | Name the cut mechanism and its limits across operating systems. | Chose `docker network disconnect/connect`; limits and the Toxiproxy fallback stated ([Section 1](#1-problem-research-and-scope), approach 5 in [Section 3](#3-alternatives-and-selected-solution)). | Addressed; Windows and Linux still untested. |
| Tanvir Islam | Scope of a general YAML runner plus a working first lab is large; say what is minimum and which YAML fields are required. | Minimum and stretch lists, and required fields marked in the YAML sketch ([Section 1](#1-problem-research-and-scope)). | Addressed. |

### Revision history

| Revision date | Change to my design | Reason and evidence |
|---|---|---|
|  | First draft of Section 1; scope generalized from a single lab to a YAML-driven runner | Make the platform reusable for other labs; see Section 1 |
|  | Added Sections 2 and 3 (draft); added experiment evidence, cut mechanism, minimum scope and required YAML fields to Section 1 | Assignment 2 and Tanvir Islam's feedback; see the feedback table above |

| Open question | Why it matters | Next action |
|---|---|---|
| Which setup details (readiness, cut timing and length, versions, container resources, leftover data) must be controlled for comparable results? | Too little control leaves results different; too much makes the tool complicated. | Q1 now defines comparable; vary one detail at a time (cut moment already shown to matter; test resources and versions next). |
| Do real students see these differences? | My evidence is from my own model on one laptop. | Ask two or three students or a TA before Assignment 3. |
| Does `docker network disconnect` behave the same on Windows and Linux? | It decides whether approach 5 works for every student. | Run the experiment folder on a second operating system. |

**Assistance and reuse:** Attribute sources, code, data, diagrams, and assistance under course policy.

### References

1. Irvine, C. E., Thompson, M. F., McCarrin, M., Khosalim, J. [Labtainers: A Docker-based Framework for Cybersecurity Labs](https://usenix.org/conference/ase17/workshop-program/presentation/irvine). USENIX ASE Workshop, 2017. Supports: environment differences and infrastructure needs make lab exercises hard to share; Docker gives a consistent environment.
2. Docker Docs. [Control startup and shutdown order in Compose](https://docs.docker.com/compose/how-tos/startup-order/). Supports: Compose waits for running, not ready, unless a health check is added.
3. Docker Docs. [docker compose down](https://docs.docker.com/reference/cli/docker/compose/down/). Supports: named volumes survive unless `-v` is given.
4. National Science Foundation. [CyberTraining: Training-based Workforce Development for Advanced Cyberinfrastructure](https://www.nsf.gov/funding/opportunities/training-based-workforce-development-advanced). Supports: funding exists for training materials in advanced computing (does not mention containers or failure labs).
5. Shopify. [Toxiproxy](https://github.com/Shopify/toxiproxy). Supports: a TCP proxy that can cut or delay connections; requires pointing the app at the proxy.
6. Alexei-led. [Pumba](https://github.com/alexei-led/pumba). Supports: Docker chaos tool for stopping containers and adding network faults; documented as Linux-only.

### Supporting media and evidence

- [Workflow figure](assets/workflow.svg): current versus proposed lab workflow (Figure 1).
- [node.py](evidence/experiment/node.py): small replicated log used as the test lab (my own code).
- [run_trials.py](evidence/experiment/run_trials.py): script that ran the 12 trials with `docker network disconnect/connect`.
- [results.csv](evidence/experiment/results.csv) and [run.log](evidence/experiment/run.log): raw output of the 12 runs.

### Final document check

- [ ] Terms and examples make the project understandable to a beginner.
- [ ] All twelve sections contain project-specific content.
- [ ] Requirements connect to design and tests.
- [ ] Architecture, components, data, and algorithms agree.
- [ ] Targets and plans are separate from observations.
- [ ] Tables, images, pseudocode, references, and evidence links render correctly.
- [ ] Images have alternative text, captions, and readable labels.
- [ ] Run instructions and evidence support reproduction.
- [ ] I am prepared to present my work and orally review the same selected group mate.
- [ ] Remaining work and maintenance needs are explicit.
- [ ] Instructional placeholders are removed from the final submission.
