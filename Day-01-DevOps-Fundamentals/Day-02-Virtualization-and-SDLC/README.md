# 🚀 Day 02 - Virtual Machines, Virtual Servers and SDLC

## Learning Objectives

- Understand Virtual Machines and Virtual Servers.
- Understand virtualization and hypervisors.
- Learn the Software Development Life Cycle (SDLC).
- Understand how DevOps improves SDLC.

---

## Topic 1: What is a Virtual Machine (VM)?

### Definition

A Virtual Machine is a software-based computer that uses virtualized hardware resources to run its own operating system and applications.

A single physical server can host multiple virtual machines, each with its own operating system and allocated resources.

### Virtualization Architecture

![Virtualization Architecture](./virtualization-architecture.png)

### Components of a Virtual Machine

| Component | Purpose |
|---|---|
| vCPU | Virtual processing power |
| RAM | Memory allocation |
| Storage | Stores operating system and application data |
| Network | Provides network connectivity |
| Guest OS | Operating system running inside the VM |
| Hypervisor | Creates and manages virtual machines |

### Benefits of Virtualization

1. **Resource Utilization** – Efficient use of physical hardware.
2. **Cost Optimization** – Reduces hardware requirements.
3. **Isolation** – Separates workloads from one another.
4. **Scalability** – Allows flexible resource allocation.
5. **Flexibility** – Supports multiple operating systems.
6. **Faster Provisioning** – Creates virtual machines quickly.

---

## Topic 2: What is a Hypervisor?

A hypervisor is a virtualization layer that creates, runs, and manages virtual machines by allocating physical hardware resources.

### Types of Hypervisors

![Types of Hypervisors](./hypervisor-types.png)

### Type 1 - Bare Metal Hypervisor

Runs directly on physical hardware without requiring a conventional host operating system.

**Examples:**

- VMware ESXi
- Microsoft Hyper-V
- Xen

### Type 2 - Hosted Hypervisor

Runs on top of an existing host operating system.

**Examples:**

- Oracle VirtualBox
- VMware Workstation

### Type 1 vs Type 2 Hypervisor

| Type 1 | Type 2 |
|---|---|
| Runs directly on hardware | Runs on a host operating system |
| Common in enterprise environments | Common in personal and testing environments |
| Generally lower overhead | Additional host OS overhead |
| VMware ESXi, Xen | VirtualBox, VMware Workstation |

---

## Topic 3: What is a Virtual Server?

A Virtual Server is a server environment running on virtualized infrastructure.

It performs server-related tasks such as hosting websites, applications, databases, and backend services.

A virtual machine becomes a virtual server when it is used to provide server functionality.

### Real-World Examples

- Amazon EC2 instances
- Azure Virtual Machines
- Google Compute Engine instances

### Physical Server vs Virtual Server

| Physical Server | Virtual Server |
|---|---|
| Dedicated physical hardware | Virtualized hardware resources |
| Requires hardware provisioning | Can be provisioned quickly |
| Typically higher upfront cost | Flexible pricing and allocation |
| Hardware upgrades may be required | Resources can often be resized |
| Physical isolation | Virtualization-based isolation |

### Why DevOps Engineers Use Virtual Servers

- Hosting applications
- Creating development and testing environments
- Running CI/CD agents
- Installing DevOps tools
- Running Docker containers
- Managing cloud infrastructure

---

## Topic 4: What is SDLC?

### Definition

SDLC stands for Software Development Life Cycle.

It is a structured process followed by software teams to plan, design, develop, test, deploy, and maintain software applications.

The primary objective of SDLC is to deliver quality software that meets business and customer requirements.

### SDLC Architecture

![SDLC Lifecycle](./sdlc-lifecycle.png)

### Seven Phases of SDLC

| Phase | Explanation |
|---|---|
| Planning | Define project objectives, scope and feasibility |
| Requirement Analysis | Understand business and customer requirements |
| Design | Prepare application and system architecture |
| Development | Write and implement application code |
| Testing | Identify defects and validate functionality |
| Deployment | Release the application to the target environment |
| Maintenance | Monitor, troubleshoot and improve the application |

