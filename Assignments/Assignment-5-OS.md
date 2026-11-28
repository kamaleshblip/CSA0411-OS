# Assignment 5 – Operating Systems

> Text-extracted version of the original uploaded DOCX. Page breaks are marked where available. Embedded images/formatting may not be represented.

<PARSED TEXT FOR PAGE: 1 / 26>
                              OPERATING SYSTEMS
                               ASSIGNMENT 5 – CO5
         LINUX, CONTAINERS AND VIRTUALISATION FOR
                   EFFICIENT OPERATIONS

Name                      Kamalesh K
Register Number           192525232
Course                    Operating Systems (CSA04)
Course Outcome            CO5 – Analyse the components and functionalities of Linux operating
                          systems and virtualisation environments to enhance their operational
                          efficiency
Nature of Assignment      Individual (One Week), Total Marks: 50 (Part A Design 25, Part B
                          Implementation 25)
Bloom’s Level             K5 – Evaluate
Linux used                Ubuntu 24.04 LTS, 1 vCPU, 4 GB RAM virtual machine; Python 3.12,
                          Flask 3.1, gunicorn 23, Nginx 1.24, Apache Bench 2.3
Compiler                  gcc 13.3.0 (no C program is required in this assignment)
GitHub Repository         CSA04-192511406-Assignment5 (link:
                                                          )

Case study. The university result portal (a Python web application and a database) normally serves
a few hundred users a day, but on result day 150,000 students log in within two hours. It now runs
on one physical Linux server that crashes on result day. The university has a small private server
room and a public-cloud account. Key question: how should the service be deployed on Linux,
virtual machines and containers so that it runs efficiently, scales with demand and recovers from
failure?
Workflow followed: Understand → Design → Deploy → Load → Measure → Interpret →
Decide. Values marked measured were produced by commands run on the Ubuntu server above;
values marked typical are published or commonly observed figures and are not my own
measurements; cells shown as            are to be filled from the Docker, VM and Kubernetes
runs on the machine that supports them.
<PARSED TEXT FOR PAGE: 2 / 26>
PART A – DESIGN (25 Marks)
TASK A1 – EVALUATE THE LINUX SYSTEM COMPONENTS (7
Marks)
A1.1 – Linux Architecture (2 Marks)
  +--------------------------------------------------------------+
  | Applications: Python portal, gunicorn, Nginx, database       |
  +--------------------------------------------------------------+
  | Shell and utilities: bash, ps, top, grep, awk, systemctl     |
  +--------------------------------------------------------------+
  | System libraries: glibc (wrappers for system calls)          |
  +================== system-call interface =====================+
  | KERNEL: process scheduler | memory manager | VFS + file      |
  |          systems | device drivers | TCP/IP network stack     |
  +--------------------------------------------------------------+
  | Hardware: CPU, RAM, disks, network card                      |
  +--------------------------------------------------------------+

Component                Role
Kernel                   Monolithic kernel with loadable modules. Runs in privileged mode, owns
                         the hardware and enforces protection between processes.
System libraries         glibc and others give programs a normal function interface (open, read,
                         malloc) and turn it into system calls.
Shell and utilities      bash reads commands and starts programs; utilities such as ls, grep, awk, ps
                         and systemctl are ordinary user-mode programs.

Kernel resource       How the kernel manages it
Processes             Each process or thread is a task with its own state; created by fork/clone and
                      exec; the scheduler decides which task runs on which CPU; signals and wait
                      handle events and termination.
Memory                Virtual memory: every process has its own address space mapped by page
                      tables to physical frames; pages are loaded on demand, shared (copy-on-write
                      after fork), cached, and swapped out under pressure.
Files                 The VFS gives one interface (open, read, write) to every file system; inodes
                      and directory entries describe files; the page cache buffers data.
Devices               Drivers expose devices as files in /dev (block and character devices); interrupts
                      signal completion; the block layer queues and schedules disk I/O.
Network               Sockets over the TCP/IP stack; netfilter (iptables/nftables) filters packets;
                      network namespaces allow separate stacks for containers.

A1.2 – Process and Memory Management in Linux (3 Marks)
Completely Fair Scheduler (CFS). Each runnable task has a virtual runtime (vruntime), the CPU
time it has used scaled by its weight (set by its nice value). Runnable tasks are kept in a red-black
tree ordered by vruntime, and the scheduler always runs the task with the smallest value (the
leftmost node). Insertion is O(log n) and selecting the next task is O(1). A task with higher weight
accumulates vruntime more slowly, so it receives a larger CPU share; the time slice is a share of a
target latency of a few milliseconds. (Kernels from 6.6 onwards replace CFS with the EEVDF
scheduler, which keeps the same fairness idea.)
<PARSED TEXT FOR PAGE: 3 / 26>
Evaluation for the portal. Fair sharing suits many short request-handling processes, no process
starves, and cgroup CPU limits plug into the same mechanism (this is how container CPU limits
work). Weaknesses: it gives no hard real-time guarantee, and when hundreds of runnable tasks
compete, each gets a smaller slice, so latency grows with load (confirmed in Task B1 where the
run queue and context switches rise under load).
Page cache and swapping. The page cache keeps recently read file pages and delays writes (write-
back) in spare RAM, so repeated reads of portal files and database pages avoid the disk; it appears
as buff/cache in free and is released automatically when programs need memory. When RAM is
short, the kernel evicts cache first and then moves rarely used anonymous pages to swap (controlled
by vm.swappiness). Swapping heavily (thrashing) makes a server slow, and when memory is
exhausted the OOM killer ends a process. For result day, the portal must therefore be sized to fit in
RAM, with limits per service.
/proc and /sys. These are virtual file systems built by the kernel in memory (no disk space): /proc
shows processes and kernel state (/proc/meminfo, /proc/loadavg, /proc/<pid>/status, /proc/sys
tunables) and /sys shows devices and drivers (/sys/block/vda/queue/scheduler, /sys/class/net).
Tools such as ps, top and free only read these files, so a script can observe the system without
special tools; writing to some files (for example with sysctl) changes kernel settings.

A1.3 – Linux File System and Permissions (2 Marks)
Directory         Contents                         Directory          Contents
/                 Root of the single tree          /var/log           Logs (nginx, journal)
/bin, /usr/bin    Commands                         /home              User home directories
/etc              Configuration files              /opt               Add-on applications (portal)
/dev              Device files                     /proc, /sys        Virtual kernel file systems
/tmp              Temporary files                  /boot              Kernel and boot loader

VFS. The virtual file system is a kernel layer defining common objects (superblock, inode,
directory entry, open file) and operations. Each real file system (ext4, XFS, NFS, procfs) supplies
its own implementation, so a program uses the same system calls on all of them and several file
systems are joined into one tree by mounting.
Permissions. Every file has an owner, a group and a mode: read (4), write (2), execute (1) for
owner, group and others; for example 750 = rwxr-x---. setuid (4000) makes a program run with its
owner’s rights (for example /usr/bin/passwd) and setgid (2000) with the group’s; the sticky bit on
/tmp stops users deleting other users’ files. sudo lets named users run specific commands as root
according to /etc/sudoers and logs each use, so nobody needs to log in as root. For the portal: code
owned by portal:portal with mode 750, the secrets file mode 600, and administrators in the sudo
group.

