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

Assignment 3 selects approach 5, the YAML-driven runner, and records two decisions: reference a hand-written Compose file from the lab file, and cut with `docker network disconnect`. Section 4 adds the architecture (Figure 2), Section 5 the component table and the contract for the critical operation `run_lab`, and Section 9 the minimal path and a feasibility experiment. In six runs, `compose up --wait` always started the replicas after a healthy primary, the cut isolated only replica1 and was restored within 0.2 s, and `down -v` left nothing behind, while plain `down` kept old data. No new feedback arrived for Assignment 2; Tanvir Islam's earlier points stay recorded in Section 12, with the student/TA check and the Windows/Linux test still open. Next: Assignment 4 data and algorithms.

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

The measurements are values saved during the cut, values the replica missed, catch-up time, and whether all nodes finally agreed. A sketch of the lab file (the format as revised in Assignment 3: images and health checks now live in the Compose file, see Decision 1). Fields marked `# required` must be present; the others have defaults:

```yaml
lab: replicated-kv                 # required: lab name, used in the results file
compose: compose.yaml              # required: Compose file with images and health checks
services:                          # required: services the runner measures or cuts
  primary:  {role: primary}
  replica1: {role: replica}
  replica2: {role: replica}
workload:                          # required fields: the four paths and names below
  {write_service: primary, write_path: /put, state_path: /, state_field: applied,
   writes_per_second: 5, total_seconds: 30}    # last two optional, defaults shown
failure:                           # required
  type: network_cut                # required: only network_cut in the minimum
  target: replica1                 # required: service isolated from the lab network
  start_after_seconds: 10          # required: seconds after the workload starts
  duration_seconds: 10             # required
measure: [writes_during_cut, missing_on_replica, catch_up_seconds, final_agreement]  # required
cleanup: {remove_volumes: true}    # optional, default true
```

**Semester II scope:** Make the YAML format general enough for other labs and failures, support more nodes and workloads, add repeated trials to find which setup details (readiness, cut timing, versions, container resources, leftover data) must be controlled, and add instructor-friendly output for comparing runs.

**Exclusions:** This semester: one lab (the replicated database), one failure type (network cut), student laptops with Docker. Not included: other exercises or failures in the prototype, cloud setups, grading, and a user interface.

![Workflow of a student running the lab today versus with the proposed runner. Today: start services by hand, guess readiness, type the cut command, read logs, leftover data remains. Proposed: read YAML lab file, start services, wait for health checks, cut link on schedule, save results file, clean up.]](assets/workflow.svg)

Figure 1. Current manual workflow (top) and proposed runner workflow (bottom). The three manual steps that cause inconsistent results (guessing readiness, typing the cut, leftover data) become automatic steps driven by one YAML lab file.

## 2 Requirements and system specification

| ID | Required behavior and conditions | Acceptance check | Design and test reference |
|---|---|---|---|
| F1 | Given a valid YAML lab file, the runner starts every listed service and reports it ready only after its health check passes. No fault is injected before all services are ready. | Start the three-node lab with the replicas listed first; the log shows the primary healthy before any replica is started or the cut scheduled. | Section 5 Environment manager; Section 9 feasibility check; test T1 (Section 10, planned) |
| F2 | The runner cuts the connection between the primary and the target replica at `start_after_seconds` after the workload starts and restores it after `duration_seconds`. | Run with start 10 s and duration 10 s; the recorded cut start is 10 s (within the Q1 tolerance) and the recorded length is 10 s (within tolerance). | Section 5 Fault injector; Decision 2; Section 9 feasibility check |
| F3 | The runner writes one results file per run with: values saved during the cut, values missing on the cut-off replica at the end of the cut, catch-up time after reconnect, and whether all nodes finally agree. | The results file exists after the run and every field has a value, or an explicit "not measurable" with a reason (for example, a replica never started). | Section 5 Observer and Results writer; `run_lab` output |
| F4 | After a run, the runner removes the lab's containers, network and volumes, so the next run starts empty. | After two runs in a row, the second run's first read from every node returns no data from the first run, and no lab containers, networks or volumes remain. | Section 5 Environment manager (`down -v`); Section 9 feasibility check |
| F5 | The lab (services, failure, measurements, cleanup) is defined only in the YAML file; changing the failure duration or the target service needs no change to runner code. | Change `duration_seconds` from 10 to 5 in the file only; the recorded cut length is about 5 s. | Section 5 Lab loader; Decision 1; `check_lab.py` |
| C1 | After the cut is restored and the workload has stopped, every node that is running must end with the same stored values (no value lost, none applied twice or out of order). | Cut during the workload, reconnect, and compare all three nodes' contents; a violation would be a replica that skips a value written during the cut. | Section 5 Observer; test T2 (Section 10, planned) |
| Q1 | **Comparable results (proposed targets, unmeasured).** Two runs of the same lab file on different laptops are *comparable* if all of these hold: final agreement is the same (true) in both; the recorded cut length is within 10 ± 0.5 s; the cut starts within 1 s of its scheduled time; writes during the cut differ by at most 2; and catch-up time differs by at most 1 s when the cut starts at the same scheduled moment. | Run the lab 10 times on one laptop and 3 times on a second laptop with a different operating system; compute the spread of each quantity and report the share of run pairs that meet all five conditions. Target: at least 90% of pairs. | Sections 4 and 5 (timing by the runner); test plan in Section 10 (planned) |
| Q2 | One command runs the whole lab (start, wait, cut, record, clean up) on a student laptop in under 3 minutes for the 30 s workload (proposed). | Time the command from start to finished results file on a laptop with Docker installed. | Section 9 minimal path; measured only for startup (about 3.5 s) |

