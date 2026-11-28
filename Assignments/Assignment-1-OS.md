# Assignment 1 – Operating Systems

> Text-extracted version of the original uploaded DOCX. Page breaks are marked where available. Embedded images/formatting may not be represented.

<PARSED TEXT FOR PAGE: 1 / 14>
                                    SIMATS ENGINEERING
                OPERATING SYSTEMS – ASSIGNMENT 1
           Evaluate and Justify the Operating-System Design of a Smart Hospital


 Student Details                                         Information
 Name                                                    KAMALESH K
 Register Number                                         192525232
 Course                                                  B.Tech AIML
 Subject                                                 CSA04 – Operating Systems
 Submission Date                                         5-11-2026



Note: This report follows the 12 tasks and the smart-hospital scenario shown in the supplied assignment pages.
Replace blank personal details and insert your own terminal screenshots and measured results before
submission.
<PARSED TEXT FOR PAGE: 2 / 14>
Scenario and Overall Desig
The hospital has 500 beds. It uses bedside patient monitors, nurses’ handheld tablets, doctors’ desktop
workstations, a central database server, an MRI imaging server and a network connection to two partner
hospitals. The design must support low-delay alarms, reliable patient records, high-throughput MRI processing,
mobile battery life and secure sharing.

Recommended overall design: use a small hard real-time operating system on bedside monitors; a managed
mobile operating system on tablets; a desktop operating system on doctors’ workstations; and Linux-based
clustered servers for the database and MRI workloads. Use secure network services between hospitals. Do not
force one general-purpose OS onto every device because their timing, reliability, power and workload
requirements are different.



TASK 1 – Evaluate the Requirements of Each Computing Environment (4 Marks)
Requirements are ranked below from the most important to the least important for each environment. Patient
safety and correctness take priority over convenience.

    Environment                          Ranked requirements (highest              Justification
                                         first)
                                                                                   An abnormal reading must trigger
                                         1. Guaranteed response time; 2.
                                                                                   an alarm within 10 ms. A missed or
                                         Reliability; 3. Safety/security; 4.
    Bedside monitor                                                                delayed alarm can harm a patient.
                                         Low resource use; 5. Network
                                                                                   A small, predictable system is
                                         throughput
                                                                                   preferred.
                                                                                   The tablet is mobile and used for
                                         1. Reliability; 2. Security/privacy; 3.   medication and patient information.
    Nurses’ tablet                       Battery life; 4. Responsive               It must protect records, remain
                                         interface; 5. Wireless throughput         available during a shift and use
                                                                                   power efficiently.
                                                                                   Doctors use clinical applications
                                         1. Security; 2. Responsiveness; 3.        and view records. Several
    Doctors’ workstation                 Reliability; 4. Multitasking              applications may run together, so
                                         throughput; 5. Manageability              memory protection, authentication
                                                                                   and smooth interaction matter.
                                                                                   It stores critical patient records and
                                         1. Data integrity/reliability; 2.         must support many simultaneous
    Database server                      Security; 3. Availability; 4.             users. Backups, access control,
                                         Throughput; 5. Maintainability            transaction safety and fail-over are
                                                                                   essential.
                                                                                   MRI reconstruction uses large
                                         1. High throughput; 2. Reliability; 3.    datasets and many processors.
    MRI imaging server                   Parallel processing; 4. Storage           Fast CPU, memory and I/O are
                                         bandwidth; 5. Security                    important, while access to scans
                                                                                   must remain controlled.
                                                                                   Records must be encrypted,
                                         1. Security; 2. Integrity; 3.             authenticated and transferred
    Partner-hospital link                Availability; 4. Adequate                 without corruption. A brief delay is
                                         throughput; 5. Low latency                acceptable for non-emergency
                                                                                   sharing, but data loss is not.

Conflicting requirements and critical needs
     Fast response and many users can conflict because CPU time is shared. The monitor must receive a
      guaranteed high-priority time slot; ordinary background work must not delay it.
     Battery saving can conflict with continuous wireless communication. Tablets should use power-efficient sleep
      modes but keep urgent clinical notifications active.
<PARSED TEXT FOR PAGE: 3 / 14>
     Security checks add processing overhead, but patient confidentiality and integrity cannot be removed to gain
      speed.
     Critical to patient safety: deterministic monitor alarms, correct readings, reliable power, protected records and
      secure access.