Alternative Concept and Complexity Analysis – Windows Server
Criterion            Linux (Ubuntu Server)                    Windows Server
Memory used by       Measured idle: about 200–310 MB          Typical: 2 GB minimum for the
the base system      used of 4 GB (free, Task B1)             Desktop Experience edition (about 0.5
                                                              GB for Server Core); idle use is usually
                                                              1–2 GB
<PARSED TEXT FOR PAGE: 4 / 26>
Criterion           Linux (Ubuntu Server)                 Windows Server
Disk used by the    Typical: 2–4 GB for a minimal         Typical: 32 GB minimum
base system         server install                        recommended; installation takes 10–15
                                                          GB or more
Time to automate    Text files, bash, cron and SSH;       PowerShell and Task Scheduler:
administration      every task can be a script (the B1    equally scriptable, but GUI-centred
                    scripts took minutes to write)        tasks and remote management need
                                                          more set-up; learning cost is similar
Licence cost per    No licence for Ubuntu (optional       Per-core licence plus client-access
server              paid support)                         licences (roughly USD 1,000 or more
                                                          for a 16-core Standard licence; check
                                                          current prices)

Complexity. Both use O(1) scheduling decisions per tick and per-process memory; the difference
is a constant: Linux’s smaller base footprint leaves more RAM for the portal (per server about
1–2 GB more) and removes the licence from the cost of every extra server, which matters when 6
or more servers are needed on result day. Windows would be chosen only if the portal needed
.NET/IIS-specific components.

TASK A2 – DESIGN THE SYSTEM ADMINISTRATION (5
Marks)
A2.1 – Users, Services and Logs (2 Marks)
Item                Design
Accounts            portal: system account, no login shell, runs the application; deploy:
                    administrator with SSH key and sudo; dbadmin: database administration;
                    auditor: read-only access to logs
Groups              portal (application files), admins (sudo), logreaders (read /var/log/nginx and
                    /var/log/portal)
systemd services    result-portal.service (gunicorn, User=portal, Restart=on-failure),
                    nginx.service, postgresql.service; enabled at boot with systemctl enable
Log monitoring      Application and systemd logs through journalctl -u result-portal; Nginx
                    access and error logs; logrotate weekly with 8 copies compressed; alerts
                    when the share of 5xx responses or disk use exceeds a threshold (scripts in
                    Task B1)

 [Unit]
 Description=University Result Portal (gunicorn)
 After=network.target

 [Service]
 User=portal
 Group=portal
 WorkingDirectory=/opt/result-portal
 ExecStart=/usr/local/bin/gunicorn --bind 127.0.0.1:8000 --workers 2 app:app
 Restart=on-failure
 RestartSec=2
 NoNewPrivileges=true

 [Install]
<PARSED TEXT FOR PAGE: 5 / 26>
WantedBy=multi-user.target
<PARSED TEXT FOR PAGE: 6 / 26>
A2.2 – Networking Services (2 Marks)
Item                 Design
IP addressing        Private subnet 10.10.0.0/24 with static addresses (netplan): Nginx proxy
                     10.10.0.10, portal 10.10.0.11, database 10.10.0.12; only the proxy has a
                     public address
DNS                  A record result.simats.example → public address of the proxy (short TTL of
                     300 s so traffic can be moved to the cloud on result day); internal names for
                     the database
Reverse proxy        Nginx terminates HTTPS and forwards to gunicorn on 127.0.0.1:8000 with
                     X-Real-IP and X-Forwarded-For headers; it can also cache static files and
                     rate-limit
Firewall (ufw)       ufw default deny incoming; ufw allow 22/tcp (SSH, optionally from the
                     admin subnet only); ufw allow 80/tcp; ufw allow 443/tcp; ufw enable. The
                     database port 5432 is open only to 10.10.0.11
SSH with keys        ssh-keygen -t ed25519; ssh-copy-id deploy@server; in sshd_config set
                     PasswordAuthentication no, PermitRootLogin no, AllowUsers deploy

A2.3 – Automation (1 Mark)
Routine task                                Script                        Schedule (cron)
Hourly log summary (status codes, busiest summarise_log.sh                0****
client)
Daily log analysis and report               log_analysis.sh               50***
Disk-space alert at 80%                     disk_alert.sh                 */15 * * * *
Backup of application and database dump     tar / pg_dump                 30 2 * * *
Log rotation                                logrotate (system cron)       daily
Security updates                            unattended-upgrades           daily

Alternative Concept and Complexity Analysis – Ansible
Solution. Describe the desired state in YAML (a playbook) and let Ansible apply it over SSH to
every server in an inventory. Tasks are idempotent: running them again changes only what differs.
 ALGORITHM ConfigureServers(servers, playbook, forks)
 INPUT: list of servers, ordered list of tasks, number of parallel connections
 OUTPUT: every server in the desired state
 BEGIN
     FOR EACH batch of up to forks servers DO IN PARALLEL
         FOR EACH task in playbook
             IF current state of server differs from the desired state THEN
                 APPLY task to server
             END IF
         END FOR
     END FOR
 END

Criterion             Hand-written shell scripts              Ansible
Time to set up 1      About 30–60 min to write and test,      About 1–2 h the first time (inventory,
server                then minutes to run                     playbook, roles), then minutes to run
Criterion             Hand-written shell scripts              Ansible
<PARSED TEXT FOR PAGE: 7 / 26>
Time to set up 20     Run on each server in turn (or loop     Parallel with forks (default 5): about
servers               over ssh): about 20 × the                 20/5 = 4 rounds, O(n/f); the
                      single-server run, O(n)                 playbook is unchanged
Risk of differences   High: a script is run once, edited by Low: idempotent tasks and one
between servers       hand later, and re-running may break source of truth; drift is detected by
                      things                                running with --check
Effort to learn and   Low to learn (bash); grows with         Higher to learn (YAML, modules,
maintain              every special case                      roles), but maintenance stays flat as
                                                              servers increase

Conclusion: shell scripts are enough for one server; from about 3–5 servers Ansible pays back its
learning cost. Both need O(n) work in total, but Ansible’s wall-clock time is O(n/f) and its space
on the control machine is O(n) for the inventory.

TASK A3 – EVALUATE VIRTUALISATION (5 Marks)
A3.1 – Hypervisors (3 Marks)
Topic                 Explanation
Type-1 (bare-metal) Runs directly on the hardware and schedules the virtual machines (VMs)
                    itself: KVM (turns the Linux kernel into a hypervisor), VMware ESXi, Xen,
                    Hyper-V. Best performance and used in data centres.
Type-2 (hosted)       An application on a normal operating system: VirtualBox, VMware
                      Workstation. Each guest request goes through the host OS, so there is more
                      overhead; used on desktops and for testing.
Full virtualisation   The guest OS is unmodified and believes it has real hardware. Privileged
                      instructions are trapped and emulated (binary translation, or hardware
                      assistance).
Para-virtualisation   The guest is modified (or has special drivers such as virtio) and calls the
                      hypervisor directly (hypercalls), avoiding costly emulation; faster I/O.
Hardware support      Intel VT-x and AMD-V add a mode for the hypervisor (VM entry/exit) so
                      guest kernels run at full speed; EPT/NPT give hardware-assisted nested page
                      tables for memory; VT-d/IOMMU protects and assigns devices. Check with:
                      grep -E 'vmx|svm' /proc/cpuinfo.

