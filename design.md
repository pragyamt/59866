# Your Project Design

**Author:** Pragyam Tiwari
**Course:** CSC 59866  
**Selected project and option:** Reproducible distributed systems lab platform 
**Current assignment:** 4  
**Submission deadline:** Nov 20<br>
**Presentation:** Nov 23<br>
**Last updated:** Nov 20
**Document status:** Proposed

## Progress note

Assignment 4 defines the data (Section 6: seven records with fields, ownership and rules), the pseudocode and normal, interrupted and overlapping sequences of `run_lab` (Section 7), four adverse scenarios and three misuse cases (Section 8), and seven planned tests with expected results written before running (Section 10), plus the implementation path and risks (Sections 9 and 11). I found and corrected an error in my own Assignment 2 experiment: catch-up time had been timed after the writer stopped, so the reported fivefold effect of the cut moment was a measurement artifact; corrected catch-up is 0.1 to 0.4 s, and only the start-order result stands (Section 1). `catch_up_seconds` is now defined and Q1 revised. Selected adverse case: runner killed during the cut. Open: no student check, no second operating system, and no runner built yet.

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

*My experiment (revised for Assignment 2, corrected in Assignment 4).* I wrote a small three-node replicated log ([node.py](evidence/experiment/node.py)) and ran it 12 times with [run_trials.py](evidence/experiment/run_trials.py) on one machine (macOS, Docker Desktop 29.2.1). Each run wrote about 5 values per second for 20 s and cut the primary-to-replica1 link for 10 s. Raw rows: [results.csv](evidence/experiment/results.csv) and [run.log](evidence/experiment/run.log). Catch-up has two definitions in the corrected script: time until replica1 holds the count the primary had at reconnect, and time until it equals the primary's current count.

| Condition (4 runs each) | Cut start | Final agreement | Catch-up to the count held at reconnect | Catch-up to equal the current primary | Missing on replica1 at end of cut |
|---|---|---|---|---|---|
| Primary ready first, cut at the scheduled moment | 4 s | 4 of 4 | 0.1 to 0.4 s | 0.9 s in all four | 50 |
| Primary ready first, cut started at a varying moment (4.7 to 8.8 s, as a student typing it would) | 4.7 to 8.8 s | 4 of 4 | 0.2 to 0.4 s | 0.2 to 1.2 s | 49 to 50 |
| Replicas started before the primary, no readiness wait | 4 s | 0 of 4 | never (both replicas had exited) | never | not measurable |

