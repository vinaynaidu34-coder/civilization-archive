# Batch 013 — Computing Infrastructure, Networks and Cyber-Physical Systems
**Intelligent Civilization Archive | New-authored batch | 2026-12-24**
**Chapters 160–163 | Provenance: NEW_AUTHORED | Status: TEXT MASTER — TECHNICAL REVIEW PENDING**

> This is newly authored instructional material. It is not recovered historical text and does not alter the 155-chapter historical baseline or Recovery Edition 1.2.1.

## Scope and learning outcomes
This batch explains the computational substrate of modern institutions and infrastructure: processing, memory and storage; operating systems and distributed/cloud platforms; packet networks and Internet protocols; and cyber-physical/operational-technology systems. It emphasizes how digital components interact with physical processes, organizational dependencies, safety and resilience.

After study, a reader should be able to:
- distinguish compute, memory, storage, networking and control-plane functions;
- estimate basic capacity, throughput, latency and availability using stated assumptions;
- explain virtualization, distributed services, replication and failure domains;
- trace the basic path of data through Ethernet/IP/TCP-based networks;
- distinguish information technology (IT) from operational technology (OT) without treating them as isolated;
- develop an asset inventory, dependency map and risk-based architecture review;
- identify where specialist engineering, safety cases, standards or regulatory review are required.

## Chapter 160 — Computing architecture, processors, memory and storage

### 160.1 System model
A computing system transforms input into output through a chain of hardware, firmware and software. The central processing unit (CPU) executes instructions; caches and random-access memory (RAM) hold active working data; persistent storage retains data across power loss; input/output controllers connect peripherals and networks; firmware initializes and configures hardware. Accelerators such as GPUs, NPUs and FPGAs specialize selected workloads but introduce programming, memory-transfer and availability dependencies.

Performance is not a single processor-speed number. It depends on workload parallelism, instruction mix, memory locality, storage latency, I/O, synchronization, thermal limits, software and contention. A faster component may not improve an end-to-end system when another stage is the bottleneck.

### 160.2 Capacity and performance relationships
For a workload with N operations and sustained processing rate R operations/s, idealized execution time is:
\[
t=N/R
\]
This estimate ignores startup, I/O, synchronization, queueing, cache misses, contention and parallelization overhead.

For a data path carrying payload D bits over a link with nominal rate B bits/s, the ideal serialization time is:
\[
t_s=D/B
\]
Actual transfer time also includes protocol overhead, propagation, switching, congestion, retransmission and endpoint processing.

Amdahl's law bounds speedup when only part of a workload is parallelizable:
\[
S(p)=\frac{1}{(1-f)+f/p}
\]
where f is the parallel fraction and p the number of parallel workers. It assumes a fixed workload and simplified execution model; communication and scheduling overhead reduce realized speedup.

Storage capacity should be budgeted with explicit units and reserves. Distinguish decimal GB/TB (powers of 10) from binary GiB/TiB (powers of 2). For replicated data, raw capacity is not usable capacity: replication factor, erasure-code overhead, metadata, snapshots, filesystem reserves, rebuild space and growth all matter.

### 160.3 Memory and storage hierarchy
Registers and caches offer low latency but limited capacity; RAM is volatile working memory; SSDs and hard drives provide persistent capacity with different latency, endurance, cost and failure characteristics; archival media and offline backups optimize different trade-offs. A cache is not a backup. Replication improves some availability objectives but can replicate corruption, deletion or malicious encryption.

A sound storage design states:
- recovery point objective (RPO): tolerable data-loss interval;
- recovery time objective (RTO): target time to restore service;
- retention and legal-hold requirements;
- encryption, access-control and key-recovery requirements;
- backup isolation and restore-test frequency;
- integrity checks and media lifecycle.

### 160.4 Practical assessment
1. Define the workload, users, service-level objectives and peak/seasonal demand.
2. Measure CPU, memory, storage IOPS/throughput, network utilization, queue depth and tail latency under representative loads.
3. Identify the limiting resource before purchasing capacity.
4. Model growth, redundancy, failure domains, maintenance windows and recovery.
5. Test restore procedures and degraded-mode operation, not merely successful backup jobs.
6. Record firmware/software versions, configuration baselines, support status and hardware dependencies.