A3.2 – Benefits and Costs (2 Marks)
Benefit for the university                        Cost
Isolation: portal, LMS and exam system in         CPU overhead: typically a few percent with
separate VMs; a crash or compromise stays         VT-x/AMD-V; more for I/O without virtio
inside one VM
Consolidation: many lightly used servers on       Memory per VM: each guest has its own kernel
one host, raising utilisation from about 10–15%   and OS: typically 0.5–2 GB before the
to 60% or more                                    application starts
Snapshots: save VM state before an upgrade        Disk: a VM image is several GB; snapshots
and roll back in minutes                          grow with changes
Benefit for the university                        Cost
Live migration: move a running VM to another Licences and management: commercial
<PARSED TEXT FOR PAGE: 8 / 26>
host for maintenance or after a hardware          hypervisors (ESXi) and guest OS licences cost
warning                                           money; KVM is free but needs skilled
                                                  administration

Alternative Concept and Complexity Analysis – Type-2 Hypervisor
(VirtualBox)
Criterion             Type-1 (KVM)                        Type-2 (VirtualBox)
CPU-bound work        Close to native, about 2–5%         Also close to native with VT-x (about
(typical)             overhead                            3–8%), but the host scheduler competes
                                                          with host programs
I/O-bound work        Small overhead with virtio drivers Larger overhead: device emulation plus
(typical)                                                the host file cache; often 10–30% lower
                                                         throughput
Memory used by the Minimal host (about 0.3–0.5 GB) Full desktop or server OS: about 1–2
host OS                                            GB, unavailable to VMs
Suitability for       Yes: live migration, high           No: designed for desktops, no live
production            availability, management tools      migration or clustering, host updates
                                                          reboot all VMs

Figures in this table are typical values; a hands-on check is to run the Task B3 load test inside a
KVM and a VirtualBox guest and compare requests per second. Conclusion: type-2 is acceptable
for the student’s laboratory but the production portal needs a type-1 hypervisor.

TASK A4 – EVALUATE CONTAINERISATION (4 Marks)
A4.1 – How Containers Work (2 Marks)
A container is an ordinary Linux process (or group of processes) on the shared host kernel, given
its own view of the system by namespaces and limited by control groups (cgroups).
Namespace              What is isolated
pid                    Process numbers: the first process inside is PID 1 and cannot see host
                       processes
net                    Network interfaces, IP addresses, routing table and ports
mnt                    Mount points: the container sees its own root file system
uts                    Host name and domain name
ipc, user, cgroup      System V IPC and message queues; user and group IDs (root inside ≠ root
                       outside); cgroup view

cgroups limit and account for resources: CPU (cpu.max, shares), memory (memory.max;
exceeding it triggers the OOM killer for that group only), block I/O and number of processes.
Namespaces control what a process sees; cgroups control what it can use.
Demonstration run on the Linux server (the sandbox kernel allowed namespaces; cgroup
controllers were not exposed there, so docker --cpus/--memory limits must be shown on a Docker
host):
<PARSED TEXT FOR PAGE: 9 / 26>
 $ unshare --pid --fork --mount-proc ps -e       # new PID namespace
     PID TTY          TIME CMD
       1 ?        00:00:00 ps

 $ unshare --uts hostname container1 ; hostname         # UTS namespace
 inside: container1
 outside: vm

 $ ls -l /proc/self/ns | head
 cgroup -> cgroup:[4026531835]
 ipc -> ipc:[4026531839]
 mnt -> mnt:[4026531832]
 net -> net:[4026531833]
 pid -> pid:[4026531836]
 pid_for_children -> pid:[4026531836]
 time -> time:[4026531834]
 time_for_children -> time:[4026531834]
 user -> user:[4026531837]
 uts -> uts:[4026531838]

 $ cat /sys/fs/cgroup/cgroup.controllers
 cat: /sys/fs/cgroup/cgroup.controllers: No such file or directory

A new PID namespace shows only its own process as PID 1, and a new UTS namespace can change
the host name without changing the host’s name: this isolation is what Docker automates.
Image layers. A container image is a stack of read-only layers, one per Dockerfile instruction
(FROM, COPY, RUN …), combined by a union file system (overlayfs); a thin writable layer is
added when the container runs (copy-on-write). Layers are identified by hashes, so unchanged
layers are cached and shared between images, which makes rebuilds and downloads fast. Putting
requirements.txt before the application code means that the slow pip layer is rebuilt only when
dependencies change.

A4.2 – Containers versus Virtual Machines (2 Marks)
Criterion           Container                              Virtual machine
Start-up time       Typically under 1–2 seconds (starts a Typically 20–60 seconds or more
                    process)                              (boots a guest OS)
Memory use          Application only: tens of MB, kernel   Guest OS plus application: 0.5–2 GB
                    shared                                 each
Isolation and       Shared kernel: a kernel vulnerability Separate kernel per VM: stronger
security            can expose all containers; reduced by isolation, a smaller attack surface
                    non-root users, seccomp, read-only    between guests
                    file systems
Portability         Same image runs on laptop, server      Large images, tied to the hypervisor
                    and cloud                              format

Decision for the portal: run the stateless web tier (Flask + gunicorn) in containers, because it
must scale from 3 to many copies in seconds on result day; run the database in a VM or as a
managed cloud database, because it is stateful, needs strong isolation and dedicated memory; run
the containers themselves on hosts that are VMs or physical servers.

Alternative Concept and Complexity Analysis – Portal and Database each in a
VM
<PARSED TEXT FOR PAGE: 10 / 26>
Criterion             Containers                               One VM per component
Start-up time        Seconds; 6 new copies ready in well       Minutes: a VM boot (20–60 s) plus
(minutes vs seconds) under a minute                            service start; with auto-scaling 2–5
                                                               min
Memory per instance About 30–100 MB (measured RSS of Guest OS 0.5–1 GB + the same
                    the portal on bare metal: 76.6 MB for application: about 5–10 times more
                    the master and two workers)
Strength of isolation Process-level isolation on a shared      Hardware-level isolation; one guest
                      kernel                                   kernel failure does not affect others

Complexity. n instances need O(n·A) memory in containers (A = application size) but O(n·(A +
G)) in VMs (G = guest OS size), and start-up of n instances takes O(1) parallel time for both, with a
much larger constant for VMs. Use VMs where isolation matters most (database) and containers
where scale matters most (web tier).

TASK A5 – DESIGN THE CLOUD DEPLOYMENT AND
ORCHESTRATION (4 Marks)
A5.1 – Cloud Set-up (2 Marks)
Model        You manage                Provider manages               Example for the portal
IaaS         OS, runtime,              Hardware, network,             Virtual machines running
             application, data         virtualisation                 Linux, Nginx and the portal
PaaS         Application and data      OS, runtime, scaling,          Managed Kubernetes,
                                       patches                        managed database, app
                                                                      platform
SaaS         Only use and settings     Everything else                A hosted exam or LMS
                                                                      product

  Students --> DNS --> CDN/Load balancer (HTTPS)
                          |
           +--------------+---------------+
           | Managed Kubernetes (3 to 6+ nodes, autoscaling) |
           |   portal pods (3 to 12, HPA)   Nginx ingress       |
           +--------------+---------------+
                          |
           Managed PostgreSQL (primary + standby in another zone, daily backups)
           Object storage for result PDFs, central logs and metrics

Choice: a managed Kubernetes service (instead of hand-managed virtual machines) because it
provides self-healing and autoscaling; a managed load balancer that sends traffic only to pods
passing the readiness check; and a managed database with a standby copy in another zone, so the
database is not a single point of failure.