What this shows: (1) Start order alone decided whether any replica existed at all (0 of 4 agreed versus 8 of 8), the difference that the scenario above describes. (2) The cut itself was timed well: 10.2 to 10.3 s for a requested 10 s. (3) With a controlled start the numbers were close across all eight runs (writes during the cut 49 to 50; catch-up to the reconnect-time count spread 0.3 s). **Correction.** In Assignment 2 I reported catch-up times of 1.1 to 6.1 s and concluded that moving only the cut moment changed catch-up by a factor of five. That was an error in my script: it waited for the 20 s writer to finish before timing catch-up, so the number mostly measured the time until the workload ended. Timed while writing continues, catch-up is 0.1 to 0.4 s whatever the cut moment (8 runs, one laptop), so this experiment no longer supports "cut timing changes the result"; only the start-order result stands. The earlier files are kept for transparency as [results_assignment2_original.csv](evidence/experiment/results_assignment2_original.csv), [run_trials_assignment2_original.py](evidence/experiment/run_trials_assignment2_original.py) and [run_assignment2_original.log](evidence/experiment/run_assignment2_original.log). Limits: the node program is my own simplified model, not student code; replicas that exit when the primary is not yet reachable is my assumption about a naive implementation; all runs were on one laptop; no students were involved. Planned and not yet done: ask two or three students or a TA what differences they saw in distributed systems labs, test whether other setup details (versions, container resources, leftover data) change results, and rerun on a second operating system. The remaining unchecked assumptions are listed in Section 2.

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
timeouts: {ready_seconds: 60, catch_up_seconds: 30}   # optional, defaults shown
```

**Semester II scope:** Make the YAML format general enough for other labs and failures, support more nodes and workloads, add repeated trials to find which setup details (readiness, cut timing, versions, container resources, leftover data) must be controlled, and add instructor-friendly output for comparing runs.

**Exclusions:** This semester: one lab (the replicated database), one failure type (network cut), student laptops with Docker. Not included: other exercises or failures in the prototype, cloud setups, grading, and a user interface.

![Workflow of a student running the lab today versus with the proposed runner. Today: start services by hand, guess readiness, type the cut command, read logs, leftover data remains. Proposed: read YAML lab file, start services, wait for health checks, cut link on schedule, save results file, clean up.]](assets/workflow.svg)

Figure 1. Current manual workflow (top) and proposed runner workflow (bottom). The three manual steps that cause inconsistent results (guessing readiness, typing the cut, leftover data) become automatic steps driven by one YAML lab file.

## 2 Requirements and system specification

| ID | Required behavior and conditions | Acceptance check | Design and test reference |
|---|---|---|---|
| F1 | Given a valid YAML lab file, the runner starts every listed service and reports it ready only after its health check passes. No fault is injected before all services are ready. | Start the three-node lab with the replicas listed first; the log shows the primary healthy before any replica is started or the cut scheduled. | Section 5 Environment manager; Section 7 `run_lab` steps `up --wait`; Section 9 feasibility check; tests T1, T4 (Section 10, planned) |
| F2 | The runner cuts the connection between the primary and the target replica at `start_after_seconds` after the workload starts and restores it after `duration_seconds`. | Run with start 10 s and duration 10 s; the recorded cut start is 10 s (within the Q1 tolerance) and the recorded length is 10 s (within tolerance). | Section 5 Fault injector; Decision 2; Section 7 cut steps; Section 9 feasibility check; tests T1, T2 (planned) |
| F3 | The runner writes one results file per run with: values saved during the cut, values missing on the cut-off replica at the end of the cut, catch-up time after reconnect, and whether all nodes finally agree. | The results file exists after the run and every field has a value, or an explicit "not measurable" with a reason (for example, a replica never started). | Section 5 Observer and Results writer; Section 6 ResultFile; Section 7; tests T1, T4, T5, T6 (planned) |
| F4 | After a run, the runner removes the lab's containers, network and volumes, so the next run starts empty. | After two runs in a row, the second run's first read from every node returns no data from the first run, and no lab containers, networks or volumes remain. | Section 5 Environment manager (`down -v`); Section 7 interrupted sequence; Section 9 feasibility check; tests T1, T3 (planned) |
| F5 | The lab (services, failure, measurements, cleanup) is defined only in the YAML file; changing the failure duration or the target service needs no change to runner code. | Change `duration_seconds` from 10 to 5 in the file only; the recorded cut length is about 5 s. | Section 5 Lab loader; Section 6 LabSpec; Decision 1; `check_lab.py`; tests T1, T7 (planned) |
| C1 | After the cut is restored and the workload has stopped, every node that is running must end with the same stored values (no value lost, none applied twice or out of order). | Cut during the workload, reconnect, and compare all three nodes' contents; a violation would be a replica that skips a value written during the cut. | Section 5 Observer; Section 6 NodeState rule; Section 7 overlap (2); test T2 (planned) |
| Q1 | **Comparable results (proposed targets, unmeasured).** Two runs of the same lab file on different laptops are *comparable* if all of these hold: final agreement is the same (true) in both; the recorded cut length is within 10 ± 0.5 s; the cut starts within 1 s of its scheduled time; writes during the cut differ by at most 2; and catch-up time (`catch_up_seconds`, defined in Section 5) differs by at most 1 s. | Run the lab 10 times on one laptop and 3 times on a second laptop with a different operating system; compute the spread of each quantity and report the share of run pairs that meet all five conditions. Target: at least 90% of pairs. | Sections 4 to 7 (one monotonic clock, fixed workload schedule); tests T1 and T2 and the baseline in Section 10 (planned) |
| Q2 | One command runs the whole lab (start, wait, cut, record, clean up) on a student laptop in under 3 minutes for the 30 s workload (proposed). | Time the command from start to finished results file on a laptop with Docker installed. | Section 7 resource estimate; Section 9 minimal path; test T1; measured only for startup (about 3.5 s) |

**Why these thresholds.** They are proposals, set from my 12-run experiment as corrected in Assignment 4 (Section 1). In the eight runs with a controlled start the cut length was 10.2 to 10.3 s, writes during the cut 49 to 50, values missing 49 to 50, catch-up to the reconnect-time count 0.1 to 0.4 s, and time to equal the current primary 0.2 to 1.2 s. The Q1 tolerances (cut length 0.5 s, writes 2, catch-up 1 s) are several times the spread seen on one laptop, to leave room for a second laptop and a second operating system, which I have not tested; they may be too loose to detect real setup differences. They will be revised after the cross-system runs; until then they are not results.

**Inputs and outputs:**

- *Ordinary example.* Input: `lab.yaml` for the replicated database (start 10 s, duration 10 s, 5 writes per second for 30 s). Output: a results file such as `writes_during_cut: 49`, `missing_on_replica: 49`, `catch_up_seconds: 0.4`, `final_agreement: true`, plus the lab name, start and end times and tool versions (values are from my experiment, not from the final tool).
- *Unsuccessful example.* Input: the same file, but the replica service fails to become healthy within the readiness timeout. Output: no failure is injected; the run stops with the error "replica1 not ready after 60 s", the results file records `final_agreement: not measurable` with that reason, and cleanup still runs. A second unsuccessful input is a file missing a required field (for example `duration_seconds`); the runner rejects it before starting anything and names the missing field.

**Assumptions:** (A1) Students have Docker installed and can run it on macOS, Windows or Linux; check by running the setup on one laptop of each type (macOS checked, others not). (A2) `docker network disconnect/connect` behaves the same on the three systems; check with the Q1 cross-laptop runs. (A3) Instructors want one expected result per exercise; check by asking a TA or instructor (not yet done). (A4) Differences in setup change what students see; supported only for start order by my experiment on one machine (the cut-moment effect I reported in Assignment 2 was a measurement error, Section 1), still to be checked with students (not yet done). (A5) Replicas do not need to talk to each other in this lab, so isolating one container from the network equals cutting the primary-to-replica link; true by construction in this lab (replicas only receive entries from the primary), and any lab that needs a per-link cut must use the Toxiproxy fallback.

**Constraints:** One student, about six weeks for the prototype, free tools only (Docker, Docker Compose, a scripting language), a normal laptop with 8 GB of memory, one lab and one failure type in the prototype, no cloud, no grading and no user interface.

## 3 Alternatives and selected solution

| Approach and source | Useful behavior | Limitation | Evidence or assumption |
|---|---|---|---|
| 1. Manual setup (simple baseline): student starts each container and types the cut command | Needs no extra tools; full control | Readiness guessed, cut moment depends on typing, leftovers stay; fails F1, F2, F4, Q1 | My experiment (Section 1): starting replicas before the primary left no replica running in 4 of 4 runs; the cut-moment effect reported in Assignment 2 was withdrawn |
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

**Input:** One command: `runner run <path-to-lab.yaml> [--results-dir DIR]`. Caller: a student or instructor at a terminal; no identity or login. `path` is a readable YAML file. Required fields are those marked in the Section 1 sketch: `lab` (text), `compose` (path to a Compose file, relative to the lab file), `services` (names with `role`), `workload.write_service`, `write_path`, `state_path` and `state_field` (text), `failure.type` (only `network_cut`), `failure.target` (a name from `services`), `start_after_seconds` and `duration_seconds` (numbers, ranges in the table below), and `measure` (a list of known measure names). Optional: `writes_per_second` (default 5), `total_seconds` (default 30), `cleanup.remove_volumes` (default true). Example: the `lab.yaml` in Section 1, run as `runner run labs/replicated-kv/lab.yaml`.

*Allowed values (fixed in Assignment 4; the loader rejects anything else with exit 2).*

| Field | Type | Allowed | Default |
|---|---|---|---|
| `lab`, service names | text | 1 to 32 characters from `a-z 0-9 _ -` | none |
| `compose` | path | relative to the lab file, inside the lab folder | none |
| `services.<name>.role` | text | `primary` (exactly one) or `replica` | none |
| `failure.type` | text | `network_cut` | none |
| `failure.target` | text | a service with role `replica` | none |
| `failure.start_after_seconds` | number | 1 to 3600 | none |
| `failure.duration_seconds` | number | 1 to 600 | none |
| `workload.writes_per_second` | integer | 1 to 50 | 5 |
| `workload.total_seconds` | integer | 5 to 3600, and at least `start_after_seconds + duration_seconds + 5` so the cut ends before the workload and catch-up can be seen | 30 |
| `measure` | list | any of `writes_during_cut`, `missing_on_replica`, `catch_up_seconds`, `final_agreement` | none |
| `timeouts.ready_seconds`, `timeouts.catch_up_seconds` | integer | 1 to 600 | 60, 30 |
| `cleanup.remove_volumes` | true or false | | true |

**Output:** Exit code and a results file. Exit code 0 means the run finished and the file has every requested measure. The file (JSON) contains: `lab`, `run_started` and `run_finished` (times), `status` (`ok` or an error name), `cut_start_s` and `cut_end_s` (actual seconds after workload start), `writes_total`, `writes_during_cut`, `missing_on_replica` (target's missing values at the end of the cut), `catch_up_seconds` (time from reconnect until the target's applied count is at least the primary's count read just before reconnecting), `catch_up_to_current_seconds` (until it equals the primary's current count; informational), `writes_unconfirmed` (primary's final count minus acknowledged writes), `final_agreement` (true or false), `final_applied` (count per service), and `tool_versions` (Docker, Compose, runner). Example (values from my experiment, not from the final tool): `writes_during_cut: 49, missing_on_replica: 49, catch_up_seconds: 0.4, final_agreement: true`. A measure that could not be taken is `null` with a reason in `notes`. The full field list, types and rules are in Section 6.

**Errors:**

| Condition | Exit code | What the caller sees | Caller action |
|---|---|---|---|
| Lab file missing, unreadable, missing a required field, or unsupported value | 2 | Message naming the file and field; nothing started | Fix the file and rerun |
| A service not healthy within the readiness timeout (default 60 s) | 3 | "`replica1` not healthy after 60 s"; no failure injected; results file with `status: not_ready` and measures `null`; cleanup runs | Read the service's logs, fix the lab, rerun |
| Docker not installed or not running | 4 | Message naming the missing command or daemon; nothing started | Start Docker, rerun |
| Cut or restore command fails | 5 | Results file with `status: fault_error`; the runner tries to reconnect the target, then cleans up | Rerun; if it repeats, report the Docker version |
| Another run in progress (lock file present with a running pid), or a lab project that this runner does not own already exists | 6 | Message naming the lock file or the project; nothing started | Wait; a lock whose pid is not running is replaced automatically; for a project not owned, rename the lab |
| Results directory cannot be written | 7 | Results JSON printed to standard error; cleanup runs | Fix the folder and rerun |
| Interrupted (Ctrl-C, SIGTERM) | 130 | Results file with `status: interrupted`; target reconnected; everything removed | Rerun |
| Unexpected internal error | 1 | Message and `status: error` with the reason in `notes`; cleanup runs | Report with the tool versions in the results file |

**Repeated or overlapping calls:** Each run starts by removing leftovers of the same lab (`compose down -v`), so running the command twice in a row gives two independent runs on an empty start (F4). Each run writes a new timestamped results file and never edits an earlier one. Two runs at the same time are not supported: a lock file makes the second one exit with code 6, because both would share container names and the published port. If a run is interrupted (Ctrl-C), the runner catches the signal, reconnects the target, and cleans up before exiting; what survives an abrupt kill is left to Assignment 4's failure analysis.

**Resolved in Assignment 4:** The ranges are in the table above. `catch_up_seconds` is defined as the time from the connect command returning until the target's applied count is at least the primary's count read just before reconnecting; this fixes the target, so writes that continue after reconnect do not inflate it (the earlier measurement problem, Section 1). The results file format is in Section 6. The overlap and interruption behavior left open in Assignment 3 is in Sections 7 and 8.

## 6 Data structure design

The facts a run depends on are the lab description (what to do), the run's own progress (where it is), the writes and samples it observes, the cut it performs, the state inside the lab's containers, and the results file it leaves behind. Table rows are in the order they are created during one run. Example values follow the ordinary example in Section 2 and are illustrations of the format, not measurements.

| Record or structure | Fields and example values | Relationships and rules | Persistence |
|---|---|---|---|
| **LabSpec** (the lab file, written by the lab author) | `lab: replicated-kv`; `compose: compose.yaml`; `services: {primary: {role: primary}, replica1: {role: replica}, replica2: {role: replica}}`; `workload: {write_service: primary, write_path: /put, state_path: /, state_field: applied, writes_per_second: 5, total_seconds: 30}`; `failure: {type: network_cut, target: replica1, start_after_seconds: 10, duration_seconds: 10}`; `measure: [writes_during_cut, missing_on_replica, catch_up_seconds, final_agreement]`; `cleanup: {remove_volumes: true}`; `timeouts: {ready_seconds: 60, catch_up_seconds: 30}` | Every service name must exist in the Compose file. Exactly one service has role `primary`; `write_service` is that service; `failure.target` has role `replica` (cutting the primary is not supported, because the measures assume the primary stays reachable). Numeric ranges are in Section 5. Read once at the start and never modified by the runner. | A file in the lab folder; kept under version control by the lab author. Survives everything. |
| **Run** (the runner's progress) | `run_id: 20261220T154501Z-3f9a` (UTC start time plus 4 random hex digits); `project: lab-replicated-kv` (the Compose project name, forced to `lab-` plus the lab name); `phase: cut` (one of `validating, starting, workload, cut, restoring, measuring, cleaning, done`); `pid: 48211` | At most one active Run per `project`. `phase` only moves forward in the order listed; a Run in `cut` always has a recorded `cut.actual_start_s`. | In memory, mirrored by the lock file `.runner.lock` (JSON with `run_id`, `pid`, `project`, `started`) in the results directory. The lock is removed at exit; if it survives a crash it is *stale* when its `pid` is no longer running. |
| **WriteRecord** (one per value the workload sends) | `index: 57`; `sent_at_s: 11.40` (seconds after workload start, runner's monotonic clock); `outcome: acked`; `seq: 58` (the sequence number the primary returned) or `outcome: unknown` with `seq: null` | `seq` is assigned only by the primary: unique, starting at 1, no gaps. `index` is the runner's own counter and is not the same as `seq` (a write with an unknown outcome uses an index but may or may not have used a `seq`). The runner never resends a write (see Section 7). | In memory; only the totals survive in the results file. |
| **Sample** (one read of a service's applied count) | `t_s: 12.1`; `service: replica2`; `applied: 61` (or `null` if the read failed) | `applied` never decreases for one service; a decrease means a node lost data and is recorded as a violation of C1. | In memory; the samples that decide the measures are summarized in the results file. |
| **CutRecord** (one per run) | `scheduled_start_s: 10.0`; `actual_start_s: 10.06`; `primary_at_reconnect: 99` (primary's applied count read just before reconnecting); `target_at_reconnect: 50`; `actual_end_s: 20.31`; `reconnect_ok: true` | `actual_end_s > actual_start_s`; `primary_at_reconnect` is read *before* the connect command, so it is fixed and does not move as writes continue. `missing_on_replica = primary_at_reconnect - target_at_reconnect`. | In memory; copied into the results file. |
| **NodeState** (inside each lab container; lab content, not platform code) | Primary: ordered `log` of values, `applied = length(log)`, e.g. 99. Replica: `applied`, e.g. 50 | A replica accepts entry `seq` only if `seq == applied + 1`; a duplicate (`seq <= applied`) is acknowledged but ignored; a gap (`seq > applied + 1`) is refused. The primary resends from the replica's acknowledged `applied` until acknowledged. | Container memory; removed with the container (the sample lab has no volume; labs that do use a named volume, removed by `down -v`). |
| **ResultFile** (one per run) | See the example below | Written only at the end of a run (or in the `finally` step after a failure), under a new file name `<lab>-<run_id>.json`; never edits an earlier file. `status` is one of `ok, not_ready, fault_error, interrupted, error`. | A file in the results directory; survives until the user deletes it. |

Example results file (format illustration; the numbers are those of my earlier experiment, not output of the future tool):

```json
{
  "lab": "replicated-kv", "run_id": "20261220T154501Z-3f9a",
  "run_started": "2026-12-20T15:45:01Z", "run_finished": "2026-12-20T15:45:44Z",
  "status": "ok",
  "cut_scheduled_s": 10.0, "cut_start_s": 10.06, "cut_end_s": 20.31,
  "writes_total": 147, "writes_unconfirmed": 0, "writes_during_cut": 49,
  "missing_on_replica": 49,
  "catch_up_seconds": 0.4, "catch_up_to_current_seconds": 0.9,
  "final_applied": {"primary": 147, "replica1": 147, "replica2": 147},
  "final_agreement": true,
  "tool_versions": {"docker": "29.2.1", "compose": "5.0.2", "runner": "0.1"},
  "notes": []
}
```

**Ownership:** Each fact has one authoritative place. The *primary* owns the order and number of writes (`seq`, `applied`); the runner never invents a `seq`. The *lab author's file* owns what the run should do; the runner only reads it. The *runner* owns timing (cut start and end, catch-up) because it is the only part that decides when to act, and it uses one clock (`time.monotonic`) for all of them so that a change of the laptop's clock cannot reorder events. The *results file* is the only record of a run; `final_agreement` and `final_applied` are written from the same final reads, and `final_agreement` is computed from `final_applied` rather than stored separately, so they cannot disagree. `writes_total` is the count of writes the primary acknowledged to the runner; the primary's final `applied` is the authority for what was really stored, and the difference is reported as `writes_unconfirmed` (a write whose reply was lost).

**Invalid combinations:** Prevented before a run: a missing or unknown field, a target that is not a replica or not in the Compose file, `start_after_seconds + duration_seconds + 5 > total_seconds`, or a Compose file that the safety checks in Section 8 reject (loader, exit 2, nothing started). Detected after the run and before writing: `status: ok` with any requested measure `null` is rejected and the status is changed to `error` with the reason in `notes`; `actual_end_s <= actual_start_s` is an `error`; a `Sample` that decreases is recorded as `final_agreement: false` with a note. A stale lock is the only state that can describe a run that no longer exists, and it is detected by its dead `pid`.

**Retention and deletion:** Containers, network and volumes of a run are removed at the end of that run (`down -v`) and again at the start of the next, so nothing carries over (F4). Results files are kept until the user deletes them, because they are the student's evidence; they contain no names or accounts, only lab data and tool versions. With `cleanup.remove_volumes: false` (a lab author's choice) volumes are kept, the results file says so in `notes`, and F4 is then not satisfied for that lab by design. Deleting a results file loses only that run's record; nothing else depends on it.

## 7 Algorithm design and execution

The critical operation is `run_lab` (Section 5). Its correctness rule is C1: after the cut is restored and the workload has stopped, every running node ends with the same stored values, none lost, none applied twice or out of order. Two mechanisms protect it. Inside the lab, the replica's apply rule (accept `seq` only when it is `applied + 1`) and the primary's resend-until-acknowledged make the replicas converge. In the runner, a write is never resent, so it cannot be stored twice, and the runner reads the final counts only after the workload has stopped.

```text
ALGORITHM run_lab(lab_path, results_dir)
    lab <- load_and_validate(lab_path)               # any error: print field name, exit 2; nothing touched
    require docker and compose runnable              # otherwise exit 4
    refuse if project "lab-<lab>" has containers or volumes and no ownership marker   # misuse M2, exit 6
    take_lock(results_dir/.runner.lock)              # create-exclusive; if it exists and its pid is dead,
                                                     #   replace it; if its pid is alive, exit 6
    result <- new_result(status = "running", every requested measure = null)
    TRY
        compose down -v                              # clean start, F4
        compose up -d --wait --wait-timeout ready_seconds
        if that failed: result.status <- "not_ready"; result.notes += service and reason; GOTO FINALLY
                                                     # no failure is injected before every service is healthy, F1
        t0 <- monotonic()                            # workload start; all times below are relative to t0
        start workload thread:                       # runs until total_seconds
            for k = 0, 1, 2, ...:
                wait until t0 + k / writes_per_second            # fixed schedule, so delays do not accumulate
                POST value k to write_service (timeout 2 s)
                record WriteRecord(k, acked with seq, or unknown)   # NO retry: a retry could store the value twice
        wait until t0 + start_after_seconds
        cut.actual_start <- now - t0 ; docker network disconnect <net> <target>
                                                     # on error: result.status <- "fault_error"; GOTO FINALLY
        wait until cut.actual_start + duration_seconds
        cut.primary_at_reconnect <- applied(primary) # read BEFORE reconnecting: a fixed target for catch-up
        cut.target_at_reconnect  <- applied(target)  # read through docker exec, so it works while cut off
        docker network connect <net> <target>        # retry up to 3 times; then status <- "fault_error"
        cut.actual_end <- now - t0
        poll applied(target) every 0.1 s until catch_up_seconds timeout:
            if applied(target) >= cut.primary_at_reconnect:
                result.catch_up_seconds <- (now - t0) - cut.actual_end ; stop polling
            record when applied(target) == applied(primary) as catch_up_to_current_seconds
        join workload thread                         # the workload has stopped; only now read final counts
        wait 1 s, then final <- applied(every service)
        result.final_agreement <- (no value is null) and (all values in final are equal)
        compute writes_during_cut, missing_on_replica, writes_unconfirmed
        result.status <- "ok"
    CATCH interrupt (Ctrl-C, SIGTERM):  result.status <- "interrupted"
    CATCH other error:                  result.status <- "error"; result.notes += message
    FINALLY                                          # runs on every path above
        if target is still disconnected: docker network connect <net> <target>  (ignore errors)
        check_result(result)                         # status "ok" with a null measure becomes "error"
        write results to a temporary file in results_dir, flush, rename to <lab>-<run_id>.json
                                                     # a reader never sees half a file; if writing fails print the JSON
                                                     #   to standard error and exit 7
        compose down (-v unless remove_volumes is false)
        release_lock
    exit with the code for result.status            # 0 ok, 3 not_ready, 5 fault_error, 130 interrupted, 1 error