### 160.5 Failure modes, safety and uncertainty
Failure modes include overheating, power-supply failure, memory errors, storage wear, controller faults, firmware defects, capacity exhaustion, configuration drift, incompatible drivers and untested restores. Thermal management, electrical protection, grounding, fire controls, ergonomic handling and qualified electrical work are required. Do not open energized equipment or improvise battery handling.

Benchmarks are workload-specific. Vendor peak specifications are not guaranteed sustained performance. Measurements vary with cache state, compression, encryption, data size, concurrency and system temperature. Report test method, percentile latency, sample size and configuration.

## Chapter 161 — Operating systems, virtualization, distributed computing and cloud platforms

### 161.1 Operating-system responsibilities
An operating system mediates hardware resources and provides processes, threads, virtual memory, filesystems, device interfaces, networking, permissions, scheduling and observability. A process is an executing program with an address space and resources; threads share process resources while providing concurrent execution. Isolation boundaries are security and reliability design choices, not absolute guarantees.

Virtual machines emulate or expose hardware abstractions and run separate guest operating systems. Containers package applications and dependencies while sharing a host kernel; they are not equivalent to independent virtual machines. Both approaches introduce control-plane, image, identity, patching, orchestration and monitoring dependencies.

### 161.2 Distributed systems
A distributed service uses multiple networked components. Distribution can improve scale, geographic reach and fault tolerance, but introduces partial failure, latency, clock disagreement, message duplication, network partition and coordination complexity. A timeout does not prove that a remote operation failed; it may have completed while the response was lost. Retrying non-idempotent operations can create duplicate effects.

Design practices:
- define service boundaries and ownership;
- use stable identifiers and idempotency keys for retryable operations;
- bound retries, use exponential backoff with jitter and avoid retry storms;
- define consistency and ordering requirements explicitly;
- monitor end-to-end latency, saturation, errors and dependency health;
- test loss of a node, zone, identity provider, DNS, network path and control plane;
- document manual and automated recovery paths.

### 161.3 Availability and capacity
For a simple series system with independent component availabilities A_i:
\[
A_{system}=\prod_i A_i
\]
For two independent redundant components in parallel, idealized availability is:
\[
A_{parallel}=1-(1-A_1)(1-A_2)
\]
These formulas assume independence and complete failover. Shared power, software defects, common configuration, identity, network or operator error violate that assumption. Redundancy without tested failover may add complexity without delivering availability.

Queueing theory provides a warning: as utilization approaches capacity, waiting time and tail latency can rise sharply. Capacity plans should account for burstiness, service-time distributions, queue limits and overload behavior—not only average utilization.

### 161.4 Cloud service and shared responsibility
NIST SP 800-145 describes cloud computing through on-demand access to pooled configurable resources and defines service models (SaaS, PaaS, IaaS) and deployment models. Cloud adoption shifts, but does not eliminate, responsibility. Customers retain obligations for identity, data classification, configuration, application security, continuity, vendor concentration, exit strategy and applicable law. Responsibility boundaries vary by service and contract.

### 161.5 Practical migration and operations procedure
1. Inventory applications, owners, data classes, interfaces, licenses and support dates.
2. Map upstream/downstream dependencies and required latency/availability.
3. Classify workloads by criticality, statefulness, regulatory constraints and recovery requirements.
4. Select hosting model only after total-cost, portability, security and resilience analysis.
5. Establish identity federation, least privilege, secrets management, logging and patch ownership.
6. Test backup restoration, portability/export, failover and exit before production commitment.
7. Track cost by workload and unit of service; set budget alerts and capacity guardrails.

Failure modes include unbounded spend, identity lockout, region outage, API incompatibility, vendor lock-in, orphaned data, misconfigured public access, expired certificates and loss of encryption keys. Cost estimates are uncertain where egress, managed services, support, licensing, labor and data growth are omitted.

