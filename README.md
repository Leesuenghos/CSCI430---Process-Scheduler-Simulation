Assignment 5 — Process Scheduler Simulation

Course: CSCI 430 — Introduction to Operating Systems
Author: Seungho Lee

📌 Overview

      This project implements a process scheduling simulator using a strategy-based framework.
      The simulator runs a single-CPU system, where only one process executes at a time. Scheduling decisions must be made when:

      a new process arrives,

      the running process finishes, or

      a process must be preempted (depending on policy).

      The simulator outputs the execution timeline (which process ran at each time step) and final statistics including finish time, turnaround time (Tr), and response ratio (Tr/Ts).

🎯 Objectives

      Implement a process scheduling policy within the scheduling framework.

      Explore the use of C++ virtual classes and inheritance to define scheduling APIs.

      Understand how operating systems decide when to preempt and which process to run next.

      Compare different scheduling algorithms in terms of fairness, responsiveness, and throughput.

🛠️ Implementation Tasks
Part 1: SchedulingSystem Core

      Accessor Methods

      getSystemTime(), getNumProcesses(), isCpuIdle(), getRunningProcessName().

      allProcessesDone()

      Check if all processes in the table are finished.

      dispatchCpuIfIdle()

      If CPU is idle, query the scheduling policy to dispatch a process.

      checkProcessFinished()

      Detect when the running process has completed, mark it as done, record finish time, and free the CPU.

      Enable FCFS Simulation

      Uncomment the main simulation loop to allow full First-Come-First-Served scheduling.

Part 2: Custom Scheduling Policy

      After completing the simulator framework, implement one additional policy besides FCFS:

      Round Robin (RR)

      Shortest Process Next (SPN)

      Shortest Remaining Time (SRT)

      Highest Response Ratio Next (HRRN)

      Feedback (FB)

      Steps:

      Copy FCFSSchedulingPolicy.[hpp|cpp] → create RR/HRRN/SPN...SchedulingPolicy.[hpp|cpp].

      Update class and include guards (e.g., #ifndef HRRNSCHEDULING_POLICY_HPP).

      Add new source files to Makefile.

      Implement required API methods:

      resetPolicy() — initialize data structures.

      preempt() — indicate if preemption should occur.

      newProcess() — handle new arrivals.

      dispatch() — choose which process to run when CPU is idle.

      Update assg05-sim.cpp to support command-line selection of your policy.