```

*Hidden guarantees, stated.* (1) "Fixed schedule" makes the workload rate independent of how long one request takes, so the number of writes during the cut depends on the cut length and not on laptop speed. (2) Reading `primary_at_reconnect` before the connect command makes catch-up a fixed target; if it were read afterwards, new writes would keep moving the target (this is the error in my Assignment 2 experiment, which timed catch-up after the writer had stopped). (3) Joining the workload thread before the final reads is what lets `final_agreement` mean "all nodes equal after all writes", rather than "equal at some moment". (4) The temporary-file-then-rename step is what makes the results file all-or-nothing on one filesystem.

![Sequence diagram of one normal run: the student starts the Runner; the Runner takes a lock, validates the lab file, runs compose down -v and compose up --wait; the workload sends writes to the primary, which acknowledges them and pushes entries to replica1; the Runner disconnects replica1, reads the primary's and the target's applied counts, reconnects after the duration, polls replica1 until it holds the count the primary had at reconnect, reads final counts, writes the results file through a temporary file, removes everything and releases the lock.](assets/sequence.svg)

Figure 3. One normal run of `run_lab`. Editable source: [sequence.mmd](assets/sequence.mmd) (Mermaid, same steps).

**Normal sequence (ordinary example, 5 writes per second for 30 s, cut at 10 s for 10 s):**

1. The student runs `runner run labs/replicated-kv/lab.yaml`. The loader accepts the file (10 + 10 + 5 = 25 is not more than 30). The lock is taken.
2. `down -v` finds nothing; `up --wait` returns after about 3.5 s with the primary healthy and the replicas started after it (Section 9). Phase `workload`.
3. The workload sends value 0 at t = 0 s, value 1 at 0.2 s, and so on; the primary returns `seq` 1, 2, ... and pushes each entry to replica1 and replica2, which apply them in order.
4. At 10.06 s the runner disconnects replica1 (CutRecord `actual_start_s`). The primary keeps accepting writes (about 50 during the cut); replica1 applies none; replica2 keeps up.
5. At 20.1 s the runner reads the primary (99 applied) and replica1 (50 applied), so `missing_on_replica` is 49, then connects replica1 at 20.31 s.
6. The primary's resend delivers entries 51 to 99 in order within about half a second; the poll sees replica1 reach 99 and records `catch_up_seconds` (about 0.4 s in my corrected experiment).
7. The workload stops at 30 s (about 147 writes). The runner waits 1 s, reads 147, 147, 147, sets `final_agreement` true, writes the file, removes everything and exits 0 after about 40 s in total (estimate: 3.5 s start, 30 s workload, 1 s settle, a few seconds of cleanup; measured only for the start so far).

**Interrupted sequence:** The table gives, for each point where a run can stop, what survives and how the system recovers. "Next run" means `runner run` on the same lab.

| Interruption point | State that survives | Recovery and what is verified |
|---|---|---|
| Ctrl-C or SIGTERM at any point (including during the cut) | Nothing after the `finally` step: target reconnected, results file with `status: interrupted` and measures taken so far (others `null`), everything removed, lock released, exit 130 | Automatic. Verified by T3 (variant a): no container, network or volume remains; the file exists and parses |
| Runner killed abruptly (SIGKILL, terminal closed, laptop crash) before the cut | Containers, network, volumes, stale lock; no results file for that run | Next run replaces the stale lock (dead pid), `down -v` removes the leftovers, and the run starts empty. Verified by T3 (variant b) |
| Runner killed abruptly **during the cut** (the selected adverse case, Section 8) | The same, and replica1 is still disconnected from the network; no results file | The next run's `down -v` removes the network and containers, which also removes the disconnected state; after the next run the first read of every node returns no data from the killed run (F4). Verified by T3 (variant b) |
| `up --wait` fails or times out | Some containers running; no failure injected | Exit 3, `status: not_ready`, cleanup runs. T4 |
| `network disconnect` or `connect` fails | Target connected or disconnected, depending on which command failed | Reconnect is tried 3 times, then `status: fault_error`, exit 5, cleanup runs. T5 |
| Failure while writing the results file | A temporary file, which is removed; no half-written result | The JSON is printed to standard error, exit 7, cleanup still runs |
| Failure during final cleanup | Possibly some containers or volumes | The runner prints the command `docker compose -p lab-<lab> down -v` to run by hand; the next run repeats it anyway |

**Overlapping activity:** Three overlaps matter. (1) *Two runs of the same lab at once.* The create-exclusive lock file makes the second runner exit with code 6 before touching Docker; without it both would use the same container names and the same published port and corrupt each other's measures. Two runners that start in the same instant cannot both create the file; a stale lock is replaced only after its `pid` is found not running. (2) *The cut overlapping the workload inside one run.* Writes continue during the cut and after reconnect by design. C1 still holds because replica1 applies only `seq == applied + 1`: entries that arrive late, twice or while it was cut off cannot create a gap or a duplicate, and the primary resends until acknowledged. The runner's catch-up target (`primary_at_reconnect`) is fixed, so later writes cannot make catch-up look slower. (3) *A lost reply (retry).* If the primary stores a value but the reply is lost, the runner records the write as `unknown` and does not resend it, so the value is stored once. At the end the primary's applied count is the authority, and `writes_unconfirmed = primary final applied - acked writes` shows how many replies were lost; a retry with the same value would have had no way to tell the primary "this is the same write", because the sample lab has no request identifier. That is the trade-off: the runner may under-count acknowledged writes, but it never stores one twice.

**Resource estimate:** One run sends about 150 write requests and, during catch-up, at most 300 state reads (0.1 s polling over the 30 s timeout), each a short `docker exec` or HTTP call; the results file is about 1 KB. The three sample containers are small Python processes (their memory was not measured). The estimated run time of about 40 s is well under the Q2 limit of 3 minutes, so no optimization is planned. The measured startup of 3.4 to 3.6 s and the 0.04 to 0.09 s cost of the connect and disconnect calls (Section 9) are the figures this estimate rests on.

## 8 Failures and security

Four adverse scenarios are analysed. A fifth condition, the laptop going to sleep, is treated as excluded (below).

| Scenario | State that may survive | Expected behavior (what the caller observes) | Planned check |
|---|---|---|---|
| **A1. A service never becomes healthy** (for example a replica that crashes at boot, or the primary slow to start) | Some containers running, the network, the lock; no cut was injected | Exit 3 after `ready_seconds`; message "`replica1` not healthy after 60 s"; results file with `status: not_ready`, every measure `null` and the reason in `notes`; cleanup runs; the lock is released | T4 (health check that always fails, `ready_seconds: 10`) |
| **A2. The runner is killed while the target is cut off** (kill -9, terminal closed, laptop crash) | Disconnected target, running containers, network, volumes, stale lock; **no** results file for the run | Caller sees nothing at the time. On the next `runner run`: stale lock replaced (message names it), leftovers removed, new run starts empty and finishes normally. Ctrl-C and SIGTERM do not leave this state (Section 7) | T3 (selected) |
| **A3. A Docker command fails mid-run** (daemon stops, `network connect` returns an error) | Target connected or not; containers present | Exit 5; `status: fault_error`; reconnect tried 3 times; cleanup attempted; if cleanup fails the exact manual command is printed. Measures taken so far are kept, the others are `null` with a reason | T5 (a stand-in `docker` program placed first on `PATH` that fails the connect command) |
| **A4. The results directory cannot be written** (read-only, disk full) | Only a temporary file, which is removed | Exit 7; the results JSON is printed to standard error so the run is not lost; cleanup still runs | T6 (read-only directory) |

**Selected adverse case for the prototype:** A2, runner killed during the cut. It matters because the whole platform exists to give every student a clean, repeatable start, and this is the case where a leftover cut and leftover data would carry into the next run, which is the problem described in Section 1. It needs no special Docker fault to demonstrate: start a run, wait until the log shows the cut has started, `kill -9` the runner, show that replica1 is still disconnected, run the command again and show the clean second run. The demonstration is planned for Assignment 5.

**Excluded conditions and consequences:** (1) *Laptop sleep or a very loaded laptop during a run*: timing stretches; the recorded cut length would fall outside 10 ± 0.5 s, so the run is flagged as not comparable under Q1 rather than prevented. (2) *Docker Desktop or the Docker daemon crashing*: treated as A3 for the runner's own commands; recovery of the daemon itself is the user's. (3) *The primary or a second replica failing during the cut*: not simulated; C1 is then checked only for the nodes that are running. (4) *More than one machine, or a cut between two specific services*: out of scope; needs the Toxiproxy fallback. (5) *A student altering the sample lab's containers by hand during a run*: not defended against; the run is not meaningful, and the results file lists tool versions only.

| Possible misuse and affected asset | Response | Remaining limitation and check |
|---|---|---|
| **M1. A lab folder from someone else is run on the student's laptop.** The Compose file could start a privileged container, share the host network, or mount the student's home directory. Asset: the student's files and laptop | The loader parses the Compose file and rejects (exit 2, naming the line) `privileged: true`, `network_mode: host`, `pid: host`, `cap_add`, host bind mounts whose path is outside the lab folder, and a `compose` path or `extends`/`include` that points outside the lab folder. Names of services and the lab must match `[a-z0-9_-]+`, and all Docker commands are run as argument lists without a shell, so a crafted name cannot add a command. Before starting, the runner prints the images it will use | The check is a list of known dangerous settings, not a proof of safety, and the image itself could be harmful; students should run only labs from the instructor. Check: T7 (lab files with each rejected setting; each must be rejected before any container starts) |
| **M2. Cleanup deletes data that is not the lab's.** A lab named like a student's own Compose project (for example `app`) would make `down -v` remove that project's volumes. Asset: the student's other Docker data | The project name is always `lab-` plus the lab name; before the first start the runner refuses (exit 6) if a project of that name already has containers or volumes and the runner's ownership marker file (written after the runner's own first start) is absent | A student's own project that happens to be named `lab-<lab>` and was created through this runner is treated as the lab's. Check: T7 (create a container labelled with the project name by hand, then run: expected refusal, container untouched) |
| **M3. Results are edited and presented as a run.** A results file is plain JSON, so anyone can change it. Asset: trust in comparing runs | Each file contains tool versions and `run_id`; no protection is claimed | Not defended: the prototype supports comparison between students who cooperate, not grading (Section 1 exclusions). Revisit if the results are ever graded |

## 9 Implementation and feasibility

**Minimal path (refined in Assignment 4):** One command, `runner run labs/replicated-kv/lab.yaml`, that follows the algorithm of Section 7: (1) validates the lab file and safety rules, (2) takes the lock, (3) starts the three containers with `compose up --wait`, (4) writes 5 values per second for 30 s, (5) cuts replica1 at 10 s for 10 s and reconnects, (6) reads the applied counts and measures catch-up, (7) writes the results file, and (8) runs `compose down -v` and releases the lock. This is the ordinary example in Section 2 and exercises F1 to F5. The build order below is chosen so that each step can be tested on its own before the next depends on it:

| Step | What it adds | Depends on | Tests it enables | Status |
|---|---|---|---|---|
| B1 Lab loader and safety checks | Required fields, ranges (Section 5), target rule, Compose denylist (M1) | PyYAML; the lab file and Compose file | T7 | `check_lab.py` covers required fields and unknown target only |
| B2 Environment manager | `down -v`, `up --wait`, cleanup, lock, ownership marker (M2) | B1; Docker and Compose | T4, parts of T3 | Mechanisms shown in the Assignment 3 feasibility experiment; runner code not started |
| B3 Workload driver and observer | Fixed-schedule writes, no retries, applied-count reads and polling | B2; the sample lab ([node.py](evidence/experiment/node.py)) | Part of T1, T2 | Not started; the experiment script contains a prototype |
| B4 Fault injector | Disconnect, reconnect, three retries, reconnect on exit | B2, B3 | T1, T2, T5 | Not started; timing shown in the feasibility experiment |
| B5 Results writer and exit codes | Temporary file and rename, status, `check_result` | B3, B4 | T1, T6 | Not started |
| B6 Interrupt handling | SIGINT and SIGTERM, `finally` step, stale-lock replacement | B2 to B5 | T3 | Not started |

Linux data can come early and free: a CI job on a hosted Linux runner (which has Docker) can run T4 and T7, and probably T1, on every commit, giving a second operating system for assumption A2 and for the Q1 comparison; Windows still needs a machine. This is planned, not done. The runner will be a single Python file (Python 3.10 or later, PyYAML as the only extra library); whether that is acceptable for students without Python is an open risk (Section 11).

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
- *Design consequence:* Keep approach 5 and Decisions 1 and 2. The runner will use `compose up --wait` rather than its own polling for readiness, and will always clean with `down -v`. The experiment does not show that the numbers match on Windows or Linux (A2), or that a Python runner is the right tool for students without Python; those stay open. The catch-up definition problem noted in Assignment 3 is resolved in Section 5, and the corrected experiment of Section 1 shows catch-up of 0.1 to 0.4 s under it, which may be close to the polling resolution (Section 11 risk).

**Current implementation:** *Implemented:* feasibility scripts and the experiment code (evidence folders; `run_trials.py` corrected in Assignment 4); a lab-file checker (`check_lab.py`, covers the loader's required-field check only). *Reused:* Docker, Compose, PyYAML. *Simulated:* the key-value lab service ([node.py](evidence/experiment/node.py)). *Not started:* the Runner program itself (workload driver, fault injector, observer, results writer as parts of one tool). *Deferred:* second failure type, repeated trials, second lab, other operating systems.

**Run instructions and CI:** None yet for the Runner. The feasibility check runs with `python3 evidence/feasibility/feasibility.py 6` (needs Docker); the lab-file check runs with `python3 evidence/feasibility/check_lab.py evidence/feasibility/lab.yaml` after `pip install pyyaml`. The corrected experiment runs with `python3 evidence/experiment/run_trials.py` (needs Docker; about 9 minutes). A README and a recorded check are planned for Assignment 5.

**The Finals presentation only:** Use the already-submitted design for the demo. Put the AI-generated demo code in `finals/src/` and the recording in `finals/video/finals-demo.mp4`. **Only the code and video are required; no README, additional writing, or supporting-evidence files or links are needed.** Upload the code and video by December 21, 2026, at 6:00 p.m. New York time. The same video must include both the Assignment 6 presentation of the submitted design and the high-level demonstration of the running core prototype, with a combined duration of at most 10 minutes. Explain the expected inputs, main actions, expected outcomes, and how the observations align with the design; source-code review, debugging, and a full implementation walkthrough are not required. No feedback recap is required in The Finals video. This does not require revising or resubmitting DESIGN.md.

## 10 Testing and verification

Expected results below were written before any test of the runner was run, using only the earlier experiments (Sections 1 and 9). The runner does not exist yet, so every test T1 to T7 is **planned**. Tolerances for T1 are the Q1 targets.

| Test and requirement | Setup and procedure | Expected result | Status and evidence |
|---|---|---|---|
| **T1 normal operation** (F1, F2, F3, F4, F5, Q1, Q2) | Fresh state; `runner run labs/replicated-kv/lab.yaml` (5 writes per second, 30 s, cut at 10 s for 10 s) with the replicas listed first in the Compose file. Repeat 10 times in a row. Then change only `duration_seconds` to 5 and run once | Every run exits 0 with `status: ok`. `cut_start_s` within 10 ± 1 s; cut length (`cut_end_s - cut_start_s`) within 10 ± 0.5 s; `writes_during_cut` 45 to 55; `missing_on_replica` 45 to 55; `catch_up_seconds` at most 1 s; `final_agreement` true. The log shows the primary healthy before any replica starts. Each run takes under 3 minutes (expected about 40 s). After each run, `docker ps -a`, `docker network ls` and `docker volume ls` show no lab objects. With `duration_seconds: 5` the cut length is 5 ± 0.5 s | Planned until run |
| **T2 correctness rule C1** (C1, F2) | Run the lab 12 times with the cut at different scheduled moments (`start_after_seconds` 3, 6, 9, 12, each three times; total 30 s). Compare `final_applied` of all three nodes and the sampled `applied` of each node. Checker sensitivity: in one extra run, `docker stop replica2` during the workload | In the 12 runs, `final_agreement` is true and all three final counts are equal, for each cut moment; the sampled count of each node never decreases. In the extra run the file reports `final_agreement: false` and `final_applied.replica2` is `null` or lower than the primary's, so the check does detect a violation | Planned until run. Limit: the sample lab applies counts only, so "same values" is checked as "same count under the in-order rule" (Section 6); a lab that exposes a content hash would be a stronger check |
| **T3 adverse scenario A2: runner killed during the cut** (F4, A2) | (a) Start a run; send Ctrl-C 5 s into the cut. (b) Start a run; when the log shows the cut has started, `kill -9` the runner; record `docker network inspect` and `docker ps` (replica1 should show as disconnected), then run the command again unchanged | (a) Exit 130; a results file with `status: interrupted` exists and parses; no container, network or volume remains; no lock file. (b) After the kill: no results file for that run, replica1 not on the network, lock file present with a dead pid. The second run prints that it replaced a stale lock, ends `status: ok`, `final_agreement` true, its first read of every node shows no values from the killed run (applied 0 before the workload), and afterwards no lab objects remain | Planned until run |
| **T4 adverse scenario A1: service never healthy** (F1, Section 5 error table) | Compose file whose replica1 health check always fails; `ready_seconds: 10` | Exit 3 after about 10 s; message names `replica1`; results `status: not_ready`, measures `null`, reason in `notes`; no `network disconnect` command was issued (checked in the runner's log); no lab objects remain | Planned until run |
| **T5 adverse scenario A3: Docker command fails** (Section 5 error table) | A stand-in `docker` program first on `PATH` that passes everything through except `network connect`, which it fails the first 3 times | Exit 5; `status: fault_error`; three reconnect attempts logged; the runner then removes everything; results file parses | Planned until run |
| **T6 adverse scenario A4: results directory unwritable** | `--results-dir` pointing to a read-only folder | Exit 7; JSON printed to standard error; no partial file in the folder; no lab objects remain | Planned until run |
| **T7 input and misuse checks** (Section 2 unsuccessful example, M1, M2) | A set of lab files: each required field missing in turn; `failure.target` unknown or a primary; `start + duration + 5 > total`; Compose files with each setting M1 rejects; a hand-made container carrying the project label `lab-replicated-kv` before the first run | Each bad file is rejected with exit 2 naming the field or line, before any container starts (checked by `docker ps` before and after). The pre-existing project is refused with exit 6 and its container is untouched | Planned until run; the first part can run now with an extended `check_lab.py` (it currently checks only required fields and an unknown target) |

**Baseline and comparison question:** *Does the runner give more similar results across runs, and always start the lab correctly, than the scripted manual procedure it replaces?* The baseline is approach 1 as I performed it in the experiment of Section 1: services started in a fixed order by a script with no readiness wait (or with one), the cut typed at an arbitrary moment (modelled by a random delay of 0 to 5 s), no cleanup between runs except removing the containers. The raw baseline data exist ([results.csv](evidence/experiment/results.csv), corrected in Assignment 4). The comparison uses the same quantities for baseline and runner: the share of runs in which every node started, the spread (largest minus smallest) of cut length, writes during the cut, missing values and catch-up, and the share of run pairs meeting the Q1 conditions (target at least 90%).

**Workload and environment:** 5 writes per second for 30 s (150 values) from one writer; one cut of replica1 for 10 s starting at 10 s; three containers of `python:3.12-alpine` running [node.py](evidence/experiment/node.py); one laptop (macOS, Docker Desktop 29.2.1, Compose 5.0.2) for T1 to T7; the Q1 cross-system check needs a second laptop with another operating system, or a Linux CI runner (Section 9). Before every run the lab is removed with `down -v`; runs are one after another, never overlapping.

**Measurements:**

| Quantity | Unit and resolution | How measured | Population |
|---|---|---|---|
| Cut start and length | seconds, about 0.1 s | Runner's monotonic clock, stamped when each Docker command returns | Every run that reached the cut |
| `writes_during_cut` | count of acknowledged writes | Acknowledgement time inside the cut window | Same |
| `missing_on_replica` | count | `applied(primary) - applied(target)` read just before reconnect | Same |
| `catch_up_seconds` | seconds, about 0.1 s polling plus a read cost of 0.05 to 0.15 s | From the connect command returning until the target's applied count is at least `primary_at_reconnect` | Runs where the target was running; `null` otherwise |
| `final_agreement` | true or false | Final `applied` of all nodes equal and none missing | Every run; an unsuccessful run counts as not agreeing |
| Run time (Q2) | seconds | Wall time from command start to exit | Every run |

Unsuccessful runs (any status other than `ok`) are counted and reported, not dropped; the spread of a quantity is computed over successful runs and the number of unsuccessful ones is stated next to it.

**Actual results:** None for the runner. What exists is the baseline experiment of Section 1, corrected in Assignment 4: replicas started before the primary left no running replica in 4 of 4 runs; with the primary first, all 8 runs agreed at the end, the cut length was 10.2 to 10.3 s, writes during the cut were 49 to 50, values missing 49 to 50, and catch-up to the value held at reconnect was 0.1 to 0.4 s (spread 0.3 s). These runs show the baseline is already consistent *when the start is controlled*; they do not show the runner's benefit, which is that the controlled start, timing and cleanup are automatic. The comparison therefore rests on the share of runs that start correctly and on cleanup (T1, T3), not on a large spread in the baseline numbers.

**Limits and next test:** Nothing here was run on student code, by students, or on another operating system. The baseline timing noise may be larger on a loaded or slower laptop than on mine. Polling at 0.1 s plus Docker's call overhead may be coarse compared with catch-up times of 0.1 to 0.4 s, so `catch_up_seconds` could be noisy at the scale of the Q1 tolerance (risk in Section 11). Next test: build the loader and environment manager and run the parts of T7 and T4 that do not need the whole runner (Assignment 5).

## 11 Operation maintenance and future work

**Startup and diagnosis:** *Prerequisites:* Docker with Compose, Python 3.10 or later and PyYAML (`pip install pyyaml`). *Run:* `runner run labs/replicated-kv/lab.yaml [--results-dir results]`, then read the newest `results/<lab>-<run_id>.json`. *Recognizing a problem:* the exit code and `status` field (Section 5 error table) name the class of problem; `notes` gives the reason; `cut_end_s - cut_start_s` outside 10 ± 0.5 s, or a run that took more than a few minutes, means the laptop was busy or asleep and the run is not comparable (Q1). A message about a stale lock means an earlier run was killed; it is handled automatically.

**Recovery:** *Action:* run the same command again; it removes leftovers first. *If that fails:* `docker compose -p lab-<lab> down -v`, then delete `.runner.lock` only if its `pid` is not running (`ps -p <pid>`). *Preserved state:* results files of earlier runs are never touched; the killed run's partial data are not kept. *Verification:* after recovery, `docker ps -a`, `docker network ls` and `docker volume ls` show no `lab-` objects, and the next run's first read of every node returns no data (this is T3).

**One future change:** Adding a second failure type, "delay" (for example 500 ms added to the target's traffic), through Toxiproxy. *Components:* the fault injector gets a second implementation and the loader a new allowed `failure.type`. *Interfaces:* new required fields for that type (`delay_ms`) in `lab.yaml`; the services must be pointed at the proxy in the Compose file (Decision 2 consequence). *Data:* `CutRecord` becomes a more general `FaultRecord`; results gain `fault_type`, and `missing_on_replica` is still meaningful but `catch_up_seconds` needs a new definition for delay. *Tests:* T1 and T2 repeated per failure type; T7 gains rejected combinations. The network cut stays unchanged, so existing lab files keep working.

**Update and rollback:** Image tags in the Compose file are pinned (for example `python:3.12-alpine`, not `latest`) and the results file records the Docker, Compose and runner versions, so a surprising run can be compared with an earlier one. The runner is a single Python file kept in version control; to roll back, check out the previous commit. A lab that stops working after a Docker update is identified by the recorded version and rerun on the earlier Docker Desktop release if that is available; otherwise the lab is marked unsupported for that version rather than changed.

**Responsible design:** *People:* students must be able to run and read the tool without special skill, so the output is one file and an exit code, and error messages name the field or service. *Data:* results files contain no names or accounts; nothing is sent over the network except the image downloads Docker itself performs. *Access and safety:* the runner has the power of the student's Docker user, so a lab from someone else could harm the laptop; M1 limits the known dangerous settings, and the instructor remains the source of labs. *Reuse:* the lab file plus Compose file is the unit shared between instructors; its format is documented by the required-field table in Section 5. *Resources:* each run uses three small containers for under a minute and removes them, which respects a laptop with 8 GB of memory (constraint); long-lived leftovers, the usual cost of manual labs, are removed on every run.

| Risk | Early sign | Response or fallback |
|---|---|---|
| `docker network disconnect` behaves differently on Windows or Linux (A2) | Cut length outside 10 ± 0.5 s or reconnect slower than about 1 s on a second system | Run T1 on a Linux CI runner first (free); if a system differs, document it as unsupported or use the Toxiproxy fallback |
| Polling is too coarse for catch-up times of 0.1 to 0.4 s | Catch-up values cluster at multiples of the polling interval, or repeated reads of one state disagree | Poll faster, or have the lab node log the time at which it applied each entry and read that log after the run |
| Students without Python or PyYAML cannot run the tool | Setting up a fresh laptop takes more than about 10 minutes | Provide the runner as a container image run with the Docker socket mounted (with the security cost noted), or a single file with PyYAML vendored |
| The problem is not felt by real students (A3, A4 unchecked) | A TA or two students report that they see no such differences | Reframe the evaluation toward the instructor's need (reproducible grading-free comparison) or ask the course staff which lab matters most |
| Scope grows past six weeks | Loader, environment manager and fault injector not working end to end by the end of week 2 of implementation | Drop the stretch items; keep one lab file and one failure type |
| Timing noise on loaded laptops makes Q1 unattainable | Fewer than 90% of run pairs meet Q1 on one laptop | Widen tolerances after reviewing measured spread, and say so in the results |

| Semester II milestone | Dependency | Completion evidence | Essential or optional |
|---|---|---|---|
| Runner runs T1 on macOS, Linux and Windows | Working prototype; a Windows machine or CI | Q1 spread table for three systems | Essential |
| Student/TA validation of the problem (A3, A4) | A lab and runner that students can run | Notes from two or three students or a TA, linked from Section 12 | Essential |
| Repeated-trial mode | Runner with stable results format | One command producing a table of N runs | Essential |
| Second failure type (delay or stop container) | Decision 2 revisit; Toxiproxy | Fault injector test T2 per type | Optional |
| Second lab file proving reuse of the format | Stable `lab.yaml` | A second lab runs with no runner code change (F5) | Optional |
| Instructor comparison output | Repeated trials | A summary file comparing runs | Optional |

## 12 Revision history and references

### Feedback received and incorporated

No new feedback was recorded for Assignments 2 and 3. The rows below are the earlier feedback, my own correction found while preparing Assignment 4, and their current status.

| Feedback source and date | Feedback or issue | Response and revised section | Status and remaining action |
|---|---|---|---|
| Tanvir Islam, on Assignment 1 | Central claim (setup differences change results) is not supported; Labtainers is about security labs and NSF shows only funding; own test showed only that Compose does not wait for readiness. | Ran the lab 12 times varying start order and cut moment; results in a table with limits ([Section 1 Evidence](#1-problem-research-and-scope), [results.csv](evidence/experiment/results.csv)). Labtainers and NSF are now described as general or funding evidence only. | Partial, and weaker than reported: in Assignment 4 I found that the cut-moment result was a measurement error and withdrew it (Section 1); the start-order result stands, on one laptop with my own code. Still to do: ask students or a TA, run on a second operating system. |
| Tanvir Islam | Ask a few students or a TA about their experience. | Added as assumptions A3 and A4 with the check named ([Section 2](#2-requirements-and-system-specification)). | Deferred: still not done; carried to Assignment 5 as a Semester II milestone (Section 11). |
| Tanvir Islam | Define "comparable results" (for example catch-up within X seconds). | Requirement Q1 with five measurable conditions and a 90% target; thresholds explained from the experiment ([Section 2](#2-requirements-and-system-specification)). | Addressed as proposed targets. `catch_up_seconds` is now defined (Section 5) and the Q1 thresholds were re-derived from the corrected data (Section 2). Revise after cross-system runs. |
| Tanvir Islam | Name the cut mechanism and its limits across operating systems. | Chose `docker network disconnect/connect`; limits and the Toxiproxy fallback stated ([Section 1](#1-problem-research-and-scope), approach 5 in [Section 3](#3-alternatives-and-selected-solution)). | Addressed; the selection is now Decision 2 and Section 9 gives timing evidence on macOS. Windows and Linux still untested. |
| Own correction (Assignment 4) | The catch-up times in Assignment 2 were timed after the writer stopped, which produced a spurious fivefold effect of the cut moment. | Corrected script and results ([Section 1](#1-problem-research-and-scope), files kept as `*_assignment2_original`); Q1 and its rationale revised ([Section 2](#2-requirements-and-system-specification)); `catch_up_seconds` defined ([Section 5](#5-component-design-and-interfaces)); Section 3 evidence cell updated. | Addressed. |
| Tanvir Islam | Scope of a general YAML runner plus a working first lab is large; say what is minimum and which YAML fields are required. | Minimum and stretch lists, and required fields marked in the YAML sketch ([Section 1](#1-problem-research-and-scope)). | Addressed; required fields now follow Decision 1 (images and health checks moved to the Compose file). |

### Revision history

| Revision date | Change to my design | Reason and evidence |
|---|---|---|
|  | First draft of Section 1; scope generalized from a single lab to a YAML-driven runner | Make the platform reusable for other labs; see Section 1 |
|  | Added Sections 2 and 3 (draft); added experiment evidence, cut mechanism, minimum scope and required YAML fields to Section 1 | Assignment 2 and Tanvir Islam's feedback; see the feedback table above |
|  | Selected approach 5 with two decision records (Section 3); added architecture (Section 4, Figure 2), component table and `run_lab` contract (Section 5), minimal path and feasibility experiment (Section 9); linked requirements to design; moved image and health fields from `lab.yaml` to the Compose file | Assignment 3; feasibility results in [results.csv](evidence/feasibility/results.csv) |
|  | Completed Sections 6 to 8 and 10 to 11; refined Section 9 (build order, Linux CI idea); defined `catch_up_seconds` and allowed ranges (Section 5); corrected the Assignment 2 experiment and revised Q1 (Sections 1 and 2) | Assignment 4; corrected data in [results.csv](evidence/experiment/results.csv) |

| Open question | Why it matters | Next action |
|---|---|---|
| Which setup details (readiness, cut timing and length, versions, container resources, leftover data) must be controlled for comparable results? | Too little control leaves results different; too much makes the tool complicated. | Q1 defines comparable. My corrected experiment shows start order matters and cut moment did not (8 runs); test resources, versions and leftover data one at a time next. |
| Do real students see these differences? | My evidence is from my own model on one laptop. | Ask two or three students or a TA before the prototype demonstration (Section 11, Semester II milestones). |
| Does `docker network disconnect` behave the same on Windows and Linux? | It decides whether approach 5 works for every student. | Run `feasibility.py` on a second operating system. |
| Is polling every 0.1 s fine enough for catch-up values of 0.1 to 0.4 s? | Q1 allows 1 s, but small values near the polling resolution may be noisy. | Measure during T1; if noisy, read apply times from the lab node (Section 11 risk). |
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
- [run_trials.py](evidence/experiment/run_trials.py): script that ran the 12 trials with `docker network disconnect/connect` (corrected catch-up timing in Assignment 4).
- [Architecture figure](assets/architecture.svg) and [editable Mermaid source](assets/architecture.mmd): Figure 2.
- [compose.yaml](evidence/feasibility/compose.yaml), [lab.yaml](evidence/feasibility/lab.yaml), [feasibility.py](evidence/feasibility/feasibility.py), [check_lab.py](evidence/feasibility/check_lab.py), [results.csv](evidence/feasibility/results.csv): Assignment 3 feasibility experiment (Section 9).
- [results.csv](evidence/experiment/results.csv) and [run.log](evidence/experiment/run.log): raw output of the 12 runs, corrected in Assignment 4; [original Assignment 2 versions](evidence/experiment/results_assignment2_original.csv) kept with [the original script](evidence/experiment/run_trials_assignment2_original.py) and [log](evidence/experiment/run_assignment2_original.log).
- [Sequence diagram](assets/sequence.svg) and [editable Mermaid source](assets/sequence.mmd): Figure 3 (Section 7).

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