## Chapter 162 — Networks, Internet protocols, routing and resilient connectivity

### 162.1 Layered model
Networks move data between endpoints over physical media and logical protocols. Ethernet and Wi-Fi provide local-link technologies; IP provides addressing and routing across networks; TCP offers a reliable ordered byte stream; UDP provides datagrams without TCP's delivery guarantees; DNS maps names to records; TLS protects application sessions when correctly configured. Application protocols define the meaning of messages.

The layered model is a troubleshooting aid, not a guarantee that layers are operationally independent. Misconfiguration in DNS, certificates, routing, MTU, time synchronization or identity can appear to users as an application outage.

### 162.2 Addressing and routing
An IP address identifies a network interface within an addressing context; subnet masks/prefix lengths separate network and host portions. Routers forward packets using routing tables and policy. Address translation, firewalls, VPNs and proxies alter the path and may complicate diagnostics. IPv4 and IPv6 coexist in many environments; migration planning must include address management, DNS, security policy, monitoring and application compatibility.

### 162.3 Throughput, latency and loss
A useful decomposition is:
\[
T_{end-to-end}=T_{serialization}+T_{propagation}+T_{processing}+T_{queueing}
\]
This excludes application computation and may need retransmission and handshake terms added. Bandwidth is a capacity rate; throughput is achieved transfer rate; latency is elapsed time; jitter is latency variation; packet loss is missing traffic. None substitutes for the others.

For a path with independent link availabilities A_i, idealized path availability is the product of each link's availability. Diverse paths improve resilience only when they do not share conduits, power, carriers, routing policy, DNS, identity or other common failure modes.

### 162.4 Practical network assessment
1. Draw physical and logical topology, including carrier, power, wireless, cloud and remote-access dependencies.
2. Inventory addresses, VLANs, routing, DNS, DHCP, certificates, firewalls and critical flows.
3. Define traffic classes and performance requirements for ordinary IT, real-time control and safety-related functions.
4. Measure latency percentiles, jitter, loss, throughput, route changes and congestion during normal and stressed conditions.
5. Validate segmentation and permitted flows against business need.
6. Test alternate connectivity and degraded operation without disrupting safety-critical processes.
7. Maintain configuration backups, change control and contact/escalation paths.

### 162.5 Failure modes and security
Failures include fiber cuts, radio interference, power loss, routing loops, route leaks, DNS poisoning/misconfiguration, expired certificates, MTU black holes, congestion, denial of service and misapplied firewall rules. Controls include network segmentation, strong authentication, encrypted management, secure configuration, patching, logging, monitoring, tested backups and incident response.

Do not assume encryption alone provides endpoint integrity or availability. Do not expose administrative interfaces directly to the public Internet. Remote access to critical systems requires documented authorization, strong authentication, restricted pathways, monitoring and a safe operational fallback.

## Chapter 163 — Cyber-physical systems, embedded control, industrial IoT and OT security

### 163.1 Cyber-physical system model
A cyber-physical system couples computation, communication and physical processes. Sensors measure physical variables; controllers compare measurements with desired states; actuators affect the process; communication links connect local and supervisory functions. Embedded systems may operate under tight timing, energy, environmental and reliability constraints.

Operational technology (OT) includes systems that monitor or cause changes in the physical environment, including industrial control, building automation, transport and infrastructure systems. OT security must account for safety, availability, deterministic behavior, long equipment lifecycles, vendor support and physical consequences.

### 163.2 Feedback control foundations
A simple continuous-time first-order process model is:
\[
\tau\frac{dy(t)}{dt}+y(t)=K u(t)
\]
where y is output, u is input, K is process gain and tau is the time constant. This is an illustrative linear model, not a universal representation. Real processes may be nonlinear, coupled, delayed, constrained or time-varying.

