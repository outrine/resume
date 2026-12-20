# Timur Seksembaev

**Mid-Level DevOps Engineer · Astana**

[Русский](README.md) · **English** · [Қазақша](README.kk.md)

Employment via a temporary residence permit (RVP). I have housing in Astana. I prefer working on-site and am open to hybrid or remote roles.

[Telegram @outrine](https://t.me/outrine) · [GitHub](https://github.com/outrine) · <seksembaevtim@gmail.com>  
+7 (996) 397-05-39 (WhatsApp)

## About me

I'm a DevOps engineer with a software development background and over four years of experience working with Linux and applications. I specialize in high-availability infrastructure, build and delivery automation, and PostgreSQL administration.

I take projects from technology selection and architecture through implementation and ongoing support. I build my own automation tools and draw on my background in systems and application programming to solve problems that span software, networks, and hardware.

## Experience

### Engineer, Grade I (DevOps / Systems Engineer) · December 2023 - Present

A. S. Popov Radio Plant, Research and Production Association · Omsk

I manage the entire infrastructure for an integrated hardware and software system. I design clusters, manage software delivery, and integrate application services with the operating system and hardware.

- **CI/CD.** Replaced three manual build processes for a multi-component application with a single GitLab CI/CD pipeline. The pipeline builds dependencies, deploys the application to a test VM, and publishes Debian packages for developers once the application passes its checks.
- **High availability.** Designed and deployed a three-node Pacemaker and Corosync cluster. Configured interdependent services to fail over together while retaining the same virtual IP address. Built tools to manage cluster resources and verify application availability after failover.
- **PostgreSQL.** Implemented streaming replication and automatic failover to a standby. Tested failover under network outages, hardware failures, and configuration errors.
- **Infrastructure automation.** Automated setup of the cluster test environment with Ansible. Built Linux installation and update tools. I also maintain Debian packages.
- **Monitoring and operations.** Set up Prometheus and Grafana to monitor server hardware and application availability. I diagnose and resolve failures in applications, networks, the operating system, and the Linux kernel.
- **Embedded Linux.** I develop OS installation and A/B firmware update mechanisms for ARM64 and adapt bootloaders, Device Tree configurations, and Linux images to target hardware.

### Software Engineer · June 2022 - November 2023

ONIIP JSC · Omsk

- **Telecommunications infrastructure.** Deployed a containerized Open5GS mobile core test environment on Linux with MongoDB. Brought up a base station node and integrated it with the core network.
- **Internal services.** Deployed an internal mail server and a corporate messaging service.
- **Software development.** Developed software for a standalone device with LoRa and Bluetooth interfaces. Implemented data exchange between wireless network nodes.

## Technical skills

| Area | Technologies and skills |
| --- | --- |
| **Linux** | Ubuntu, Astra Linux, systemd, package management, performance troubleshooting, system call tracing, kernel failure analysis |
| **CI/CD** | GitLab CI/CD, GitLab Runner, GitLab API, Git, automated builds, testing, and software delivery |
| **Infrastructure as Code** | Ansible, Ansible Roles, Terraform (basic) |
| **Containers and virtualization** | Docker, Docker Compose, Proxmox VE, KVM, QEMU, VMware, VirtualBox |
| **High availability** | Pacemaker, Corosync, pcs, HAProxy, Keepalived, Nginx upstream, failover, load balancing |
| **Databases** | PostgreSQL, streaming replication, WAL, replication slots, pg_rewind, MongoDB, MariaDB, Redis, SQLite |
| **Backup and recovery** | pg_dump, pg_restore, pg_basebackup, WAL-G, ZFS, rsync |
| **Monitoring** | Prometheus, Grafana, PromQL, Alertmanager, Node Exporter, SNMP Exporter |
| **Networking and security** | TCP/IP, VLAN, routing, DNS, DHCP, NAT, WireGuard, iptables, nftables, SSH, TLS, tcpdump, Wireshark |
| **Development and automation** | Python, Bash, Kotlin, Node.js, REST API, Make, CMake, GCC, Gradle |
| **Embedded Linux** | ARM64, Buildroot, U-Boot, Barebox, Device Tree, cross-compilation |
| **AI tools** | Local LLMs, llama.cpp, API gateways, AI agents, custom tools and automation scripts |

## Home infrastructure and personal projects

I run my own infrastructure using a NAS, a VPS, and networking equipment running OpenWrt. My stack includes ZFS, Docker Compose, WireGuard, Caddy, and Nextcloud.

I build services to automate my media library and smart home. I also experiment with local LLMs and a gateway I built to access them. In my spare time, I host game servers for friends.

## Education and languages

**Omsk State Transport University**

- 2024 - Master's degree in Information Systems, with honors.
- 2022 - Bachelor's degree in Information Systems and Technologies.

Russian - native · English - B2 (technical English) · Kazakh - A2

**Interested in discussing a role?** Contact me on [Telegram @outrine](https://t.me/outrine) or by email at <seksembaevtim@gmail.com>.