**Why these thresholds.** They are proposals, set from my 12-run experiment (Section 1): with a controlled start and the same cut moment, catch-up time varied by 0.3 s and values missing by 0 to 1, while changing the cut moment alone moved catch-up time by about 5 s. The tolerances in Q1 are therefore tight enough to detect an uncontrolled cut moment but loose enough to allow normal timing noise. They will be revised after more runs; until then they are not results.

**Inputs and outputs:**

- *Ordinary example.* Input: `lab.yaml` for the replicated database (start 10 s, duration 10 s, 5 writes per second for 30 s). Output: a results file such as `writes_during_cut: 49`, `missing_on_replica: 49`, `catch_up_seconds: 5.9`, `final_agreement: true`, plus the lab name, start and end times and tool versions (values are from my experiment, not from the final tool).
- *Unsuccessful example.* Input: the same file, but the replica service fails to become healthy within the readiness timeout. Output: no failure is injected; the run stops with the error "replica1 not ready after 60 s", the results file records `final_agreement: not measurable` with that reason, and cleanup still runs. A second unsuccessful input is a file missing a required field (for example `duration_seconds`); the runner rejects it before starting anything and names the missing field.

**Assumptions:** (A1) Students have Docker installed and can run it on macOS, Windows or Linux; check by running the setup on one laptop of each type (macOS checked, others not). (A2) `docker network disconnect/connect` behaves the same on the three systems; check with the Q1 cross-laptop runs. (A3) Instructors want one expected result per exercise; check by asking a TA or instructor (not yet done). (A4) Differences in setup change what students see; supported by my experiment on one machine, still to be checked with students (not yet done). (A5) Replicas do not need to talk to each other in this lab, so isolating one container from the network equals cutting the primary-to-replica link; true by construction in this lab (replicas only receive entries from the primary), and any lab that needs a per-link cut must use the Toxiproxy fallback.

**Constraints:** One student, about six weeks for the prototype, free tools only (Docker, Docker Compose, a scripting language), a normal laptop with 8 GB of memory, one lab and one failure type in the prototype, no cloud, no grading and no user interface.

## 3 Alternatives and selected solution

