# Virtualization
Topics covered in Lecture 2

Virtualization is a way of making one physical resource act like several separate ones, or several resources act like one, by putting a layer of software between the hardware and whatever uses it. The most common form is running multiple "virtual machines" (VMs) on one physical computer

## 1. How it works

A piece of software called a **hypervisor** sits between the physical hardware (CPU, RAM, disk, network card) and the operating systems running on top. It slices up the hardware and hands each VM a share that looks like a complete, private computer. Each VM runs its own operating system and believes it has the machine to itself. The hypervisor keeps them isolated from one another and schedules their access to the real hardware.

Modern CPUs have built-in support for this (Intel VT-x, AMD-V), so most VM instructions run directly on the processor at near-native speed. The hypervisor only steps in when a VM tries to do something privileged, like touching hardware.

## 2. Two main types of hypervisor

- **Type 1 (bare metal)** runs directly on the hardware, with no host OS underneath.
  Examples are VMware ESXi, Microsoft Hyper-V, and KVM. This is what data centers and cloud providers use.
- **Type 2 (hosted)** runs on an ordinary application on top of your normal OS. Examples are VirtualBox, VMware Workstation, and Parallels. This is what people typically use on a laptop or desktop.

### Why it's useful

- **Consolidation:** many lightly used servers can share one physical machine instead of each sitting mostly idle.
- **Isolation:** if one VM crashes or gets compromised, the others aren't directly affected.
- **Flexibility:** you can snapshot, clone, move, or delete a whole "computer" as if it were a file.
- **Safe experimentation:** you can try another OS, test risky software, or build a multi-machine network on a single laptop.
- **The foundation of cloud computing:** renting a "server" from AWS, Azure, or Google Cloud usually means renting a VM.

### Related Ideas

- **Containers** (Docker, for example) are a lighter relative. instead of virtualizing hardware and running a full OS per instance, they share the host's kernel and isolate less strongly than VMs.
- **Other kinds of virtualization** follow the same principle: storage virtualization (many disks appear as one volume), network virtualization (virtual switches, VLANs, and VPNs), and desktop virtualization (a remote desktop running in a data center).

In short, virtualization decouples what software *thinks* it's running on from the physical hardware actually underneath. That makes hardware easier to share, move, and manage.


## 3. Security Risks and Challenges of Virtualization

Virtualization adds isolation, but it also adds a new layer of software that has to be trusted, and it concentrates many systems onto shared hardware. The risks fall into a few groups.

### 1. Attacks on the hypervisor
- **VM escape:** a bug in the hypervisor or its device emulation lets code in one VM break out and run on the host, and from there reach every other VM. Real examples include VENOM (a virtual floppy controller flaw in QEMU) and several VMware and Hyper-V escapes found at hacking competitions. These are rate but severe.
- **Single point of failure:** the hypervisor has full control of every guest, so compromising it compromises everything on it. Thismakes it a very attractive target.
- **Hyperjacking:** an attacker installs a malicious hypervisor beneath the running OS (a "blue pill" style rootkit), which the OS cannot detect from the inside.

### 2. Isolation and side-channel weaknesses
- **Shared hardware leaks:** VMs on the same CPU share caches, memory buses, and branch predictors. Attacks like Spectre, Meltdown, L1TF, and cache-timing attacks can let a malicious VM infer data from a neightbor, which is a serious concern in multi-tenant clouds.
- **Resource contention and "noisy neighbor" attacks:** one VM can starve others of CPU, memory, or I/O, which amounts to Denial of Service.
- **Memory deduplication and ballooning:** these efficiency features can leak information or be abused if not configured carefully.

### 3. Management plane risks
- **Powerful admin interfaces:** consoles like vCenter or cloud APIs can create, clone, snapshot, or delete any VM. Stolen admin credentials or a weak management network give an attacker control of the whole environment.
- **Misconfiguration:** this is the most common real-world cause of problems. Examples are overly permissive roles, exposed management ports, and default credentials.
- **Insider theat:** a virtualization admin can copy a VM's disk and memory without ever logging into the guest.