A5.2 – Kubernetes (2 Marks)
Concept                Meaning and effect on the portal
Pod                    Smallest unit: one or more containers sharing network and storage. One
                       portal container per pod.
Deployment             Declares the desired state (image, replicas, update strategy); creates a
                       ReplicaSet; supports rolling updates and rollback.
<PARSED TEXT FOR PAGE: 11 / 26>
Concept                 Meaning and effect on the portal
Replicas                Number of identical pods. If a pod or node fails, the ReplicaSet creates a
                        new pod so the count returns to 3.
Service                 Stable IP and DNS name that load-balances over the pods selected by label
                        app: result-portal; readiness probe removes pods that are not ready.
Requests and limits     Request = amount reserved, used by the scheduler to place the pod (250m
                        CPU, 256Mi). Limit = maximum allowed: CPU above the limit is throttled;
                        memory above it kills the container (OOMKilled).
Horizontal Pod          Adds or removes pods to keep the average CPU near a target: desired =
Autoscaler                current × (measured / target) . Example: 3 pods at 90% CPU with a
                        target of 60% → 3 × 90/60 = 5 pods.

Scaling and recovery. On result day the HPA raises the replicas from 3 towards 6 (or more) as
CPU rises, and lowers them afterwards, so capacity follows demand. When a pod crashes or its
node fails, the Deployment controller replaces it automatically within seconds to a minute, and the
Service sends no requests to it until it is ready.

Alternative Concept and Complexity Analysis – Fixed Virtual Machines
Solution. Buy fixed capacity for the peak: using the Task B4.2 estimate, 6 virtual machines running
all year. Prices are assumptions for illustration: USD 0.10 per hour per 2-vCPU VM.
Criterion               Fixed VMs sized for result day          Kubernetes with autoscaler
Response time on        Good if the estimate is right; if       A few minutes of slower responses
result day              demand exceeds capacity there is no     while pods (seconds) and nodes
                        extra capacity and response times       (minutes) are added, then the target
                        grow quickly                            load is met
Resources idle on the 6 VMs always on; with a few           Runs 1–3 small pods most days;
other 364 days        hundred users per day, utilisation is extra capacity exists only for hours
                      under 1%, so about 99% of capacity
                      is idle
Cost per year           6 × 24 × 365 × 0.10 = USD 5,256         1 VM-equivalent all year (876) + 5
(illustrative)                                                  extra VMs × 8 h × 2 result days ×
                                                                0.10 = 8 ≈ USD 884, plus the
                                                                control-plane fee

Complexity: fixed capacity costs O(P·T) for peak P over the whole year T, while autoscaling costs
O(∫ load dt), roughly proportional to actual use; here about 6 times less. The price paid is the added
complexity of running Kubernetes and a short scaling delay.
<PARSED TEXT FOR PAGE: 12 / 26>
PART B – IMPLEMENTATION AND EXPERIMENTAL
INVESTIGATION (25 Marks)
Portal used for all experiments (B2/app.py): a small Flask application with / (home), /health (for
the readiness probe) and /result?reg=… (a result look-up that computes a SHA-256 record digest).
It is served by gunicorn with 2 workers.
from flask import Flask, jsonify, request
import hashlib

app = Flask(    name   )

@app.route("/")
def home():
    return "SIMATS University Result Portal\n"

@app.route("/health")
def health():
    return jsonify(status="ok")

@app.route("/result")
def result():
    # small CPU work to imitate a result look-up and a checksum of the record
    reg = request.args.get("reg", "192511406")
    digest = hashlib.sha256((reg * 200).encode()).hexdigest()
    return jsonify(reg=reg, gpa=8.7, record=digest[:16])


TASK B1 – ADMINISTER THE LINUX SERVER (7 Marks)
B1.1 – Observe the System (2 Marks)
Commands were run while Apache Bench was sending 40,000 requests (20 at a time) to the portal
through Nginx, so the values show a busy system:
$ ps -C gunicorn,nginx -o pid,user,%cpu,%mem,rss,args
  PID USER     %CPU %MEM   RSS COMMAND
  864 root      1.7 0.6 26368 /usr/bin/python3 /usr/local/bin/gunicorn --bind 127.0....
  866 root      0.0 0.0 1760 nginx: master process nginx -c /home/claude/w5/B1/port...
  868 nobody    7.2 0.0 3756 nginx: worker process
  869 root     20.2 0.7 30384 /usr/bin/python3 /usr/local/bin/gunicorn --bind 127.0....
  870 root     20.7 0.7 30384 /usr/bin/python3 /usr/local/bin/gunicorn --bind 127.0....

$ top -b -n1 | head -14
top - 02:46:02 up 1 min, 0 user, load average: 0.08, 0.04, 0.01
Tasks: 60 total,    4 running, 56 sleeping,    0 stopped,   0 zombie
%Cpu(s): 72.7 us, 18.2 sy, 0.0 ni, 0.0 id, 0.0 wa, 0.0 hi, 9.1 si, 0.0 st
MiB Mem :   3991.9 total,   3513.8 free,    356.1 used,    367.3 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.   3635.8 avail Mem

   PID USER       PR     NI    VIRT       RES     SHR S   %CPU   %MEM       TIME+ COMMAND
   869 root       20      0   40552     30384    8600 R   36.4    0.7     0:00.88 gunicorn
   870 root       20      0   40552     30384    8600 R   36.4    0.7     0:00.89 gunicorn
   868 nobody     20      0   11772      3756    2212 S   18.2    0.1     0:00.33 nginx
   873 root       20      0   12312      7840    6460 R    9.1    0.2     0:00.17 ab
     1 root       20      0   32844      5736    5196 S    0.0    0.1     0:00.19 process_a+
     2 root       20      0       0         0       0 S    0.0    0.0     0:00.00 kthreadd
     3 root       20      0       0         0       0 S    0.0    0.0     0:00.00 pool_work+

$ free -h
                 total           used            free       shared      buff/cache   available
Mem:             3.9Gi          356Mi           3.4Gi         12Mi           367Mi       3.6Gi
Swap:               0B             0B              0B