Connection to OS history
     Batch systems are suitable for non-urgent bulk jobs such as scheduled report generation, not live alarms.
     Time-sharing supports many doctors and nurses using a central service at once.
     Personal-computer operating systems provide interactive desktops and tablets.
     Mobile OS design contributes power management and wireless connectivity.

Alternative: one general-purpose OS on all devices would have an unbounded scheduling delay for the monitor,
larger memory/storage needs and greater administration effort. It cannot provide the same hard real-time
guarantee as a purpose-built RTOS.



TASK 2 – Judge the Type of Operating System for Each Environment (3 Marks)
    Environment                           Recommended OS type                     Reason / rejected alternatives
                                                                                  A hard deadline of 10 ms is
                                          Hard real-time, embedded,               required. A desktop or time-sharing
    Bedside monitors
                                          possibly small multiprocessor OS        OS cannot guarantee every alarm
                                                                                  deadline.
                                                                                  Supports touch interface, wireless
                                                                                  networking, application sandboxing
    Nurses’ tablets                       Handheld/mobile OS
                                                                                  and battery management. A server
                                                                                  OS is unnecessary.
                                                                                  Supports GUI, multitasking, access
                                                                                  control and clinical applications. A
    Doctors’ workstations                 Desktop, multi-user capable OS
                                                                                  mainframe is excessive for an
                                                                                  individual workstation.
                                                                                  Multiple nodes with replication and
                                          Clustered, distributed server OS
    Database server                                                               fail-over reduce a single point of
                                          environment                             failure and allow growth.
                                                                                  Parallel CPU execution and high-
                                          Multiprocessor OS; clustered
    MRI imaging server                                                            throughput I/O support image
                                          processing where required
                                                                                  reconstruction.
                                                                                  Hospitals remain independent but
                                          Distributed system over a secure
    Partner-hospital connection                                                   exchange authenticated records
                                          network
                                                                                  and updates.

SMP versus AMP for MRI
Symmetric multiprocessing (SMP) is recommended for the MRI server: processors share memory and the OS
schedules work across available CPUs. It is easier to program and balances workloads. Asymmetric
multiprocessing (AMP) assigns fixed tasks to particular processors and can be useful for dedicated
acquisition/control tasks, but it is less flexible for variable reconstruction workloads.

Database cluster and alternative
Use at least two database nodes with replication and a fail-over mechanism, plus tested backups. A cluster
improves availability, but it requires monitoring, quorum/consistency rules and network links. A single large
multiprocessor machine is simpler and may offer strong throughput, but it remains one physical failure point. A
cluster costs more and may have replication delay, but is the safer choice for hospital-wide records.
<PARSED TEXT FOR PAGE: 4 / 14>
TASK 3 – Evaluate Operating-System Structures (4 Marks)
 Structure                             Advantages                              Disadvantages / hospital
                                                                               judgement
                                                                               A faulty kernel service can crash
                                       Fast internal service calls; compact the whole OS. Avoid for safety-
 Monolithic
                                       design                                  critical monitor software where
                                                                               isolation is important.
                                                                               Cross-layer calls can add
 Layered                               Clear separation and easier testing overhead. Useful for organizing
                                                                               larger systems.
                                                                               Message passing adds overhead.
                                       Small trusted kernel; services run
                                                                               Suitable for bedside monitors when
 Microkernel                           in separate processes; faults can
                                                                               reliability and isolation outweigh
                                       be isolated                             small latency cost.
                                                                               A faulty kernel module can still
                                       Loadable modules add                    affect kernel stability. Useful for
 Modular kernel
                                       drivers/services when needed            Linux servers and desktops with
                                                                               controlled modules.
                                       Combines performance-oriented           More complex; not automatically as
 Hybrid                                kernel services with modular            isolated as a pure microkernel.
                                       design                                  Common in general-purpose OSs.
Recommended structures: bedside monitor – microkernel or small RTOS architecture with minimal trusted kernel
and isolated services; database server – Linux modular monolithic kernel, because it offers mature storage,
networking, drivers and high throughput. Linux is generally monolithic with loadable kernel modules; Windows is
commonly described as hybrid; Android uses the Linux kernel with an application framework and hardware
abstraction layers; QNX is a microkernel RTOS; FreeRTOS is a small real-time kernel.

