## OS Lab Course - Code Repository

# eXpOS – Experimental Operating System

## Overview

This project is an implementation of **eXpOS (Experimental Operating System)**, an educational operating system developed as part of an Operating Systems laboratory course. The objective of the project is to understand the internal working of an operating system by building one from scratch on the **eXperimental String Machine (XSM)** simulator.

The operating system was developed by following the eXpOS roadmap, which provides a structured approach to implementing core OS components such as process management, memory management, file systems, interrupt handling, and system calls.

## Objectives

* Understand low-level operating system design and implementation.
* Gain hands-on experience with kernel development.
* Learn how processes, memory, files, and hardware interfaces interact within an operating system.
* Explore system programming concepts through practical implementation.

## System Architecture

The project consists of the following major components:

### XSM Simulator

A simulated machine architecture on which the operating system executes.

### eXpOS Kernel

The operating system kernel responsible for:

* Process management
* Memory management
* Interrupt and exception handling
* System call handling
* File system operations
* Resource management

### eXpFS File System

A custom file system used for storing executable programs and data on the simulated disk.

### eXpOS Library

A user-level library that provides interfaces for applications to access kernel services through system calls.

### Application Programs

Programs written in ExpL and executed on top of the operating system, including shell and utility programs.

## Technologies Used

* SPL (System Programming Language)
* ExpL (Experimental Language)
* XSM Simulator
* XFS Interface
* Linux Development Environment

## Features Implemented

* Process creation and termination
* Context switching and scheduling
* Virtual memory management
* Interrupt handling
* System call interface
* File management operations
* User program execution
* Disk and memory resource management

## Project Structure

```text
├── kernel/
│   ├── memory_management/
│   ├── process_management/
│   ├── interrupts/
│   └── system_calls/
│
├── user_programs/
│
├── library/
│
├── filesystem/
│
└── docs/
```

*(Modify the structure above to match your repository.)*

## Learning Outcomes

Through this project, I gained practical experience with:

* Operating system internals
* Process scheduling algorithms
* Memory management techniques
* Interrupt-driven execution
* File system design
* System programming
* Low-level debugging and kernel development

## References

* eXpOS Documentation
* XSM Architecture Specification
* eXpFS File System Specification
* Operating Systems Laboratory Materials

## Acknowledgements

This project was completed as part of the Operating Systems Laboratory coursework. The eXpOS platform provides an excellent hands-on environment for understanding the fundamental concepts of operating systems through implementation.