These phases can be iterative depending on the development methodology.

### Common SDLC Models

| Model | Description |
|---|---|
| Waterfall | Sequential development approach |
| Agile | Iterative and incremental development |
| Spiral | Risk-driven iterative development |
| V-Model | Development phases aligned with testing activities |

---

## Topic 5: Challenges in Traditional Software Delivery

Traditional software delivery approaches can face the following challenges:

1. Communication gaps between teams.
2. Manual build and deployment processes.
3. Delayed feedback.
4. Longer release cycles.
5. Inconsistent development and production environments.
6. Difficult troubleshooting.
7. Manual infrastructure provisioning.

---

## Topic 6: How Does DevOps Improve SDLC?

DevOps improves SDLC by introducing automation, collaboration, continuous integration, continuous delivery, and continuous monitoring throughout the software development process.

![SDLC with DevOps](./sdlc-with-devops.png)

### Traditional Approach vs DevOps Approach

| Traditional Approach | DevOps Approach |
|---|---|
| Separate development and operations teams | Collaborative teams |
| Manual builds | Automated builds |
| Manual testing | Automated testing |
| Manual deployments | Automated deployments |
| Infrequent releases | Frequent releases |
| Delayed feedback | Continuous feedback |
| Manual infrastructure provisioning | Infrastructure as Code |
| Reactive monitoring | Continuous monitoring |

### DevOps Practices That Improve SDLC

1. **Continuous Integration (CI)** – Frequently integrate code changes and automatically build and test them.
2. **Continuous Delivery (CD)** – Keep software ready for release through automated processes.
3. **Continuous Deployment** – Automatically deploy changes that pass all required checks.
4. **Infrastructure as Code (IaC)** – Provision and manage infrastructure using code.
5. **Continuous Monitoring** – Monitor application and infrastructure health.
6. **Continuous Feedback** – Collect feedback and improve software quality.

### Tools Used Across SDLC

| Stage | Example Tools |
|---|---|
| Planning | Jira |
| Development | Git, GitHub |
| Build | Maven, Gradle |
| Testing | JUnit, Selenium |
| CI/CD | Jenkins, GitHub Actions |
| Infrastructure | Terraform |
| Configuration Management | Ansible |
| Deployment | Docker, Kubernetes |
| Monitoring | Prometheus, Grafana |

---

## Topic 7: Interview Questions and Answers

### Q1. What is a Virtual Machine?

A Virtual Machine is a software-based computer that runs its own operating system and applications using virtualized hardware resources.

### Q2. What is Virtualization?

Virtualization is the process of creating virtual versions of computing resources such as servers, storage, and networks.

### Q3. What is a Hypervisor?

A hypervisor is a virtualization layer that creates and manages virtual machines by allocating physical hardware resources.

### Q4. What is the difference between Type 1 and Type 2 Hypervisors?

Type 1 hypervisors run directly on physical hardware, whereas Type 2 hypervisors run on top of a host operating system.

### Q5. What is SDLC?

SDLC is a structured process used to plan, design, develop, test, deploy, and maintain software applications.

### Q6. How does DevOps improve SDLC?

DevOps improves SDLC through automation, CI/CD, collaboration, Infrastructure as Code, continuous monitoring, and continuous feedback.

### Q7. What is the difference between Agile and DevOps?

Agile focuses on iterative software development and customer feedback, while DevOps focuses on collaboration, automation, software delivery, and operations.

Both practices complement each other.

---

## Key Takeaways

- Virtualization enables efficient utilization of physical hardware.
- Hypervisors create and manage virtual machines.
- Virtual servers provide flexible and scalable infrastructure.
- SDLC provides a structured approach to software development.
- DevOps improves software delivery through automation and collaboration.
- CI/CD reduces manual effort and improves release efficiency.

---

## Learning Resources

- Abhishek Veeramalla - DevOps YouTube Series
- [AWS - What is Virtualization?](https://aws.amazon.com/what-is/virtualization/)
- [AWS - What is SDLC?](https://aws.amazon.com/what-is/sdlc/)

---

**Learning | Practicing | Sharing 🚀**