$ vmstat 1 3
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
<PARSED TEXT FOR PAGE: 13 / 26>
  r     b   swpd   free    buff cache        si       so         bi        bo     in   cs us sy id wa st gu
  2     0      0 3597892   32920 343296           0        0    2077      1216    201   15 13 3 82 2 0 0
  2     0      0 3597892   32920 343460           0        0        0         0   253 14458 84 16 0 0 0 0
  3     0      0 3597892   32920 343680           0        0        0         0   267 14536 81 19 0 0 0 0

 $ iostat -x 1 2 | grep -E "Device|vda"
 Device   r/s    w/s   r_await w_await
 vda           25.54    0.20     0.20
                 w/s   r_await w_await
 80.11          0.00    0.00     0.00
 Device   r/s
 vda     0.00
 $ df -h /
 Filesystem         Size   Used Avail Use% Mounted on
 /dev/vda           252G   6.6G   10G 40% /

 $ ss -tlnp | grep -E "8000|8080"
 LISTEN 19     2048       127.0.0.1:8000                       0.0.0.0:*          users:(("gunicorn",pid=870,...
 LISTEN 0      511          0.0.0.0:8080                       0.0.0.0:*          users:(("nginx",pid=868,fd=...

Command / field Value seen                                              Meaning
ps: RSS             gunicorn workers ≈ 30 MB each,                      Resident memory (RAM actually used)
                    master 26 MB; nginx worker 3.7                      of each process
                    MB
top: %Cpu(s)        72.7 us, 18.2 sy, 0 id                              User-mode, kernel-mode and idle share
                                                                        of the single CPU: the CPU is saturated
                                                                        under load; the load generator also uses
                                                                        CPU
top: Mem / Swap     3,991 MiB total, about 3,500 MiB                    RAM is not the limit and nothing is
                    free, swap 0                                        swapped
free -h             used ≈ 356 Mi, buff/cache ≈ 367                     available = memory usable without
                    Mi, available ≈ 3.6 Gi                              swapping (free + reclaimable cache)
vmstat              r = 2–3, cs ≈ 14,500/s, us 84, sy 16, r = runnable tasks (more than 1 CPU
                    id 0, wa 0, si/so 0                   means queueing); cs = context switches
                                                          per second; wa = I/O wait; si/so = swap
                                                          in/out
iostat -x           vda: about 80 reads/s and 26                        Disk is not the bottleneck: the portal
                    writes/s since boot, 0.2 ms await;                  work is CPU-bound, and I/O latency is
                    none in the test interval                           small
df -h               / is 40% used                                       Disk space; the alert script warns at 80%
ss -tlnp            gunicorn on 127.0.0.1:8000, nginx                   Listening sockets: the application is
                    on 0.0.0.0:8080                                     reachable only through the proxy

B1.2 – Automate (2 Marks)
Scripts log_analysis.sh (log analysis) and disk_alert.sh (disk-space alert) were run on the Nginx
log of the load test (5,016 requests) and on the file systems of this server:
 #!/usr/bin/env bash
 # Daily log analysis for the Nginx access log.
 set -euo pipefail
 log=${1:-/var/log/nginx/access.log}
 echo "Total requests: $(wc -l < "$log")"
 echo "Requests per status code:"
 awk '{print $9}' "$log" | sort | uniq -c | sort -rn | awk '{printf " %s %s\n", $2, $1}'
 echo "Top 3 URLs:"
 awk '{print $7}' "$log" | sort | uniq -c | sort -rn | head -3 | awk '{printf " %s %s\n", $2, $1}'
<PARSED TEXT FOR PAGE: 14 / 26>
echo "Error responses (4xx/5xx): $(awk '$9 >= 400' "$log" | wc -l)"

#!/usr/bin/env bash
# Disk-space alert: warn when a file system is fuller than the threshold (default 80%).
set -euo pipefail
threshold=${1:-80}
df -P | awk 'NR>1 {gsub("%","",$5); print $5, $6}' | while read -r use mount; do
     if [ "$use" -ge "$threshold" ]; then
         echo "$(date '+%F %T') ALERT: $mount is ${use}% full (threshold ${threshold}%)"
     fi
done

$ ./log_analysis.sh /tmp/portal_access.log
Total requests: 5016
Requests per status code:
  200 5010
  404 6
Top 3 URLs:
  /result 5000
  /health 4
  /result?reg=1 3
Error responses (4xx/5xx): 6

$ ./disk_alert.sh 80
(no output: no file system is above 80%)

$ ./disk_alert.sh 30   # lowered threshold to test the alert
2026-11-24 02:45:46 ALERT: / is 40% full (threshold 30%)

The second script printed nothing at the 80% threshold because the largest file system is 40% full;
with the threshold lowered to 30% the alert appeared, which proves that it works. Crontab installed
with crontab crontab.txt and displayed with crontab -l:
# m h dom mon dow command
0 * * * * /opt/scripts/summarise_log.sh >> /var/log/summary.log 2>&1
5 0 * * * /opt/scripts/log_analysis.sh /var/log/nginx/access.log > /var/log/daily_report.txt
*/15 * * * * /opt/scripts/disk_alert.sh 80 >> /var/log/disk_alert.log 2>&1
30 2 * * * tar czf /backup/portal-$(date +\%F).tgz /opt/result-portal

B1.3 – Services and Network (2 Marks)
The portal runs as a systemd service (unit file in A2.1, to be installed in /etc/systemd/system and
started with systemctl enable --now result-portal) behind Nginx. In this sandbox systemd is
not the init system, so gunicorn was started directly with the same command as ExecStart; Nginx
was tested with its configuration check and with requests:
# Nginx reverse proxy in front of gunicorn (portal). Test copy listens on 8080.
worker_processes 1;
pid /tmp/nginx_portal.pid;
error_log /tmp/nginx_portal_error.log;
events { worker_connections 1024; }
http {
    access_log /tmp/portal_access.log;
    server {
        listen 8080;
        server_name result.simats.example;
        location / {
             proxy_pass http://127.0.0.1:8000;
             proxy_set_header Host $host;
             proxy_set_header X-Real-IP $remote_addr;
             proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}

nginx: the configuration file /home/claude/w5/B1/portal.conf syntax is ok
nginx: configuration file /home/claude/w5/B1/portal.conf test is successful
<PARSED TEXT FOR PAGE: 15 / 26>
 $ curl -sI http://127.0.0.1:8080/health
 HTTP/1.1 200 OK
 Server: nginx/1.24.0 (Ubuntu)
 Date: Tue, 24 Nov 2026 02:45:35 GMT

Load through the proxy: ab -n 5000 -c 10 http://127.0.0.1:8080/result gave 2,486 requests
per second, 0 failed requests, 4.0 ms mean time per request; direct to gunicorn the same test gave
3,591 requests per second (Task B3). The Nginx hop therefore costs about 31% of throughput on
this single CPU, because Nginx and gunicorn share the one CPU, and in return gives TLS, buffering
and rate limiting.
Firewall rules (apply on the server; they were not applied inside the sandbox):
 sudo ufw default deny incoming
 sudo ufw default allow outgoing
 sudo ufw allow 22/tcp     # SSH
 sudo ufw allow 80/tcp     # HTTP
 sudo ufw allow 443/tcp    # HTTPS
 sudo ufw enable
 sudo ufw status verbose

B1.4 – Compare with Your Design (1 Mark)
Design (Part A)           What was built                 Change and reason
systemd service for       Unit file written; gunicorn    Sandbox has no systemd as init; same
gunicorn                  started directly               command, so behaviour is identical
Nginx on 80/443 with      Nginx on port 8080 without     Non-privileged test port; TLS needs a
TLS                       TLS                            certificate (add with certbot)
Firewall with ufw         Rules prepared, not applied    Applying ufw would cut the sandbox’s
                                                         own connection
Cron automation           Scripts and crontab line       Cron timing not waited for; scripts were
                          created and tested manually    run by hand

Complete the Code – log summary with awk, sort and uniq (TODO 1 and 2)
File B1/summarise_log.sh. TODO 1 counts the status code (field 7) with sort | uniq -c and prints
“code count”; TODO 2 finds the client (field 1) with the highest count:
 echo "Requests per status code:"
 awk '{print $7}' "$log" | sort | uniq -c | awk '{printf "         %s %s\n", $2, $1}'

 echo "Busiest client:"
 awk '{print $1}' "$log" | sort | uniq -c | sort -rn | head -1 | awk '{printf "           %s %s\n", $2, $1}'

Output (executed with bash; identical to the expected output):
 Requests per status code:
   200 4
   302 1
   403 1
   404 1
 Busiest client:
   10.0.0.5 4
 Total bytes sent: 43200

Crontab line to run it every hour:
 0 * * * *   /opt/scripts/summarise_log.sh >> /var/log/summary.log 2>&1

Alternative Concept and Complexity Analysis – Central Log System
<PARSED TEXT FOR PAGE: 16 / 26>
Solution. Every server ships its logs (journald → log server, or Filebeat/Logstash → Elasticsearch
→ Kibana in the ELK stack). An engineer searches one index instead of logging in to each server.
Measurement. A scan of a 1,000,000-line, 72 MB access log on this server (B1/grep_time.txt):
 grep " 500 " over 1,000,000 lines (72 MB): .054223086 s
 grep " 500 " over 1,000,000 lines (72 MB): .053709254 s
 grep " 500 " over 1,000,000 lines (72 MB): .051454932 s
 awk status count over 1,000,000 lines: .151290670 s

Criterion           Script on each server                    Central log system
Time to find an     10 × (SSH + scan). A scan of 1           One query on the index: typically
error across 10     million lines takes about 0.05–0.15 s,   under 1 second for millions of events,
servers             but logs of days are 100× larger, so ≈   O(log N) with an inverted index;
                    5–15 s per server; plus manual login:    works for all servers at once
                    about 1–3 minutes in total; O(S · L)
                    for S servers with L lines each
Extra storage and   None beyond the logs                     Index size about 1–1.5 times the raw
memory                                                       log, times the number of replicas;
                                                             Elasticsearch needs several GB of
                                                             RAM per node (typically 4–8 GB heap
                                                             or more)
Set-up effort       Minutes per server (script + cron)       Hours to days: install and secure the
                                                             stack, agents on each server, retention
                                                             policy and dashboards

Conclusion: scripts are enough for one or two servers; with 10 or more servers (or when logs of
several containers disappear with the container) a central log system is worth its extra memory and
set-up time.
<PARSED TEXT FOR PAGE: 17 / 26>
TASK B2 – CONTAINERISE THE PORTAL (5 Marks)
The Docker daemon and Kubernetes cannot run inside the virtual server used for the Linux
experiments, so the files below were written and validated (YAML parsed successfully), and the
commands are listed in the order to be run on a Docker host. Boxes labelled “record” are the outputs
obtained there.

Dockerfile (Complete the Code: TODO 1, 2 and 3)
 # Container image for the campus result-portal web service (a small Flask app).
 FROM python:3.12-slim

 # TODO 1: Set the working directory inside the image to /app
 WORKDIR /app

 # Install the dependencies first so that this layer is cached between builds.
 COPY requirements.txt .
 RUN pip install --no-cache-dir -r requirements.txt

 # TODO 2: Copy the application source into the image and run it as a non-root user named
 #   portal
 COPY . .
 RUN useradd --no-create-home --shell /usr/sbin/nologin portal
 USER portal

 # TODO 3: Document that the service listens on port 8000 and start it with gunicorn on
 #   0.0.0.0:8000 using the app object in app.py
 EXPOSE 8000
 CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]

requirements.txt: flask==3.1.3 and gunicorn==23.0.0. TODO 1 sets WORKDIR /app so later
instructions use that directory; TODO 2 copies the source after the dependency layer and creates
the unprivileged user portal (USER portal), so a break-in does not get root inside the container;
TODO 3 documents port 8000 (EXPOSE) and starts gunicorn on 0.0.0.0:8000 for app:app.

Commands and what each shows
Step and command              What it shows about containers                Record
docker build -t result-portal . Each instruction becomes a cached layer;    Build time:            s
                                second build is much faster because         (1st),           s (2nd)
                                unchanged layers are reused
docker run -d -p 8000:8000    The service runs as an isolated process; -p docker ps:          ;
--name portal result-portal   maps host port 8000 to container port 8000 curl localhost:8000:

docker exec portal whoami     Expected: portal (non-root user from the      Output:
                              USER instruction)
docker images result-portal   Size of the image (all layers)                Size:            MB
docker compose up -d (file    Portal and database start together on a    docker compose ps:
below)                        private network; the named volume dbdata
                              keeps database files when the container is
                              deleted
docker run -d --cpus 0.5      cgroups limit CPU to half a core and          CPU %:              ;
--memory 256m ... then        memory to 256 MB; a CPU-heavy test            MEM:
docker stats --no-stream      stays near 50% CPU and the MEM
                              USAGE / LIMIT column shows 256 MiB
<PARSED TEXT FOR PAGE: 18 / 26>
Step and command               What it shows about containers             Record
docker history result-portal   Lists layers with sizes: the base image    Largest layer:
                               dominates, the pip layer next, the code               MB
                               layer is tiny

 services:
   portal:
     build: .
     image: result-portal
     ports: ["8000:8000"]
     environment:
       DB_HOST: db
     depends_on: [db]
     deploy:
       resources:
          limits: {cpus: "0.50", memory: 256M}
   db:
     image: postgres:16-alpine
     environment:
       POSTGRES_PASSWORD: example
     volumes:
       - dbdata:/var/lib/postgresql/data
 volumes:
   dbdata:

Reducing the image size (multi-stage build)
 FROM python:3.12-slim AS build
 WORKDIR /app
 COPY requirements.txt .
 RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

 FROM python:3.12-slim
 WORKDIR /app
 COPY --from=build /install /usr/local
 COPY app.py .
 RUN useradd --no-create-home portal
 USER portal
 EXPOSE 8000
 CMD ["gunicorn", "--bind", "0.0.0.0:8000", "app:app"]

The slim base (about 125 MB typical, compared with about 400 MB or more for a full Ubuntu base
plus Python) already removes most of the size; the multi-stage build keeps build tools out of the
final image, which matters when the application needs compilers to build its packages. Run docker
images again and record the new size in the table above.

Alternative Concept and Complexity Analysis – Full Ubuntu Base Image
Criterion           python:3.12-slim           ubuntu + apt install       Multi-stage slim
                                               python3 (full)
Image size          About 150–200 MB with About 400–600 MB                Slightly smaller than
(typical)           Flask and gunicorn                                    the slim single stage
Build time          Shortest; pip layer cached Longer: apt update and     Longer first build,
(typical)                                      install of many packages   same when cached
Time to pull to a   Proportional to size:  About 3× longer                Fastest
new server          about 150–200 MB ≈ 2–3
                    s on 1 Gb/s
<PARSED TEXT FOR PAGE: 19 / 26>
Criterion          python:3.12-slim           ubuntu + apt install        Multi-stage slim
                                              python3 (full)
Packages that may Fewer (about 100          More (several hundred      Fewest in the final
contain security  packages in the OS layer) packages, including shells image
problems                                    and tools)

Complexity. Pull time and storage are O(S) in the image size S; every extra package increases the
attack surface linearly. Layer caching makes repeated builds O(changed layers). Choice: slim base
plus multi-stage build.

TASK B3 – COMPARE BARE METAL, VIRTUAL MACHINE
AND CONTAINER (8 Marks)
B3.1 – Deploy Three Ways (2 Marks)
Deployment                  Commands
Directly on Linux (done     pip install flask gunicorn; cd B2; gunicorn --bind 127.0.0.1:8000
here)                       --workers 2 app:app
Virtual machine (KVM or     Create an Ubuntu 24.04 VM (2 vCPU, 2 GB RAM), install
VirtualBox)                 python3-pip, copy B2/, run the same gunicorn command; forward
                            guest port 8000 (VirtualBox: NAT port forwarding; KVM: bridged
                            address)
Docker container            docker build -t result-portal B2/ ; docker run -d -p 8000:8000
                            result-portal

B3.2 – Measure (2 Marks)
Measurement method: start-up time = time from the start command until the first successful
/health reply; memory = resident memory of the processes (VM: memory used inside the guest
plus the guest’s RAM; container: docker stats); size = disk or image size; speed = ab -n 5000 -c
10 http://host:8000/result.

Bare metal, ab at three concurrency levels (measured):
 == ab -n 5000 -c 1 /result
 Failed requests:        0
 Requests per second:    3537.57 [#/sec] (mean)
 Time per request:       0.283 [ms] (mean)
   99%      1
 == ab -n 5000 -c 10 /result
 Failed requests:        0
 Requests per second:    3591.38 [#/sec] (mean)
 Time per request:       2.784 [ms] (mean)
   99%      5
 == ab -n 5000 -c 50 /result
 Failed requests:        0
 Requests per second:    3360.90 [#/sec] (mean)
 Time per request:       14.877 [ms] (mean)
   99%     30

Measure             Bare metal (measured) Virtual machine                  Docker container
Start-up time       0.15 s (2 workers)        Boot + start:           s               s (typical
                                              (typical 20–60 s)            0.5–2 s)
<PARSED TEXT FOR PAGE: 20 / 26>
Measure             Bare metal (measured) Virtual machine                 Docker container
Memory used         76.6 MB (3 processes)              MB (typical:                   MB
                                             guest OS 400–800 MB +        (typical: close to bare
                                             app)                         metal)
Disk / image size   App source about 2 KB;         GB (typical 3–8          MB (typical
                    packages from the host GB image)               150–200 MB)
Requests per        3,591 (p99 5 ms)                   (typical 90–97%         (typical
second (c = 10)                              of bare metal)            95–100% of bare
                                                                       metal)

“Typical” entries show what is normally observed and are there only to check that your own
measurements are sensible; they are not results of this assignment.

B3.3 – Scale with Kubernetes (2 Marks)
 kind create cluster --name portal
 docker build -t simats/result-portal:1.0 B2/
 kind load docker-image simats/result-portal:1.0 --name portal
 kubectl apply -f B3/deployment.yaml
 kubectl get pods                       # expect 3 pods Running
 kubectl delete pod <name>              # ReplicaSet creates a new pod at once
 kubectl get pods -w
 kubectl describe pod <name>            # shows requests 250m/256Mi, limits 500m/512Mi
 kubectl apply -f B3/hpa.yaml           # needs metrics-server (minikube addons enable metrics-serv
 ab -n 200000 -c 100 http://<service-address>/result     # generate load
 kubectl get hpa -w                     # replicas rise from 3 towards 6

Record: the pod list before and after deletion (the new pod’s AGE is a few seconds), and the HPA
output showing the replica count increasing to 6 under load.

Complete the Code – deployment.yaml (TODO 1 and 2)
 # Kubernetes Deployment and Service for the result portal.
 apiVersion: apps/v1
 kind: Deployment
 metadata:
   name: result-portal
 spec:
   # TODO 1: Run 3 replicas, and select the pods that carry the label app: result-portal
   replicas: 3
   selector:
     matchLabels:
       app: result-portal
   template:
     metadata:
       labels:
         app: result-portal
     spec:
       containers:
         - name: portal
           image: simats/result-portal:1.0
           ports:
             - containerPort: 8000
           # TODO 2: Request 250m CPU and 256Mi memory, and limit the container to 500m
           #   CPU and 512Mi memory
           resources:
             requests:
               cpu: 250m
               memory: 256Mi
             limits:
               cpu: 500m
               memory: 512Mi
<PARSED TEXT FOR PAGE: 21 / 26>
readinessProbe:
<PARSED TEXT FOR PAGE: 22 / 26>
              httpGet:
                path: /health
                port: 8000
 ---
 apiVersion: v1
 kind: Service
 metadata:
   name: result-portal
 spec:
   type: LoadBalancer
   selector:
     app: result-portal
   ports:
     - port: 80
       targetPort: 8000

TODO 1 sets replicas: 3 and a selector that matches the pod label app: result-portal, which is how
the Deployment knows which pods it owns. TODO 2 sets requests of 250m CPU and 256Mi
memory (used by the scheduler) and limits of 500m CPU and 512Mi memory (enforced by
cgroups). The file was parsed as valid YAML (two documents: Deployment and Service). The
HPA used in B3.3 is:
 apiVersion: autoscaling/v2
 kind: HorizontalPodAutoscaler
 metadata:
   name: result-portal
 spec:
   scaleTargetRef: {apiVersion: apps/v1, kind: Deployment, name: result-portal}
   minReplicas: 3
   maxReplicas: 6
   metrics:
     - type: Resource
       resource: {name: cpu, target: {type: Utilization, averageUtilization: 60}}

B3.4 – Engineering Trade-Off (2 Marks)
Method              Use when
Bare metal          Maximum performance for one heavy, dedicated workload (for example the
                    database server) and no need to move or scale it quickly; simplest to
                    understand
Virtual machine     Strong isolation between departments or tenants, different operating systems,
                    live migration and snapshots, or running the container hosts
Container           Stateless services that must start fast, scale out, and run identically in
                    development, the server room and the cloud: the portal’s web tier
Kubernetes          Several containers across several nodes where self-healing, rolling updates and
                    autoscaling are needed: result day

Interpretation. On the same CPU, bare metal gives the highest throughput (3,591 requests/s);
containers add almost no overhead because the process runs on the shared kernel, while a VM must
also run a guest kernel and boot it; the price of bare metal is that nothing is isolated or portable.
Kubernetes adds orchestration overhead but removes the manual work of restarting and scaling.

Alternative Concept and Complexity Analysis – Docker Compose on One
Server
Solution. docker compose up --scale portal=6 starts six copies on a single server; a proxy
(Nginx) in front spreads requests, because six containers cannot all publish host port 8000.
<PARSED TEXT FOR PAGE: 23 / 26>
Criterion              Compose on one server                  Kubernetes on several nodes
Recovery from a        restart: always restarts it in about   ReplicaSet recreates it in seconds;
failed container       1–2 s                                  readiness probe holds traffic back
Recovery from a        Total outage until the server is       Pods are rescheduled on other nodes:
failed server          repaired or rebuilt (minutes to hours) tens of seconds to a few minutes
Resources needed       One server with enough CPU and      Several nodes plus control plane
                       RAM for all copies; unused capacity (about 1–2 GB of RAM and some
                       cannot be shared                    CPU); can add nodes
Maximum load           Limited by one machine: about          Grows with nodes: about nodes ×
                       N_cores × per-core rate (measured cores × per-core rate, with the
                       3,591 requests/s per core on a trivial autoscaler adding pods
                       endpoint)

Conclusion: Compose is a good, simple choice for development and small departments; the result
portal needs a second server and automatic rescheduling, so Kubernetes is justified. Complexity:
capacity is O(c) for one server with c cores and O(n·c) for n nodes; recovery from a server failure
is O(repair time) for Compose but O(reschedule time) for Kubernetes.
<PARSED TEXT FOR PAGE: 24 / 26>
TASK B4 – FINAL ENGINEERING DECISION (5 Marks)
The university will also host a learning-management system (LMS) and online examinations on
the same infrastructure and wants result day handled without buying new servers.

B4.1 – Implement a Practical Extension (2 Marks)
A second service, lms, was added to the Kubernetes set-up with its own requests and limits (file
B4/lms.yaml, parsed as valid YAML):
 # Second service (learning-management system) with its own resource limits.
 apiVersion: apps/v1
 kind: Deployment
 metadata: {name: lms}
 spec:
   replicas: 2
   selector: {matchLabels: {app: lms}}
   template:
     metadata: {labels: {app: lms}}
     spec:
       containers:
         - name: lms
           image: simats/lms:1.0
           ports: [{containerPort: 8080}]
           resources:
             requests: {cpu: 500m, memory: 512Mi}
             limits:   {cpu: "1", memory: 1Gi}

 kubectl apply -f B4/lms.yaml
 kubectl get deploy                          # result-portal 3/3, lms 2/2
 kubectl describe deploy lms | grep -A4 Limits
 kubectl top pods                            # CPU and memory of each pod

Service          Replicas     CPU request / limit     Memory request /       Total requested
                                                      limit
result-portal    3            250m / 500m             256 Mi / 512 Mi        750m CPU, 768 Mi
lms              2            500m / 1 CPU            512 Mi / 1 Gi          1,000m CPU, 1 Gi
Total            5                                                           1,750m CPU, 1.75
                                                                             Gi (limits: 3.5 CPU,
                                                                             3 Gi)

Because each service has its own limits, a CPU spike in the portal on result day cannot starve the
LMS beyond its limit, and an LMS memory leak is stopped at 1 Gi. Record the output of kubectl
get deploy and kubectl top pods from your cluster.

B4.2 – Estimate the Capacity (1 Mark)
Step                  Calculation                                          Result
Requests in the two   150,000 students × 5 requests each (login, result    750,000 requests
hours                 page, 3 assets/API calls) (assumption)
Average rate          750,000 / 7,200 s                                    ≈ 104 requests/s
Peak rate             Logins cluster in the first minutes: peak = 10 ×     ≈ 1,050 requests/s
                      average (assumption)
Capacity of one       Measured 3,591 requests/s on a trivial endpoint.     ≈ 359 requests/s
container (1 core)    The real portal has a database, TLS and templates:
                      divide by 10 (assumption)
<PARSED TEXT FOR PAGE: 25 / 26>
Step                  Calculation                                          Result
Containers needed       1,050 / 359 = 3; add 100% headroom for             6 containers (matches
                      failures and rolling updates                         HPA maximum of 6)
Virtual machines      2-vCPU VM ≈ 2 × 359 = 718 requests/s;      1,050 /   3 VMs (≈ 3 GB of
needed                718 = 2 plus one spare                               guest-OS memory
                                                                           overhead)

The database must also carry about 1,050 look-ups per second, so it needs a read replica or a cache
(for example Redis) for the result pages, which are read far more often than written. Re-run the
estimate with the requests per second you measure in B3.2 for the container.

B4.3 – Production Decision (2 Marks)
Option               Capacity and speed of          Cost (illustrative          Control of
                     change                         assumptions)                student data
Own servers +        Fixed; new capacity takes      3 servers × USD 4,000      Full
VMs                  weeks to buy; VMs start in     over 5 years ≈ 2,400/year
                     minutes                        + power (3 × 300 W ×
                                                    8,760 h × 0.10 ≈ 790/year)
Own servers +        Fixed hardware but pods        Same hardware ≈             Full
containers +         start in seconds and use       3,200/year
Kubernetes           RAM efficiently (76.6 MB
                     vs 0.5–2 GB per VM): 6
                     portal pods + LMS fit on 3
                     servers
Public cloud only    Nodes added in 2–5 minutes, ≈ 5,500/year (see below)       Provider hosts the
                     almost unlimited                                           data; needs
                                                                                encryption and a
                                                                                data-protection
                                                                                agreement
Hybrid               Own Kubernetes cluster for     ≈ 3,200 + a few dollars of Database stays on
                     daily load; cloud nodes        burst                      campus
                     added only for result days

Decision: hybrid. Run the portal, LMS and examination systems as containers on the university’s
own Kubernetes cluster, keep the database and student records on campus, and attach cloud nodes
(or a read-only copy of the published results) to absorb the two-hour result-day peak. Reasons from
the measurements: containers need about 6 pods × 256–512 Mi ≈ 3 Gi of RAM against ≈ 3–6 Gi
of guest-OS overhead alone with VMs, so the existing server room can host the normal load without
new servers; the peak of ≈ 1,050 requests/s needs 6 pods, which the autoscaler provides in seconds;
and a cloud-only design costs about 70% more per year while giving up control of the data.

Alternative Concept and Complexity Analysis – Public Cloud Only (pay per
hour)
Item                            Calculation (assumed prices)                 Per year
3 worker nodes, always on       3 × 8,760 h × USD 0.10                       USD 2,628
Item                            Calculation (assumed prices)                 Per year
<PARSED TEXT FOR PAGE: 26 / 26>
Managed Kubernetes control       8,760 h × USD 0.10                           USD 876
plane
Managed database (small, with 8,760 h × USD 0.20                              USD 1,752
standby)
Load balancer                    8,760 h × USD 0.025                          USD 219
Result-day burst                 2 days × 8 h × 7 extra nodes × USD 0.10      USD 11
Total                                                                         ≈ USD 5,490

 •  Time to add capacity: minutes in the cloud (autoscaler) against weeks for new physical
    servers; this is the main strength of the cloud design.
 • Who controls the student data: in the cloud the provider hosts it and the university relies on
    contract, encryption and access policy; on the university’s own servers the university has direct
    physical and administrative control.
 • Cost: cost grows with use as O(hours × instances), so a rare peak is cheap, but the always-on
    baseline makes the yearly total higher than the existing servers.
Final answer to the key question: yes, the portal can stay up on result day, recover from failures
and use resources efficiently if it runs as replicated containers behind Nginx/an ingress on
Kubernetes with resource limits, health probes and an autoscaler, with the database on a separate,
replicated tier.

APPENDIX – REPOSITORY STRUCTURE AND HOW TO RUN
 CSA04-192511406-Assignment5/
 ├── README.md        name, register number, Ubuntu 24.04, gcc 13.3.0 (not used), run steps, result
 ├── PartA/           comparison tables and diagrams (this report)
 ├── B1/              summarise_log.sh, log_analysis.sh, disk_alert.sh, crontab.txt, portal.conf,
 │                    result-portal.service, observe.txt, scripts_out.txt
 ├── B2/              app.py, requirements.txt, Dockerfile, docker-compose.yml, ns_demo.txt
 ├── B3/              deployment.yaml, hpa.yaml, bare_ab.txt, bare_startup.txt, bare_mem.txt
 └── B4/              lms.yaml, capacity calculation

 bash B1/summarise_log.sh
 bash B1/log_analysis.sh /var/log/nginx/access.log
 bash B1/disk_alert.sh 80
 cd B2 && gunicorn --bind 127.0.0.1:8000 --workers 2 app:app
 docker build -t result-portal B2/ && docker run -d -p 8000:8000 result-portal
 kubectl apply -f B3/deployment.yaml -f B3/hpa.yaml -f B4/lms.yaml