| Approach and source | Useful behavior | Limitation | Evidence or assumption |
|---|---|---|---|
| 1. Manual setup (simple baseline): student starts each container and types the cut command | Needs no extra tools; full control | Readiness guessed, cut moment depends on typing, leftovers stay; fails F1, F2, F4, Q1 | My experiment: varying the cut moment changed catch-up time 1.1 to 6.1 s; starting replicas first left none running |
| 2. Shared Docker Compose file ([Docker docs](https://docs.docker.com/compose/intro/compose-application-model/)) | Same services and settings for every student; one command to start | No readiness wait without health checks; named volumes survive `down`; no scheduled cut or results file | Docker documentation (startup order, `compose down`); my two-service test |
| 3. Compose plus Toxiproxy ([Toxiproxy](https://github.com/Shopify/toxiproxy)) | Cuts or delays a connection through an HTTP API; works on any operating system Docker runs on | Services must be pointed at the proxy, changing the lab; still no readiness, results or cleanup | Project documentation; not yet tried |
| 4. Compose plus Pumba ([Pumba](https://github.com/alexei-led/pumba)) | Stops containers, adds delay and loss | Documentation says it targets Linux, not Windows; no readiness, results or cleanup | Project documentation; not tried |
| 5. YAML-driven runner using Compose and `docker network disconnect` (candidate) | One file defines the lab; runner covers readiness, scheduled cut, results and cleanup (F1 to F5); no proxy or extra privileges | More code to build and test; cuts a whole container, not one link; timing accurate to about 0.3 s | My experiment used this cut mechanism on macOS; Windows and Linux untested |

**Choice and reason:** Approach 5, because it is the only one that can meet all of F1 to F5 and Q1 with free tools on any operating system Docker supports, and because the YAML file gives the reuse across labs that the platform needs. It carries more build effort than approaches 2 to 4, which is why the minimum scope is limited to one lab and one failure type. Approach 1 is kept as the baseline to compare against, and approach 3 as the fallback if a per-link cut is needed.

### Decision 1

**Context and requirement:** The runner needs to know how to start the services (images, health checks, start order) and what the failure and measurements are (F1, F5). The YAML lab file could hold all of it or only part.  
**Options:** (a) The lab file lists services with image and health check, and the runner generates a Compose file. (b) The lab file only points to a hand-written Compose file and describes the workload, failure and measurements.  
**Decision and reason:** Option (b). Compose already supports health checks, start order (`depends_on` with `service_healthy`) and `up --wait`, which the feasibility check showed gives a healthy primary before the replicas start (Section 9). Generating Compose files would mean rebuilding that, which does not fit the six-week minimum.  
**Consequences:** Less code and a lab author can use all Compose features. A lab is now two files (`lab.yaml` and `compose.yaml`), and the lab file cannot be fully checked without reading the Compose file (for example, that each service name exists). The earlier sketch's `image` and `health` fields moved out of `lab.yaml`.  
**Status and revisit condition:** Accepted. Reconsider if lab authors find two files confusing or if checking names across the two files causes frequent mistakes.

### Decision 2

**Context and requirement:** F2 needs a cut of one service at a scheduled time on macOS, Windows and Linux, with no change to the lab's services (Q1, constraints).  
**Options:** (a) `docker network disconnect` and `connect` on the target container. (b) Toxiproxy between services. (c) Pumba.  
**Decision and reason:** Option (a). In six runs the disconnect and connect calls took about 0.04 to 0.09 s each, the target lost contact with the primary while replica2 did not, and contact returned within 0.12 s of reconnecting (Section 9). It needs only the Docker command line, while Pumba is documented as Linux-only and Toxiproxy requires the services to be pointed at a proxy.  
**Consequences:** No extra software and no change to the lab, but the cut isolates a whole container rather than one pair of services, and I have measured only on macOS Docker Desktop. Only the `network_cut` failure type is supported in the minimum.  
**Status and revisit condition:** Accepted. Reconsider if a lab needs a cut between two specific services, added delay or packet loss (use Toxiproxy), or if the Windows or Linux test shows different behaviour.

## 4 Architectural design

![Architecture diagram. Inside a dashed box for the student laptop: lab files (lab.yaml and compose.yaml) are read by the Runner, which contains a lab loader and validator, environment manager, workload driver, fault injector, observer and results writer. The Runner calls Docker Engine and Compose to start, cut, restore and remove containers, writes values to the primary, reads state from the primary and replicas, and writes a results file. In the lab network, the primary replicates log entries to replica1 and replica2; replica1 is the one that is cut. The student starts the Runner; the lab author writes the lab files.](assets/architecture.svg)

Figure 2. Architecture of the lab platform. Numbers show the order of one run. Editable source: [architecture.mmd](assets/architecture.mmd) (Mermaid, same structure).

**Boundary and outside participants:** Everything runs on one student laptop. The boundary is the Runner program plus the lab's containers. Outside it are the student or instructor, who starts a run with one command and reads the results file, and the lab author, who writes `lab.yaml` and `compose.yaml`. Docker Engine and Compose are outside my code but inside the laptop.

**Main parts and messages:**

- *Runner* (I build): reads and validates the lab files (arrow 2), asks Docker to start the services and wait for health (3), writes values to the primary through its HTTP interface (4), reads each service's state (5), cuts and restores the target's network connection at the scheduled times (3), writes the results file (6), and removes everything at the end. It is the only part that decides timing.
- *Docker Engine and Compose* (reused): start containers in dependency order, run health checks, disconnect and connect a container to the lab network, and delete containers, network and volumes.
- *Lab containers* (lab-provided): in the first lab, a primary that stores an ordered log and pushes each entry to the replicas, retrying until acknowledged, and two replicas that apply entries in order. Replicas do not talk to each other.
- *Lab files and results file*: plain files. Lab files are read-only inputs; the results file is the one record of a run.

**Where parts run:** The Runner runs directly on the laptop and talks to Docker through the `docker` command line. The three containers run inside Docker's virtual machine on macOS and Windows, or directly on the host on Linux. The Runner reaches the primary through a published port on localhost and reads replica state with `docker exec`, because a cut container cannot publish a port. The only dependencies are Docker with Compose, Python, and one Python library (PyYAML) for reading the lab file.

**What I build reuse or simulate:** *Build:* the Runner and its six parts, and the first lab's `lab.yaml`. *Reuse:* Docker, Compose (health checks, `up --wait`, `down -v`), `docker network disconnect/connect`, PyYAML. *Simulate:* the key-value service is a small program I wrote ([node.py](evidence/experiment/node.py)) to stand in for a student's database; it is lab content, not part of the platform.

## 5 Component design and interfaces

| Component | Responsibility | Input | Output or state change |
|---|---|---|---|
| Lab loader and validator | Read `lab.yaml`, check required fields, supported failure type, and that the failure target is a listed service | Path to `lab.yaml` | A validated lab description, or an error naming the first problem; no containers touched |
| Environment manager | Remove leftovers, start the lab with `compose up --wait`, remove everything at the end | Validated lab | Running healthy services; later no containers, network or volumes left |
| Workload driver | Send values to the write service at the set rate for the set time | Workload settings | Values stored on the primary; a list of acknowledged writes with times |
| Fault injector | Disconnect the target at `start_after_seconds`, reconnect after `duration_seconds`, record actual times | Failure settings | Target cut from the lab network, then restored; recorded cut start and end |
| Observer | Read each service's state (how many values applied) before, during and after the cut | Service names, state path and field | Samples of applied count per service; catch-up and agreement values |
| Results writer | Write one results file with the measures requested in `lab.yaml` plus run details | Samples, write list, cut times | `results/<lab>-<time>.json` |

**Critical operation:** `run_lab`. It performs one complete run of a lab (start, wait, workload, cut, restore, measure, clean up) and produces the results file. It satisfies F1 to F4 and, through the timing it records, Q1.

**Input:** One command: `runner run <path-to-lab.yaml> [--results-dir DIR]`. Caller: a student or instructor at a terminal; no identity or login. `path` is a readable YAML file. Required fields are those marked in the Section 1 sketch: `lab` (text), `compose` (path to a Compose file, relative to the lab file), `services` (names with `role`), `workload.write_service`, `write_path`, `state_path` and `state_field` (text), `failure.type` (only `network_cut`), `failure.target` (a name from `services`), `start_after_seconds` and `duration_seconds` (numbers, at least 1 and 0 respectively... see note), and `measure` (a list of known measure names). Optional: `writes_per_second` (default 5), `total_seconds` (default 30), `cleanup.remove_volumes` (default true). Example: the `lab.yaml` in Section 1, run as `runner run labs/replicated-kv/lab.yaml`.

*Note on ranges:* `duration_seconds` must be at least 1, and `start_after_seconds + duration_seconds` must be shorter than `total_seconds` so the cut ends before the workload does; the loader rejects other values. Exact ranges are fixed in Assignment 4.

**Output:** Exit code and a results file. Exit code 0 means the run finished and the file has every requested measure. The file (JSON) contains: `lab`, `run_started` and `run_finished` (times), `status` (`ok` or an error name), `cut_start_s` and `cut_end_s` (actual seconds after workload start), `writes_total`, `writes_during_cut`, `missing_on_replica` (target's missing values at the end of the cut), `catch_up_seconds` (time from reconnect until the target holds every value), `final_agreement` (true or false), `final_applied` (count per service), and `tool_versions` (Docker, Compose, runner). Example (values from my experiment, not from the final tool): `writes_during_cut: 49, missing_on_replica: 49, catch_up_seconds: 5.9, final_agreement: true`. A measure that could not be taken is `null` with a reason in `notes`.

**Errors:**

| Condition | Exit code | What the caller sees | Caller action |
|---|---|---|---|
| Lab file missing, unreadable, missing a required field, or unsupported value | 2 | Message naming the file and field; nothing started | Fix the file and rerun |
| A service not healthy within the readiness timeout (default 60 s) | 3 | "`replica1` not healthy after 60 s"; no failure injected; results file with `status: not_ready` and measures `null`; cleanup runs | Read the service's logs, fix the lab, rerun |
| Docker not installed or not running | 4 | Message naming the missing command or daemon; nothing started | Start Docker, rerun |
| Cut or restore command fails | 5 | Results file with `status: fault_error`; the runner tries to reconnect the target, then cleans up | Rerun; if it repeats, report the Docker version |
| Another run in progress (lock file present) | 6 | Message naming the lock file; nothing started | Wait, or remove a stale lock |

**Repeated or overlapping calls:** Each run starts by removing leftovers of the same lab (`compose down -v`), so running the command twice in a row gives two independent runs on an empty start (F4). Each run writes a new timestamped results file and never edits an earlier one. Two runs at the same time are not supported: a lock file makes the second one exit with code 6, because both would share container names and the published port. If a run is interrupted (Ctrl-C), the runner catches the signal, reconnects the target, and cleans up before exiting; what survives an abrupt kill is left to Assignment 4's failure analysis.

**Details still being worked out (Assignment 4):** exact ranges of numeric fields, the exact definition of `catch_up_seconds` when writes continue after reconnect (in my experiment, writes continued for several seconds after reconnect, which inflated catch-up time for early cuts), and the format of the results file.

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

**Minimal path:** One command, `runner run labs/replicated-kv/lab.yaml`, that (1) validates the lab file, (2) starts the three containers with `compose up --wait`, (3) writes 5 values per second for 30 s, (4) cuts replica1 at 10 s for 10 s, (5) reads the applied counts, (6) writes the results file, and (7) runs `compose down -v`. This is the ordinary example in Section 2 and exercises F1 to F5.

**Feasibility experiment:**

- *Question:* Can Compose and `docker network disconnect` deliver the three things the design depends on: replicas started only after a healthy primary (F1), a cut that isolates only the target and is restored promptly (F2), and cleanup that leaves nothing behind while a plain `down` would keep old data (F4)? Also, can the lab file be read and checked with one small library?
- *Procedure:* [feasibility.py](evidence/feasibility/feasibility.py) runs six times against [compose.yaml](evidence/feasibility/compose.yaml) (primary with a health check and a named volume; two replicas with `depends_on: service_healthy`). Each run: `compose up -d --wait` and time it; compare container start times; write a marker file into the primary's volume; test whether each replica can reach the primary; disconnect replica1 and test again; reconnect and time how long until it can reach the primary; `compose down` and check the marker survives after a new `up`; `compose down -v` and count leftover containers, networks and volumes. Separately, [check_lab.py](evidence/feasibility/check_lab.py) loads [lab.yaml](evidence/feasibility/lab.yaml) with PyYAML and checks required fields, with a file missing `duration_seconds` and one naming an unknown target as bad inputs.
- *Evidence:* [results.csv](evidence/feasibility/results.csv). Same machine as before (macOS, Docker Desktop 29.2.1, Compose 5.0.2).

| Check (6 runs) | Result |
|---|---|
| Replicas started after the primary became healthy | 6 of 6 |
| `up --wait` time until all healthy | 3.4 to 3.6 s |
| Before the cut: replica1 and replica2 reach primary | 6 of 6 both |
| During the cut: replica1 reaches primary / replica2 reaches primary | 0 of 6 / 6 of 6 |
| Time of the disconnect and connect calls | 0.07 to 0.09 s and 0.04 to 0.06 s |
| Time from reconnect until replica1 reaches the primary again | 0.09 to 0.12 s |
| Marker in the named volume survives a plain `down` | 6 of 6 (old data persists) |
| Containers, networks and volumes left after `down -v` | 0, 0, 0 in 6 of 6 |
| `check_lab.py` on the valid file, on a file missing a field, on an unknown target | accepts; names the missing field; names the bad target |

- *Finding:* All three mechanisms work as the design assumes on this machine, and the earlier naive-start failure (replicas never starting) did not occur once `depends_on: service_healthy` was used. A plain `down` keeps old data, so the runner must use `down -v`, as Section 2 F4 expects.
- *Design consequence:* Keep approach 5 and Decisions 1 and 2. The runner will use `compose up --wait` rather than its own polling for readiness, and will always clean with `down -v`. The experiment does not show that the numbers match on Windows or Linux (A2), that the runner measures catch-up time well when writes continue after reconnect (an open definition problem, Section 5), or that a Python runner is the right tool for students without Python; those stay open.

**Current implementation:** *Implemented:* feasibility scripts and the experiment code (evidence folders); a lab-file checker (`check_lab.py`, covers the loader's required-field check only). *Reused:* Docker, Compose, PyYAML. *Simulated:* the key-value lab service ([node.py](evidence/experiment/node.py)). *Not started:* the Runner program itself (workload driver, fault injector, observer, results writer as parts of one tool). *Deferred:* second failure type, repeated trials, second lab, other operating systems.

**Run instructions and CI:** None yet for the Runner. The feasibility check runs with `python3 evidence/feasibility/feasibility.py 6` (needs Docker); the lab-file check runs with `python3 evidence/feasibility/check_lab.py evidence/feasibility/lab.yaml` after `pip install pyyaml`. A README and a recorded check are planned for Assignment 5.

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

No new feedback was received for Assignment 2. The rows below are the earlier feedback and its current status.

| Feedback source and date | Feedback or issue | Response and revised section | Status and remaining action |
|---|---|---|---|
| Tanvir Islam, on Assignment 1 | Central claim (setup differences change results) is not supported; Labtainers is about security labs and NSF shows only funding; own test showed only that Compose does not wait for readiness. | Ran the lab 12 times varying start order and cut moment; results in a table with limits ([Section 1 Evidence](#1-problem-research-and-scope), [results.csv](evidence/experiment/results.csv)). Labtainers and NSF are now described as general or funding evidence only. | Partial: shown on one laptop with my own code; Assignment 3 repeated the platform checks (Section 9) but not on a second system. Still to do: ask students or a TA, run on a second operating system. |
| Tanvir Islam | Ask a few students or a TA about their experience. | Added as assumptions A3 and A4 with the check named ([Section 2](#2-requirements-and-system-specification)). | Deferred: still not done; carried to Assignment 4. |
| Tanvir Islam | Define "comparable results" (for example catch-up within X seconds). | Requirement Q1 with five measurable conditions and a 90% target; thresholds explained from the experiment ([Section 2](#2-requirements-and-system-specification)). | Addressed as proposed targets; revise after more runs. Section 5 now flags that `catch_up_seconds` needs a sharper definition. |
| Tanvir Islam | Name the cut mechanism and its limits across operating systems. | Chose `docker network disconnect/connect`; limits and the Toxiproxy fallback stated ([Section 1](#1-problem-research-and-scope), approach 5 in [Section 3](#3-alternatives-and-selected-solution)). | Addressed; the selection is now Decision 2 and Section 9 gives timing evidence on macOS. Windows and Linux still untested. |
| Tanvir Islam | Scope of a general YAML runner plus a working first lab is large; say what is minimum and which YAML fields are required. | Minimum and stretch lists, and required fields marked in the YAML sketch ([Section 1](#1-problem-research-and-scope)). | Addressed; required fields now follow Decision 1 (images and health checks moved to the Compose file). |

### Revision history

| Revision date | Change to my design | Reason and evidence |
|---|---|---|
|  | First draft of Section 1; scope generalized from a single lab to a YAML-driven runner | Make the platform reusable for other labs; see Section 1 |
|  | Added Sections 2 and 3 (draft); added experiment evidence, cut mechanism, minimum scope and required YAML fields to Section 1 | Assignment 2 and Tanvir Islam's feedback; see the feedback table above |
|  | Selected approach 5 with two decision records (Section 3); added architecture (Section 4, Figure 2), component table and `run_lab` contract (Section 5), minimal path and feasibility experiment (Section 9); linked requirements to design; moved image and health fields from `lab.yaml` to the Compose file | Assignment 3; feasibility results in [results.csv](evidence/feasibility/results.csv) |

| Open question | Why it matters | Next action |
|---|---|---|
| Which setup details (readiness, cut timing and length, versions, container resources, leftover data) must be controlled for comparable results? | Too little control leaves results different; too much makes the tool complicated. | Q1 now defines comparable; vary one detail at a time (cut moment already shown to matter; test resources and versions next). |
| Do real students see these differences? | My evidence is from my own model on one laptop. | Ask two or three students or a TA before Assignment 3. |
| Does `docker network disconnect` behave the same on Windows and Linux? | It decides whether approach 5 works for every student. | Run `feasibility.py` on a second operating system. |
| How should `catch_up_seconds` be defined when writes continue after reconnect? | My experiment's catch-up time depended on how many writes were still arriving, not only on the cut. | Define it in Assignment 4 (for example, time until the target holds every value written before the reconnect). |
| Is a Python runner with PyYAML acceptable for students? | Q2 and the Docker-only assumption A1 may not cover installing Python. | Check the cost of installing Python and PyYAML on a fresh laptop, or ship the runner in a container. |

**Assistance and reuse:** Attribute sources, code, data, diagrams, and assistance under course policy.

### References

1. Irvine, C. E., Thompson, M. F., McCarrin, M., Khosalim, J. [Labtainers: A Docker-based Framework for Cybersecurity Labs](https://usenix.org/conference/ase17/workshop-program/presentation/irvine). USENIX ASE Workshop, 2017. Supports: environment differences and infrastructure needs make lab exercises hard to share; Docker gives a consistent environment.
2. Docker Docs. [Control startup and shutdown order in Compose](https://docs.docker.com/compose/how-tos/startup-order/). Supports: Compose waits for running, not ready, unless a health check is added.
3. Docker Docs. [docker compose down](https://docs.docker.com/reference/cli/docker/compose/down/). Supports: named volumes survive unless `-v` is given.
4. National Science Foundation. [CyberTraining: Training-based Workforce Development for Advanced Cyberinfrastructure](https://www.nsf.gov/funding/opportunities/training-based-workforce-development-advanced). Supports: funding exists for training materials in advanced computing (does not mention containers or failure labs).
5. Shopify. [Toxiproxy](https://github.com/Shopify/toxiproxy). Supports: a TCP proxy that can cut or delay connections; requires pointing the app at the proxy.
6. Alexei-led. [Pumba](https://github.com/alexei-led/pumba). Supports: Docker chaos tool for stopping containers and adding network faults; documented as Linux-only.
7. Docker Docs. [docker network disconnect](https://docs.docker.com/reference/cli/docker/network/disconnect/) and [docker network connect](https://docs.docker.com/reference/cli/docker/network/connect/). Supports: removing and adding a container's connection to a network (Decision 2); behaviour confirmed by my experiment.
8. Docker Docs. [docker compose up](https://docs.docker.com/reference/cli/docker/compose/up/) and [Compose startup order](https://docs.docker.com/compose/how-tos/startup-order/). Supports: `--wait` and `depends_on` with `service_healthy` (Decision 1); behaviour confirmed by the feasibility experiment.

### Supporting media and evidence

- [Workflow figure](assets/workflow.svg): current versus proposed lab workflow (Figure 1).
- [node.py](evidence/experiment/node.py): small replicated log used as the test lab (my own code).
- [run_trials.py](evidence/experiment/run_trials.py): script that ran the 12 trials with `docker network disconnect/connect`.
- [Architecture figure](assets/architecture.svg) and [editable Mermaid source](assets/architecture.mmd): Figure 2.
- [compose.yaml](evidence/feasibility/compose.yaml), [lab.yaml](evidence/feasibility/lab.yaml), [feasibility.py](evidence/feasibility/feasibility.py), [check_lab.py](evidence/feasibility/check_lab.py), [results.csv](evidence/feasibility/results.csv): Assignment 3 feasibility experiment (Section 9).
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
