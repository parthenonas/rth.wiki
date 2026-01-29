**RTH (Reach the Host) – a modern network emulation platform powered by Incus and LXC containers**

# Project Goal

Developing a lightweight, fast, and modern environment for creating, testing, and learning network technologies based on **Incus** (an LXD fork) using **LXC** containers (instead of Docker) and QEMU virtual machines.

# Problem Statement

Traditional network emulation tools (GNS3, EVE-NG, etc.) often face the following challenges:
- High resource consumption (CPU, RAM)
- Slow startup and shutdown times for topologies
- Complex hypervisor and network configuration
- Dependence on legacy virtualization technologies
- Limited performance in educational and engineering scenarios

**RTH** provides the same level of functionality with lower overhead, faster boot times, and native Linux performance by leveraging LXC containers via Incus.

# Target Audience

- Students and instructors of networking courses (CCNA, CCNP, DevNet, HCIA, JNCIA, etc.)
- Network Engineers and DevOps/SREs requiring rapid test environments
- Homelab and self-hosted enthusiasts
- Online course authors and educational platforms looking for automated lab validation
- Developers testing network scenarios in CI/CD pipelines

# Core Value Proposition

- **LXC Containers over Docker** – running full-fledged OS containers
- **Incus-native** – built on a modern, actively developed container manager (LXD fork)
- **Simplicity and Speed** – user-friendly interface combined with a powerful CLI for professionals
- **Educational Focus** – automated lab verification with instant feedback
- **Fully Open** – Apache License 2.0, no vendor lock-in, community-driven development

# Current Status (MVP, target release – Q3, 2026)

- Basic topology (2–5 nodes): Linux hosts, routers (VyOS, FRR), simple switches
- CLI interface: create, start, stop, and access node consoles
- Support for popular images from linuxcontainers.org
- Local execution on a single machine
- Initial web interface (monitoring and basic management)

**RTH is not just another network emulator.**  
It is a tool designed to make network labs accessible, fast, and automatically verifiable—specifically tailored for education and self-study.