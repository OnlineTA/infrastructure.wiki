# Project Description and Learning Objectives

## Description
There is a general interest at DIKU in developing the support for interactive,
online, static, and dynamic evaluation of student submissions. This includes
both submissions for general-purpose programming assignments, and assignments
in domain-specific programming, e.g. manual NFA and DFA construction.

Earlier attempts to set up such systems include (a) assignment evaluation with
instructive feedback, (b) interactive tutorials, and (c) interactive programming
sessions. None of these attempts identified the students behind the
submissions, and no data was at rest (except statistics). They focused
primarily on isolating testing instances and adequately instructing the
students, without giving away the answers per se.

These attempts have used a number of different utilities for sandboxing student
programs, and various (if any) server infrastructures. A principal goal of this
project is to attempt to suggest a reliable, scalable, and unified approach,
which can be used across DIKU.

To underpin this suggestion, a number of benchmarks will be designed of the
earlier attempts and new, suggestive infrastructure.

If reliable scalability on a per-course level proves to be non-problematic, the
secondary goal of this project is to support the optional identification of
students behind the submissions. In this case, there will be data at rest, and
this data will be personally-identifiable. Adequately distributing and
protecting this data (from other students and other adversaries) becomes a
concern.

## Learning Objectives

* Performing a comparative evaluation of various solutions for setting up containers in Linux from perspectives of security, features and future maintainability.
* Designing and performing benchmarks for evaluating the performance of the system and estimating the hardware requirements for processing probable assignment workload.
* Proposing an architecture for handling assignment flow from submission by student to test containerization and execution
* Producing a proof of concept implementation of the proposed architecture.
