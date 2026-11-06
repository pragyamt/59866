# Your Project Design

**Author:** Pragyam Tiwari
**Course:** CSC 59866  
**Selected project and option:** Reproducible distributed systems lab platform 
**Current assignment:** 1  
**Submission deadline:** Nov 6<br>
**Presentation:** Nov 9<br>
**Last updated:** Nov 6   
**Document status:** Proposed

## Progress note

This is the first draft. I wrote Section 1 and a source table, and drew a workflow figure. I researched how a distributed systems lab behaves on student laptops and found that setup differences (start order, timing of the failure, leftover data) can change results, so students cannot tell their own mistakes from environment quirks. I decided the project should not be one hard-coded lab. It will be a small runner that reads a YAML lab file, so an instructor can describe a new lab and failure without changing code. The first lab is a three-node database with a ten-second network cut. The main open issue is which setup details must be controlled for comparable results. Next I will list requirements for Assignment 2. Sections 2-11 are marked as work to come.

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

**Evidence:** *Sources (see Section 12).* Labtainers (Irvine et al., 2017) names different operating environments and infrastructure needs as obstacles to sharing lab exercises and recommends Docker for a consistent environment. Docker documentation says Compose waits only until a container is running, not ready, unless a health check is added, and that `docker compose down` keeps named volumes unless `-v` is used. The NSF CyberTraining program funds training materials for advanced computing. *My own observation:* a two-service Compose test where the second service started before the first was ready, matching the documentation. *Assumptions (not yet checked):* students use their own laptops with Docker; instructors want one expected result per exercise; timing of the cut changes what students see.

**Six-week contribution:** A small runner program driven by a YAML lab file. The YAML file describes a lab: its services, health checks, the failure to inject (for example, cut a link between two services for N seconds starting at a named moment), what to measure, and what to clean up. The runner reads the file, starts the services, waits until each is healthy, injects the failure on schedule, saves results to a file, and cleans up. I will demonstrate it on one lab, a three-node key-value database with a ten-second primary-to-replica network cut, measuring values saved during the cut, values the replica missed, catch-up time, and whether all nodes finally agreed. A sketch of the lab file (illustrative; the real format is decided in later assignments):

```yaml
lab: replicated-kv
services:
  primary:  {image: kv-node, role: primary, health: /ready}
  replica1: {image: kv-node, role: replica, health: /ready}
  replica2: {image: kv-node, role: replica, health: /ready}
workload: {writes_per_second: 5, total_seconds: 30}
failure:
  type: network_cut
  between: [primary, replica1]
  start_after_seconds: 10
  duration_seconds: 10
measure: [writes_during_cut, missing_on_replica, catch_up_seconds, final_agreement]
cleanup: {remove_volumes: true}
```

**Semester II scope:** Make the YAML format general enough for other labs and other failures (for example, stopping a container or adding delay), support more nodes and workloads, run repeated trials to find which setup details matter, and add instructor-friendly output for comparing runs. Study which controls (readiness, cut timing, versions, container resources, leftover data) are needed for comparable results.

**Exclusions:** This semester: one lab (the replicated database), one failure type (network cut), student laptops with Docker. Not included: other exercises or failures in the prototype, cloud setups, grading, and a user interface.

![Workflow of a student running the lab today versus with the proposed runner. Today: start services by hand, guess readiness, type the cut command, read logs, leftover data remains. Proposed: read YAML lab file, start services, wait for health checks, cut link on schedule, save results file, clean up.](assets/workflow.svg)

Figure 1. Current manual workflow (top) and proposed runner workflow (bottom). The three manual steps that cause inconsistent results (guessing readiness, typing the cut, leftover data) become automatic steps driven by one YAML lab file.

## 2 Requirements and system specification

| ID | Required behavior and conditions | Acceptance check | Design and test reference |
|---|---|---|---|
| F1 | User-visible capability | Concrete check | Add as design develops |
| C1 | Rule that must remain true | A case that could violate it | Add as design develops |
| Q1 | Measure, unit, target, workload | Measurement procedure | Mark as target until measured |

**Inputs and outputs:** Give an ordinary example and an unsuccessful example.

**Assumptions:** Conditions you rely on and how to check them.

**Constraints:** Limits on time, tools, data, and resources.

## 3 Alternatives and selected solution

| Approach and source | Useful behavior | Limitation | Evidence or assumption |
|---|---|---|---|
| Simple baseline | Replace | Replace | Replace |
| Candidate alternative | Replace | Replace | Replace |

**Choice and reason:** Connect your choice to requirements and constraints.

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
| Replace | Replace | Explain the change and link its location | Addressed, partial, deferred, or not adopted; give reason and next step where needed |

### Revision history

| Revision date | Change to my design | Reason and evidence |
|---|---|---|
|  | First draft of Section 1; scope generalized from a single lab to a YAML-driven runner | Make the platform reusable for other labs; see Section 1 |

| Open question | Why it matters | Next action |
|---|---|---|
| Which setup details (readiness, cut timing and length, versions, container resources, leftover data) must be controlled for comparable results? | Too little control leaves results different; too much makes the tool complicated. | Define measurable results in Assignment 2; later run the lab repeatedly, changing one detail at a time. |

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