Monolithic versus microkernel for a monitor
A monolithic kernel may perform a service call faster because components communicate through direct procedure
calls. A microkernel usually requires message passing between user-space services, which can add context
switches and latency. However, a driver failure in a monolithic kernel can crash the whole system, while a
microkernel can isolate some services. For a patient monitor, predictable response and fault containment are
more important than a small average-speed advantage. The selected RTOS must still be benchmarked to prove
the 10 ms deadline.



TASK 4 – Evaluate the Services an OS Must Provide (4 Marks)
 Environment                           Services to include                    Services minimized or excluded
                                       Task scheduling, timer/interrupt
                                                                              Full desktop GUI, printing, general-
                                       handling, sensor/device I/O,
 Monitor                                                                      purpose user accounts,
                                       memory protection, watchdog,
                                                                              unnecessary background services
                                       error detection, secure update
                                       Touch UI, app execution, wireless
                                       communication, file access,
                                                                              Developer/debug services and
 Tablet                                encryption, authentication,
                                                                              unused background applications
                                       sandboxing, power management,
                                       backup
                                       GUI, process/memory
                                       management, file system, network,      Unapproved applications and
 Workstation
                                       printing, authentication, endpoint     unnecessary server daemons
                                       protection, audit logs
                                       Process/thread management, file
                                       system, storage I/O, networking,
                                                                              Desktop effects and nonessential
 Database server                       access control, audit, backup,
                                                                              interactive applications
                                       recovery, resource allocation,
                                       accounting/monitoring
                                       Parallel process/thread execution,
                                       high-speed storage and DMA,
                                                                              Unneeded consumer services and
 MRI server                            network transfer, memory
<PARSED TEXT FOR PAGE: 5 / 14>
                                         management, job scheduling,            nonessential GUI components
                                         monitoring and security
The monitor can use a reduced service set to save memory, storage and battery/power and to reduce attack
surface. The database server must retain strong file, communication, protection, recovery and audit services. The
OS protects patient records using user/kernel separation, process isolation, file permissions, encryption support,
authentication, audit logs and least-privilege service accounts.



TASK 5 – Examine System Calls (4 Marks)
A system call is the controlled entry point through which a user program requests a service from the kernel.
Examples: process control (fork, exec, wait), file management (open, read, write, close), device management
(ioctl), information maintenance (getpid, time), communication (socket, send, receive) and protection (access,
chmod).

What happens during read()
1. The application calls the C library read() wrapper.
2. The wrapper places the system-call number and arguments in the required registers or memory locations.
3. A trap/syscall instruction changes the CPU from user mode to kernel mode.
4. The kernel validates the file descriptor, buffer address and requested length, then performs or waits for the
   I/O.
5. The kernel returns the byte count or an error; the CPU returns to user mode and the library reports the result.

Arguments may be passed in CPU registers, with a pointer to a structure in memory, or through the stack
depending on the architecture and ABI. A system-call trace can show calls such as openat, read, write and close.

Library calls versus direct system calls
fread()/fwrite() are C library functions that buffer data in user space and call the kernel only when a buffer needs
filling or flushing. read()/write() are system calls and each invocation crosses into the kernel. For a file of B bytes
and a buffer of b bytes, buffered I/O typically needs about ceil(B/b) data transfers (plus open/close and possible
final operations), rather than one system call per small item. The library buffer uses extra user-space memory but
reduces system-call overhead.



TASK 6 – Evaluate the Cost of System Calls (4 Marks)
A system call costs more than an ordinary function call because it changes CPU privilege level, enters the kernel,
validates arguments and may cause scheduling or device waiting. The cost is especially visible when a program
makes thousands of small read() or write() calls.

For a file of 10,000 bytes, the assignment’s expected read-call counts are: buffer 1 byte – 10,001 calls; 512 bytes
– 21 calls; 4,096 bytes – 4 calls. The extra call is the final read that detects end-of-file. Larger buffers reduce calls,
but use more memory. Actual timing depends on Linux, storage, cache state and hardware.