A proportional-integral-derivative (PID) controller combines proportional, integral and derivative action. Poor tuning can cause oscillation, overshoot, actuator saturation or instability. Sensor bias, sampling delay, quantization, communication loss and actuator stiction can undermine apparently correct control logic. Safety instrumented functions require their own lifecycle, independence and validation as applicable; ordinary control logic is not automatically a safety system.

### 163.3 Architecture and dependencies
Document field devices, controllers, supervisory systems, historians, engineering workstations, remote access, identity, time sources, network zones, vendor links and safety systems. Map data flows and trust boundaries. Identify which functions must continue locally if enterprise IT, cloud services or external connectivity fail.

Use defense-in-depth and risk-based segmentation. NIST SP 800-82 Rev. 3 provides OT security guidance that explicitly considers performance, reliability and safety constraints. NIST noted an initial public draft of Rev. 4 on September 21, 2026, with public comments due November 30, 2026; the final Rev. 3 remains the cited final publication unless a later final revision is confirmed.

### 163.4 OT security and operational procedure
A defensible program includes:
- complete and maintained hardware/software/firmware asset inventory;
- network diagrams, zone/conduit definitions and approved communication flows;
- controlled remote access, time-limited authorization and session logging;
- tested backups of controller logic, configurations, recipes and engineering files;
- secure change management and versioned configuration baselines;
- vulnerability assessment that accounts for safety, uptime and vendor support;
- incident response coordinated across IT, OT, safety, operations and vendors;
- recovery exercises and manual fallback plans where feasible.

Never deploy an IT patch, active scan, agent or security control to production OT without a site-specific risk review and approved test/change process. A security action that interrupts a control loop can create physical harm.

### 163.5 Failure modes and safety
Threats include ransomware, credential compromise, supply-chain compromise, unauthorized remote access, insecure engineering workstations, removable media, unsupported components and accidental configuration changes. Physical failures include sensor drift, actuator faults, loss of utilities, communication delay, control-loop instability and common-cause failures.

Controls must prioritize safe state, process hazard analysis, independent protection layers, equipment-specific procedures and authorized personnel. OSHA 29 CFR 1910.147 applies to covered servicing/maintenance where unexpected energization or release of stored energy could cause injury; it requires an energy-control program, procedures, training and periodic inspection. It is not a substitute for electrical, process, pressure-system or sector-specific requirements.

## Applied exercises
1. **Capacity planning:** A service processes 2.4 million requests/day. Calculate average requests/s. Explain why this is insufficient to size infrastructure without peak and latency distributions.
2. **Parallelism:** For f=0.8 parallelizable work and p=4 processors, calculate ideal Amdahl speedup. Identify at least three real-world effects that reduce it.
3. **Availability:** Two nominally 99.9%-available services are placed in parallel. Calculate ideal availability and explain why shared dependencies invalidate the independence assumption.
4. **Network path:** Estimate serialization time for a 12 MB file over a 100 Mbit/s link using decimal MB. Then list protocol and path effects omitted.
5. **OT architecture:** Draw a high-level zone/conduit diagram for a water treatment facility. Mark safety functions, remote access, enterprise boundary, historian, operator stations and recovery dependencies. Do not include real site-sensitive topology.
6. **Incident tabletop:** Simulate loss of enterprise identity and remote vendor access while local process control remains available. Define safe decision authority, communication, evidence preservation and restoration criteria.

## Batch acceptance checklist
- [ ] Workload, capacity, latency and availability calculations state units and assumptions.
- [ ] Distributed-system examples identify partial failure and common-cause risks.
- [ ] Network diagrams distinguish physical topology, logical segmentation and data flows.
- [ ] OT analysis accounts for process safety, uptime and local fallback.
- [ ] Security controls are risk-based and do not assume IT controls can be deployed unchanged to OT.
- [ ] Standards are cited by version and publication status.
- [ ] Any production architecture, control logic or safety function receives qualified specialist review.

## Revision history
- 2026-12-24: Initial new-authored Batch 013 master, Chapters 160–163. No historical recovery claim. PDF rendering, checksum generation, full claim-source mapping and independent technical review remain pending.
