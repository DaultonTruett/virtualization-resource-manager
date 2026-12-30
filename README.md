# virtualization-resource-manager
Case study: vCPU load balancing and memory management for KVM virtual machines (C, Linux, libvirt) — Georgia Tech MSCS project, source private per Honor Code

# Virtualization Resource Manager

**CPU load balancing and memory management for KVM virtual machines** — a systems project in C on Linux, built with libvirt and KVM/QEMU.

> **About this repository:** This is a case-study write-up of a Georgia Tech MSCS (Computing Systems) graduate course project. The source code is private per the Georgia Tech Honor Code, so this repo documents the problem, the design, and what I learned — no code, assignment materials, or implementation specifics. I'm glad to discuss the design decisions in an interview.

**Stack:** C · Linux · libvirt · KVM/QEMU

## The problem

When several virtual machines share one host, workloads rarely stay balanced: one guest can saturate its assigned CPU while another sits idle, and memory given to a guest that isn't using it is memory no one else can use. Static allocation wastes the host. I built a resource manager that watches guest behavior and continuously rebalances CPU and memory across KVM virtual machines so the host's capacity follows the actual demand.

## What I built

- A monitoring loop that samples per-guest CPU utilization through libvirt and detects imbalance across physical cores.
- A CPU balancing policy that adjusts vCPU-to-physical-CPU affinity to spread hot workloads instead of letting them contend on the same core.
- A memory management policy using ballooning: reclaiming memory from guests with surplus and redistributing it to guests under pressure, while protecting a minimum free-memory floor for every guest so reclamation never starves a workload.

## Architecture

```mermaid
flowchart LR
    Guests["KVM guests<br/>vCPUs · memory"] -->|utilization| Monitor[Monitor<br/>libvirt]
    Monitor --> Policy[Balancing policy<br/>CPU + memory]
    Policy -->|vCPU affinity| Guests
    Policy -->|memory ballooning| Guests
```

A classic feedback loop: **sense** guest utilization, **decide** whether the imbalance justifies action, **actuate** through affinity changes and balloon adjustments, then measure again.

## Design decisions that mattered

- **Stability over reactivity.** Moving a vCPU or resizing a balloon has a cost, and reacting to every spike causes oscillation. The interesting engineering was deciding when an imbalance is real and persistent enough to act on, versus noise to leave alone.
- **Protect the floor.** Memory reclamation is only safe with a guaranteed minimum per guest; the policy had to treat that floor as a hard constraint, not a target.
- **Measure, then act.** Every adjustment was driven by observed utilization rather than static allocation, which meant the manager had to handle guests whose demand changed over time.

## Skills demonstrated

- C programming on Linux against a real systems API (libvirt)
- Virtualization internals: vCPU scheduling/affinity, memory ballooning, KVM/QEMU guest management
- Feedback-control thinking in systems software: sensing, hysteresis, and avoiding oscillation
- Resource management under competing demands with hard constraints

## What I took away

Hands-on experience with hypervisor internals through libvirt, the mechanics of CPU affinity and memory ballooning in KVM/QEMU, and a practical feel for feedback-control problems in systems software: sensing, deciding, actuating, and not making things worse by overcorrecting.

---

Built by [Daulton Truett](https://github.com/DaultonTruett) — systems/backend software engineer in Dayton, Ohio, completing an MS in Computer Science (Computing Systems) at Georgia Tech.
