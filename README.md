# Enhanced FIFO Job Scheduling Using Ray

## Overview

This project implements a job scheduling and execution
system using Python and Ray.

The system simulates a master-worker architecture in which
a master server schedules and executes jobs across two
processing resources while managing shared-variable
dependencies.

The project introduces an enhanced First-In, First-Out
(FIFO) scheduling mechanism that combines sequential
and parallel execution based on variable overlap
between jobs.

## Project Objectives

- Implement an enhanced FIFO job scheduling mechanism.
- Simulate a master-worker execution architecture.
- Execute independent jobs concurrently using Ray.
- Detect shared-variable dependencies between jobs.
- Execute dependent jobs sequentially to avoid conflicts.
- Maintain FIFO-based job selection.
- Explore parallel and distributed computing concepts.
- Improve resource utilization through concurrent execution.

## System Architecture

### Master Server

Responsible for managing the job queue, selecting jobs,
checking variable dependencies, and determining the
appropriate execution strategy.

### FIFO Job Queue

Stores jobs according to their arrival order using
Python's Queue library.

### Processing Resources

Simulates two processing resources for executing
independent jobs concurrently.

### Dependency Detection

Checks whether selected jobs access overlapping variables
before determining their execution strategy.

## Scheduling Mechanism

Each job is represented as a predefined function with:

- Function definition
- Function arguments
- Accessed variables

The master server dequeues two jobs at a time and
checks whether their accessed variables overlap.

### Scenario 1: Independent Jobs

If the selected jobs do not access shared variables:

- Both jobs are scheduled concurrently.
- Ray is used for parallel execution.
- Available processing resources can be utilized together.

### Scenario 2: Dependent Jobs

If the selected jobs access shared variables:

- Jobs are executed sequentially.
- Concurrent access to overlapping variables is avoided.
- FIFO execution order is maintained within the pair.

## Execution Workflow

1. Add predefined jobs to the FIFO queue.
2. Dequeue two jobs for processing.
3. Identify the variables accessed by each job.
4. Check for shared-variable dependencies.
5. Select parallel or sequential execution.
6. Execute the selected jobs.
7. Continue processing the remaining queued jobs.

## Key Features

- Enhanced FIFO job scheduling
- Master-worker architecture simulation
- Parallel job execution using Ray
- Sequential execution of dependent jobs
- Shared-variable dependency detection
- Queue-based job management
- Threading-based coordination
- Concurrency management
- Data conflict prevention mechanism

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Ray | Parallel and distributed execution |
| Queue | FIFO job queue management |
| Threading | Job execution coordination |

## Key Concepts Applied

- Distributed Computing
- Parallel Computing
- Concurrent Programming
- First-In, First-Out Scheduling
- Master-Worker Architecture
- Job Scheduling
- Queue Data Structures
- Data Dependencies
- Shared-Variable Conflict Detection
- Resource Management
- Multithreading

## Project Outcomes

The project demonstrates how traditional FIFO scheduling
can be enhanced through dependency-aware execution.

Independent jobs can execute concurrently, while jobs
with overlapping variables are scheduled sequentially.

This approach explores the balance between FIFO-based
job selection, resource utilization, and shared-data
conflict management.

## Skills Developed

- Python Programming
- Distributed Computing
- Parallel Programming
- Concurrent Programming
- Job Scheduling
- Data Structures
- Algorithm Design
- Problem Solving

## Project Information

- University: German International University (GIU)
- Duration: May 2024
- Project Type: Academic Project
- Programming Language: Python
- Framework: Ray

## References

- Ray Documentation
- https://docs.ray.io/en/latest/

- Python Queue Documentation
- https://docs.python.org/3/library/queue.html

- Python Threading Documentation
- https://docs.python.org/3/library/threading.html