Complete the Code – copy_file.c
     #define _POSIX_C_SOURCE 200809L
     #include <stdio.h>
     #include <stdlib.h>
     #include <fcntl.h>
     #include <unistd.h>


     long copy_file(const char *src, const char *dst, size_t bufsize)
     {
<PARSED TEXT FOR PAGE: 6 / 14>
       char *buf = malloc(bufsize); if (!
       buf) return -1;


       int in = open(src, O_RDONLY);
       if (in < 0) { free(buf); return -1; }


       int out = open(dst, O_WRONLY | O_CREAT | O_TRUNC, 0644); if
       (out < 0) {
            close(in);
            free(buf);
            return -1;
       }

       long calls = 0;
       while (1) {
            ssize_t n = read(in, buf, bufsize); calls++;
            if (n == 0) break;
            if (n < 0) { calls = -1; break; }


            ssize_t total = 0; while
            (total < n) {
                    ssize_t w = write(out, buf + total, (size_t)(n - total)); if (w <= 0) { calls =
                    -1; break; }
                    total += w;
            }
            if (calls < 0) break;
       }


       close(in);
       close(out);
       free(buf); return
       calls;
  }


  int main(void)
  {
       FILE *f = fopen("records.dat", "w"); if (!f)
       return 1;
       for (int i = 0; i < 10000; i++) fputc('A' + (i % 26), f); fclose(f);


       size_t sizes[] = {1, 512, 4096}; for (int i =
       0; i < 3; i++) {
            long n = copy_file("records.dat", "copy.dat", sizes[i]); printf("buffer %zu
            bytes: %ld read() calls\n", sizes[i], n);
       }
       unlink("records.dat");
       unlink("copy.dat"); return
       0;
  }




Compile and run:

  gcc -std=c11 -Wall -Wextra -O2 copy_file.c -o copy_file
  ./copy_file
  strace -c -e trace=read,write,openat,close ./copy_file
<PARSED TEXT FOR PAGE: 7 / 14>
Expected read() count from the assignment:

  Buffer size                                             Expected read() calls
  1 byte                                                  10001
  512 bytes                                               21
  4096 bytes                                              4
The exact strace total can include reads performed by the C runtime and dynamic loader, so filter or inspect the
trace carefully. The program’s printed counter counts read() calls made inside copy_file().

Best buffer size
For this small test, 4,096 bytes gives only four read() calls and is a reasonable choice. A larger buffer may reduce
calls further but consumes more memory and may not improve performance after filesystem caching. Measure
several sizes on the target server before choosing a production value. Use the time command and repeat runs.



TASK 7 – Evaluate Process Control System Calls (4 Marks)
fork() creates a child process. The child receives a copy-on-write view of the parent address space and returns 0
from fork(); the parent receives the child PID. exec() replaces the current process image with a new program.
waitpid() waits for a child and collects its exit status. _exit() terminates a process immediately without flushing
inherited stdio buffers.

A shell starts a command by creating a child with fork(), then the child calls exec() to run the command. The
parent shell calls waitpid() when it needs to wait for a foreground command. A zombie is a terminated child whose
exit status has not yet been collected by its parent. An orphan is a child whose parent exits first; it is adopted by a
system process.

Complete the Code – process_demo.c
  #define _POSIX_C_SOURCE 200809L
  #include <stdio.h>
  #include <stdlib.h>
  #include <unistd.h>
  #include <sys/wait.h>


  int main(void)
  {
      printf("shell: running job 1\n"); fflush(stdout);


      pid_t pid = fork(); if (pid
      < 0) {
           perror("fork"); return
           1;
      }
      if (pid == 0) {
           execlp("sh", "sh", "-c", "echo job 1; exit 7", (char *)NULL); perror("execlp");
           _exit(127);
      }


      int status;
      if (waitpid(pid, &status, 0) < 0) { perror("waitpid");
           return 1;
      }
      if (WIFEXITED(status))
<PARSED TEXT FOR PAGE: 8 / 14>
     printf("job 1 exit status %d\n", WEXITSTATUS(status));


printf("shell: running job 2\n"); fflush(stdout);


pid = fork(); if
(pid < 0) {
<PARSED TEXT FOR PAGE: 9 / 14>
               perror("fork"); return
               1;
          }
               if (pid == 0)
                    _exit(3);


          if (waitpid(pid, &status, 0) < 0) { perror("waitpid");
               return 1;
          }
          if (WIFEXITED(status))
               printf("job 2 exit status %d\n", WEXITSTATUS(status));


          return 0;
    }




Compile and run:

    gcc -std=c11 -Wall -Wextra process_demo.c -o process_demo
    ./process_demo



Expected output (the order of child output can vary slightly due to scheduling):

    shell: running job 1 job
    1
    job 1 exit status 7 shell:
    running job 2 job 2 exit
    status 3



stdout must be flushed before fork() because buffered output is copied into the child. If both processes later flush
the copied buffer, a line may appear twice. Removing the second fflush() can duplicate “shell: running job 2” when
stdout is redirected to a file because stdout is then usually fully buffered. _exit(3) avoids flushing inherited stdio
buffers. Replacing _exit(3) with exit(3) may flush the copied buffer, causing the duplicate line. Redirecting output
to a file makes this buffering effect easier to observe.



TASK 8 – Evaluate CPU States and Protection (3 Marks)
The CPU normally runs an application in user mode. Privileged instructions are allowed only in kernel mode. A
mode bit identifies the current privilege level. A system call, trap or interrupt transfers control to the kernel through
a controlled entry point; after handling it, the CPU returns to user mode.

       Interrupt: an external event, such as a timer or device signal, asks the CPU to handle work.
       Trap/exception: a synchronous event caused by the current instruction, such as a system call or invalid
        operation.
       A malicious or faulty program cannot directly disable hardware interrupts in user mode because that operation
        is privileged. The kernel validates requests and controls device access.
       Memory protection uses virtual address spaces, page tables and access permissions. One process cannot
        normally read or overwrite another process’s memory.

For monitors, interrupt-driven sensor handling is preferable to continuous polling. Polling every p milliseconds can
detect an event up to approximately p milliseconds later (plus processing delay), while interrupts can respond
soon after the event. Polling also wastes CPU cycles and power. The RTOS must use bounded interrupt handlers
and prioritize alarm-related work to meet the 10 ms deadline.
<PARSED TEXT FOR PAGE: 10 / 14>
TASK 9 – Evaluate the Memory Hierarchy and I/O Systems (4 Marks)
    Level                                        Typical access time         Hospital use
                                                 (approximate)
                                                                             Current instructions, addresses
    CPU registers                                Less than 1 ns
                                                                             and immediate values
                                                                             Frequently used code and data;
 CPU cache (L1/L2/L3)                   About 1–30 ns                        cache patient-record indexes and
                                                                             hot metadata carefully
                                                                             Active applications, database
 Main memory (RAM)                      About 50–100 ns                      buffer pool and MRI image-
                                                                             processing buffers
                                                                             Database files, operating-system
 NVMe SSD                               About 20–200 microseconds
                                                                             files and active image datasets
                                                                             Large archival data and backup
                                        About 5–15 ms seek/rotational
 Hard disk                                                                   copies where access speed is less
                                        latency
                                                                             critical
                                        About 0.1–10+ ms or more,            Shared records, replicated data
 Network storage
                                        depending on network                 and partner-hospital exchange
These are broad illustrative ranges, not guaranteed values; actual access time depends on hardware, load,
caching and network distance.

Data placement and caching
      Keep the active MRI image and reconstruction working set in RAM while processing; stream large images
       from fast SSD storage.
      Keep frequently accessed database pages and indexes in the database buffer pool/RAM. Persist transactions
       safely to durable storage.
      Use SSD/NVMe for live patient records and frequently accessed scans. Use replicated network storage for
       shared records and backup/archive tiers for older data.
      Cache only data that can be invalidated safely. Patient-record caches must respect access permissions and
       freshness; do not let stale cached values replace the authoritative record.

MRI I/O method
Use DMA (Direct Memory Access) for large MRI transfers. The device transfers blocks between the device and
memory with limited CPU copying. Interrupt-driven I/O notifies the CPU when a transfer completes. Programmed
I/O makes the CPU repeatedly move or check data and is inefficient for large images.

For a 500 MiB image, interrupt-per-word would generate an enormous number of interrupts. Assuming 4-byte
words, 500 × 1024 × 1024 / 4 = 131,072,000 interrupts. DMA can transfer the block with a small number of
completion interrupts (often one or a few per transfer), so CPU overhead is dramatically lower. DMA requires
memory buffers and device support, but is the appropriate choice.



TASK 10 – Measure and Compare (4 Marks)
This task requires measurements on the student’s Linux system. Do not submit invented timings. Run the
following commands, record the values printed by your machine, and insert screenshots into the report.

A. System calls for different buffer sizes
     strace -c -e trace=read,write ./copy_file



Record read() calls for buffer sizes 1, 512 and 4096 bytes. The expected trend is that larger buffers sharply
reduce the number of calls. Runtime may not decrease in exact proportion because caching and storage speed
also matter.
<PARSED TEXT FOR PAGE: 11 / 14>
B. User-mode and kernel-mode time
  /usr/bin/time -v ./copy_file



Record “User time” and “System time”. User time is spent executing application code; system time is spent in the
kernel on the process’s behalf. Repeat the test at least three times and report the average or median.

C. Process and thread creation
  time ./process_benchmark 1000
  # If using a separate pthread benchmark:
  time ./thread_benchmark 1000



The assignment asks for the time to create 1,000 processes using fork() and 1,000 threads. The exact benchmark
source was not included in the supplied screenshots, so use your own small benchmark and document the
compiler and method. In general, thread creation is often faster and uses less memory because threads share an
address space; processes have separate address spaces and stronger isolation.

 Measurement                                 Your result                    Expected observation
                                                                            Highest count; approximately
  read() calls, 1-byte buffer                                               10,001 for the supplied 10,000-
                                                                            byte test
  read() calls, 512-byte buffer                                             Approximately 21
  read() calls, 4096-byte buffer                                            Approximately 4
  User time                                                                 Record from /usr/bin/time -v
  System time                                                               Record from /usr/bin/time -v
                                                                            Usually slower and more memory-
  1,000 fork() processes                                                    intensive than threads
                                                                            Usually faster/lighter, but still has
  1,000 threads
                                                                            stack and scheduling overhead
Threads are not always faster for every workload. Results depend on kernel version, CPU, memory, process
limits, thread stack size and system load. The measurements should support or challenge the earlier design
judgement rather than be assumed in advance.



TASK 11 – Recommend and Defend the Operating-System Plan (4 Marks)
 Part                                        Final recommendation                Services, protection and I/O
                                                                                 Fixed-priority/pre-emptive
                                                                                 scheduling, timers, watchdog,
                                             Small hard RTOS; microkernel-
 Bedside monitors                                                                interrupt-driven sensor I/O,
                                             style isolation where available
                                                                                 memory protection, secure boot
                                                                                 and signed updates.
                                                                                 App sandboxing, encryption,
                                             Managed Android or iPadOS-class     authentication, remote
 Nurses’ tablets
                                             mobile OS                           management, power management
                                                                                 and secure Wi-Fi.
                                                                                 Multi-user accounts, endpoint
                                             Managed Windows or Linux            security, encryption, audit, clinical
 Doctors’ workstations
                                             desktop OS                          app support and secure network
                                                                                 access.
                                                                                 Transactional database, role-based
                                             Linux server OS in a replicated     access, audit, backup, replication,
 Database
                                             cluster                             fail-over, RAID/storage monitoring
                                                                                 and network encryption.
                                             Linux multiprocessor server, with   SMP scheduling, high RAM,
 MRI server                                  clustered compute/storage if        NVMe, DMA, parallel processing,
<PARSED TEXT FOR PAGE: 12 / 14>
                                         workload requires                      job queues and access-controlled
                                                                                image storage.
                                                                                Mutual authentication, TLS
                                                                                encryption, authorization, audit
  Partner hospitals                       Secure distributed services / APIs
                                                                                trails, integrity checks and
                                                                                retry/queue handling.
The plan remains suitable for three hospitals because the monitor and endpoint designs are repeated locally,
while the server layer can scale horizontally. Each hospital should retain local capability for essential care if the
inter-hospital network fails. Patient records should replicate using tested consistency and recovery rules.

Limitations and risks
   A cluster can fail because of network partition, configuration error or corrupted replication; use monitoring,
    quorum rules and tested restore procedures.
   A hard RTOS does not guarantee safety by itself; the complete sensor, driver, application and hardware path
    must be validated.
   Centralized services can become bottlenecks; use load balancing, capacity planning and local emergency
    access.
   Security updates must be tested and rolled out safely, especially on monitors. Use staged updates and
    rollback.

Alternative: virtual machines on two large servers
Virtualization can reduce hardware cost and simplify management for database, application and records services.
However, it adds hypervisor scheduling, resource contention and another failure layer. Two physical hosts can
still be a common failure domain if storage or networking is shared. Do not move bedside hard-real-time alarm
control into ordinary virtual machines unless the platform proves bounded worst-case latency and isolation. Keep
monitors local; virtualize non-real-time server workloads with reserved CPU/memory, redundant hosts and tested
fail-over.



TASK 12 – Re-evaluate and Adapt the Design (Day-4 Design Challenge, 8 Marks)
A. Impact analysis (2 Marks)
Remote monitoring adds home devices that send readings over the internet. A cloud-based records service adds
another external service and network dependency. The system now needs secure device identity, encrypted
transmission, patient consent, authorization, reliable message queues, cloud availability, backup, audit and data-
retention controls. Home devices may have limited CPU, memory and battery, so they need a small embedded
OS and power-efficient communication.

B. Evaluation of the original design (2 Marks)
The original design is partly suitable: the hospital’s RTOS monitors, tablets, workstations and clustered servers
can remain. However, the original partner-hospital link alone does not fully address millions of remote devices,
home network interruptions or cloud service outages. A cloud service must not be placed in the critical 10 ms
alarm path. Local monitor alarms must continue even if internet access is lost.

C. Adaptation / revised design (2 Marks)
   Home monitoring device: retain a small embedded RTOS or reliable embedded Linux, selected according to
    its deadline and hardware. Perform local threshold checks and give local alerts where required.
   Connectivity: send readings through an authenticated mobile gateway or secure home Wi-Fi/cellular
    connection using TLS. Buffer readings locally when offline and forward them when connectivity returns.
   Cloud records: use a distributed, highly available cloud service with encrypted storage, role-based access,
    audit logs, backups and disaster recovery.
   Hospital integration: use an API gateway and message queue to validate, rate-limit and route incoming
    readings. Synchronize records with the hospital database using clear conflict-resolution and timestamp rules.
<PARSED TEXT FOR PAGE: 13 / 14>
     Protection: unique device certificates/keys, secure boot, signed firmware, least privilege, encryption in transit
      and at rest, consent management and revocation for lost devices.

D. Evidence-based defence (2 Marks)
Decision: MODIFY the original design, not fully retain or completely redesign it. Retain the local hard-RTOS
monitor architecture and hospital server cluster because they protect critical care and local availability. Add
embedded home devices, secure gateways, queued communication and a cloud records tier for scale. This
balances response time, reliability, privacy and growth. The cloud is used for remote data collection and record
access, not for the bedside monitor’s time-critical alarm decision. Validate the new design with latency tests,
outage/reconnection tests, security testing, load tests and recovery drills.



Conclusion
A smart hospital should use different operating-system types for different workloads. Hard real-time monitors
need deterministic response; mobile tablets need power management and secure applications; workstations need
interactive multitasking; database and MRI servers need reliable multiprocessor and clustered services.
Microkernel/RTOS isolation is preferred for monitor reliability, while a modular Linux server environment is
suitable for high-throughput data services. System calls, buffering, process control, CPU protection, memory
hierarchy and DMA all affect performance. The revised remote-monitoring design should extend the original
architecture with secure embedded devices and cloud services while keeping emergency alarms local.



Linux execution and GitHub submission checklist
     Create repository: CSA04-<RegisterNumber>-Assignment1.
     Create separate folders Task01 through Task12 (or Q1 through Q12).
     Save source files, shell scripts, configuration files, input/output files and screenshots in the relevant task
      folder.
     For C programs, record compiler version using gcc --version and compile with gcc -std=c11 -Wall -Wextra.
     Run programs on Linux and capture terminal output. For Task 6, also capture strace output; for Task 10,
      capture /usr/bin/time results.
     Create README.md with name, register number, Linux distribution/version, compiler version, exact
      compile/run commands and a short result note for every task.
     Commit each task separately with meaningful messages. Push the repository and paste the working GitHub
      URL on the assignment cover page.
     Replace the blank measurement fields with actual results and attach screenshots before submission.



Suggested README.md template
    # CSA04 Operating Systems – Assignment 1


    - Name: M. VENKATESH
    - Register Number: <your register number>
    - OS: <Linux distribution and version>
    - Compiler: <output of gcc --version>


    ## Task 6
    Compile: `gcc -std=c11 -Wall -Wextra copy_file.c -o copy_file` Run: `./copy_file`
    Trace: `strace -c -e trace=read,write ./copy_file` Result:
    Larger buffers reduce read() system calls.


    ## Task 7
    Compile: `gcc -std=c11 -Wall -Wextra process_demo.c -o process_demo` Run:
    `./process_demo`
<PARSED TEXT FOR PAGE: 14 / 14>
Result: fork() creates a child, exec() replaces its program, and waitpid() collects its exit status.


## Measurements
Add actual Task 10 results and screenshots here.