### 4. VM sprawl and lifecycle problems
- **Unpatched and forgotten VMs:** VMs are easy to create, so old, unmonitored ones pile up without outdated software.
- **Offline and dormant VMs:** a VM that is powered off or restored from an old snapshot can come back up missing months of security patches.
- **Snapshots and images:** these contain full disk and often memory contents, including keys, passwords, and sensitive data. I they are stored or shared carelessly, they leak everything. Restoring a snapshot can also reuse random-number state or undo security changes.
- **Cloned VMs:** duplicated may share identical SSH host keys, machine IDs, or certificates.

### 5. Network visibility and segmentation
- **Blind spots:** traffic between VMs on the same host often travels over a virtual switch and never reaches physical firewalls or IDS sensors, so traditional perimeter monitoring doesn't see it.
- **Lateral movement:** if virtual networks are flat or poorly segmented, an attacker who compromises one VM can reach the others easily.
- **Virtual switch attacks:** VLAN hopping, MAC spoofing, and ARP poisoning still apply in virtual networks.

### 6. Operational and compliance challenges
- **Mixed trust levels:** putting high-security and low-security workloads on the same host weakens your isolation guarantees and can violate compliance requirements (PCI-DSS, HIPAA).
- **Seperation of duties:** it's hard to define who may manage the hypervisor versus the guests.
- **Auditing and forensics:** VMs are ephemeral, so logs and evidence can vanish when a VM is deleted. Incident response needs to capture memory and disk state before that happens.
- **Guest tools and drivers:** the integration software (such as VMware Tools or VirtualBox Guest Additions) runs with high privilege and is itself an attack surface.

### Common Mitigations
- Keep the hypervisor, firmware, and guest tools patched.
- Minimize the hypervisor's attack surface by disabling unused virtual devices and services.
- Put management interfaces on an isolated network, with MFA and role-based access control.
- Segment virtual networks, using micro-segmentation and virtual firewalls.
- Don't mix trust levels on the same host, and consider dedicated hosts for sensitive workloads.
- Encrypt VM disks, snapshots, and live migration traffic.
- Use hardware-based protections such as Secure Boot, TPM, and confidential computing (AMD SEV, Intel TDX), which encrypt VM memory even from the hypervisor.
- Track the VM inventory, remove unused VMs, and log all management actions.
- Apply the CPU microcode and side-channel mitigations, accepting the performance cost where needed.

## Further Studies (Q&A)

- **Side channels and shared hardware**
Meltdown breaks user/kernel isolation: speculative execution reads privileged kernel memory before the permission check lands, and the result leaks via a cache-timing side channel. Spectre is broader - it tricks any process into speculatively touching secret data, leaked the same way, and is harder to patch since it abuses speculation itself rather than one bypass. Downfall is newer (2023): a memory optimization feature in Intel chips - the "gather" instruction — leaks data during speculative execution, via a buffer shared across sibling CPU threads, letting one process read another's data (AES keys included) on the same physical core. All three defeat VM isolation the same way: the hypervisor isolates VMs in software, but these leaks happen in shared CPU hardware state underneath that layer. 
[techtarget](https://www.techtarget.com/cybersecurity/news/366547448/Google-unveils-Downfall-attacks-vulnerability-in-Intel-chips?amp=1)
[techrepublic](https://www.techrepublic.com/es/article/intel-downfall-bug/)

 - **Can you trust a container image?**
An image can be poisoned before you ever pull it: a malicious/typosquatted public image, a compromised upstream base image, or a tampered build pipeline. Provenance proves how it was built, not whether the inputs were already bad. Signatures stop tampering after signing, not before. Pinning to a digest locks in whatever you already approved — good or bad. Scanning catches known CVEs/malware signatures, not zero-days or custom backdoors. None of the four catch runtime misconfiguration (excess privileges, mounted host paths) — that's separate hardening (CIS Docker Benchmark territory).


