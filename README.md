# eXpOS (Experimental Operating System)

My custom implementation of the eXpOS (Experimental Operating System) as part of the NIT Calicut curriculum. The system is designed incrementally through developmental stages up to **Stage 24** and runs on the virtual hardware simulator **XSM (eXperimental String Machine)**.

> Full documentation: [https://exposnitc.github.io/](https://exposnitc.github.io/)

## Project Structure

- `spl/` — Software Project Language compiler and system code.
  - `stages/` — Implementation steps structured from Stage 1 to Stage 24.
- `expl/` — Experimental Language compiler and user-program code.
- `modification_qn_os_lab/` — Lab modification questions and exam-specific implementations.

## Prerequisites

Ensure you have the following tools installed on your system:

```sh
sudo apt update
sudo apt install gcc flex bison make wget unzip