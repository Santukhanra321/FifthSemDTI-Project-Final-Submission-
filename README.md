# Implementing a Mini Kernel Using Rust

A hands-on operating system development project focused on understanding and implementing the fundamental building blocks of an operating system using the **Rust programming language**.

## Overview

This project explores the internal working of an operating system through the development of a minimal kernel. It focuses on low-level system programming, kernel architecture, booting mechanisms, memory and filesystem components, and the interaction between kernel and user-space programs.

The project uses Rust to explore systems programming while benefiting from its memory-safety features and performance.

## Project Structure

The repository is organized into the following major components:

| Directory / File | Description |
|---|---|
| `bootloader/` | Bootloader-related implementation responsible for initiating the kernel startup process. |
| `os/` | Core operating system and kernel implementation. |
| `user/` | User-space programs and applications. |
| `easy-fs/` | Filesystem implementation. |
| `easy-fs-fuse/` | Filesystem utility for interacting with the filesystem image. |
| `figures/` | Diagrams and visual documentation. |
| `Makefile` | Build automation and project commands. |
| `rust-toolchain.toml` | Rust toolchain configuration. |
| `setenv.sh` | Environment setup script. |

## Technologies Used

- **Rust** – Core implementation language.
- **Assembly** – Low-level hardware and boot-related operations, where required.
- **Make** – Build automation.
- **Operating System Concepts** – Kernel architecture, boot process, filesystem organization, and user-kernel interaction.

## Key Learning Objectives

- Understand how an operating system starts executing.
- Explore the structure and responsibilities of a kernel.
- Learn low-level systems programming using Rust.
- Understand the relationship between kernel-space and user-space.
- Explore filesystem organization and implementation.
- Understand how different operating system components work together.

## Getting Started

### Prerequisites

Make sure you have the following tools installed:

- Rust and Cargo
- Git
- Make
- Required compilation and target-specific development tools

### Clone the Repository

```bash
git clone https://github.com/Santukhanra321/FifthSemDTI-Project-Final-Submission-.git

cd FifthSemDTI-Project-Final-Submission-
```

### Configure the Environment

Review the provided environment setup script:

```bash
source setenv.sh
```

### Build

Check the available build targets:

```bash
make help
```

If a help target is not defined, inspect the `Makefile` for the available build commands.

## Repository

**GitHub:**  
https://github.com/Santukhanra321/FifthSemDTI-Project-Final-Submission-

## Academic Project

Developed as part of the **Design Thinking and Innovation (DTI)** project during the fifth semester.

---

*Exploring operating systems from the ground up, one layer at a time.*
