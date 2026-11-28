# Assignment 3 – Operating Systems

> Text-extracted version of the original uploaded DOCX. Page breaks are marked where available. Embedded images/formatting may not be represented.

<PARSED TEXT FOR PAGE: 1 / 20>
                                         OPERATING SYSTEMS
                                            ASSIGNMENT 3 – CO3
                                 Memory Management, Virtual Memory and Disk Management



 Student details                                                  Information
 Name                                                             KAMALESH K
 Register Number                                                  192525232
 Programme / Branch                                               B.Tech – AIML
 Course                                                           CSA04 – Operating Systems
 Assignment                                                       Assignment 3
 Submission Date                                                  15-11-2026


Q1 – Linking, Loading and Address Binding (6 Marks)

Problem context: A bank updates an encryption library. Every branch must receive a new executable. The
comparison below uses a small C program and a shared library.

1.1 Example program and library
  /* encrypt.h */
  #ifndef ENCRYPT_H
  #define ENCRYPT_H
  void encrypt_message(void);
  #endif


  /* encrypt.c */
  #include <stdio.h>
  void encrypt_message(void) { printf("Encryption
       library is running\n");
  }


  /* main.c */ #include
  "encrypt.h" int
  main(void) {
       encrypt_message(); return
       0;
  }



Build a static library and a dynamically linked shared library:

  # Static library
  gcc -c encrypt.c -o encrypt.o ar rcs
  libencrypt.a encrypt.o
  gcc main.c -L. -lencrypt -o bank_static


  # Shared library
  gcc -fPIC -c encrypt.c -o encrypt_pic.o gcc -shared
  -o libencrypt.so encrypt_pic.o
  gcc main.c -L. -lencrypt -Wl,-rpath,'$ORIGIN' -o bank_dynamic




1.2 Compare executable size and linked libraries
<PARSED TEXT FOR PAGE: 2 / 20>
ls -lh bank_static bank_dynamic libencrypt.a libencrypt.so
<PARSED TEXT FOR PAGE: 3 / 20>
  ldd ./bank_static ldd
  ./bank_dynamic



Expected interpretation: the static executable contains the library object code, so it is usually larger and does
not need libencrypt.so at run time. The dynamic executable is usually smaller and depends on libencrypt.so.
Exact sizes depend on the compiler, architecture and build options. ldd lists the shared-library dependencies of
a dynamically linked executable; a statically linked executable normally reports that it is not a dynamic
executable.

1.3 Load a library at run time using dlopen() and dlsym()
  /* runtime.c */
  #include <stdio.h>
  #include <dlfcn.h>

  typedef void (*encrypt_fn)(void); int

  main(void) {
      void *handle = dlopen("./libencrypt.so", RTLD_NOW);
      if (!handle) {
           fprintf(stderr, "dlopen error: %s\n", dlerror()); return 1;
      }


      dlerror(); /* clear previous error */
      encrypt_fn encrypt_message =
           (encrypt_fn)dlsym(handle, "encrypt_message");


      const char *error = dlerror(); if (error
      != NULL) {
           fprintf(stderr, "dlsym error: %s\n", error); dlclose(handle);
           return 1;
      }


      encrypt_message();
      dlclose(handle); return 0;
  }



  gcc runtime.c -o bank_runtime -ldl
  ./bank_runtime



The program opens the shared object only when it reaches dlopen(). dlsym() obtains the address of the named
function. dlclose() releases the handle when the function is no longer required.

1.4 Show loaded memory addresses
  ./bank_dynamic &
  PID=$!
  cat /proc/$PID/maps
  wait $PID



For a program that exits too quickly, add a short sleep in main() before inspecting /proc/PID/maps. The maps file
shows mapped executable and library regions, permissions and offsets. Run the command while the process is
still alive.
<PARSED TEXT FOR PAGE: 4 / 20>
1.5 Address binding, linker and loader
     Compile-time binding: addresses are fixed while compiling only when the target memory location is known in
      advance. It is uncommon for general-purpose modern processes.
     Load-time binding: the program is compiled with relocatable addresses. The loader adjusts address
      references when the program is placed in memory.
     Execution-time binding: address translation continues while the program runs, normally with hardware
      support such as the MMU. This supports relocation and virtual memory.
     Linker: combines object files and libraries, resolves external symbols and produces an executable.
     Loader: creates the process address space, maps executable segments and shared libraries, performs
      required relocations, and starts the program.

1.6 Evaluation and experimental investigation
    Aspect                                   Static linking                        Dynamic linking
    Executable size                          Usually larger                        Usually smaller
                                             Library code is duplicated across     Read-only shared-library pages
    Memory sharing
                                             separate executables                  can be shared
                                                                                   Loader must locate and map the
    Start-up                                 No run-time search for this library
                                                                                   library
                                                                                   Replace compatible shared library;
    Updating library                         Rebuild/redeploy executable
                                                                                   restart processes as needed
                                             Fewer run-time shared-library         Missing/incompatible library can
    Failure risk
                                             dependencies                          prevent start-up


To measure start-up time, execute each version repeatedly using /usr/bin/time. To compare memory, inspect
VmRSS in /proc/PID/status while each program is kept alive. Record the actual values from your machine; do
not copy invented measurements.

     /usr/bin/time -f "elapsed=%e seconds max-RSS=%M KB" ./bank_static
     /usr/bin/time -f "elapsed=%e seconds max-RSS=%M KB" ./bank_dynamic



Two copies of a dynamic program can map the same shared-library file. The operating system can share clean
read-only library pages between the processes. If the library is missing, the dynamic program may fail to start or
dlopen() will return NULL; the program should report the error and avoid calling a missing function.

Conclusion
For a bank that frequently updates its encryption component, dynamic linking is generally preferable because a
compatible shared library can be updated without rebuilding every branch executable, and read-only library
pages can be shared. The bank must manage library versions, permissions, deployment and rollback carefully.
A statically linked build is useful when a self-contained executable is more important than easy library updates.

Alternative concept: load the library only when needed
Using dlopen() only when encryption is requested can reduce start-up work and avoid mapping the library in
runs that never use encryption. However, the first encryption request has extra loading and symbol-lookup
latency. The program must check dlopen() and dlsym() errors and provide a safe fallback. This is useful when
the feature is optional, but less suitable when every transaction needs encryption immediately.
<PARSED TEXT FOR PAGE: 5 / 20>
Q2 – Paging (8 Marks)
Problem context: A multi-user college server runs programs of different sizes. Paging allows a process to
occupy non-contiguous physical frames.

2.1 External fragmentation and address translation
In contiguous allocation, free memory may be split into small holes. Even when total free memory is sufficient, a
process may not fit into any one hole. This is external fragmentation.

 Contiguous physical memory example                        Meaning
 Used 10 MB | Free 2 MB | Used 8 MB | Free 3 MB |          Total free = 5 MB, but a 4 MB contiguous request
 Used 12 MB                                                cannot fit
 Paging: page 0 → frame 5; page 1 → frame 2; page
 2 → frame 7                                               The process pages can be placed in separate frames



For page size P, split a logical address A into page number p = floor(A/P) and offset d = A mod P. The page
table maps p to frame f. Physical address = f × P + d. If the page-table entry is invalid or not present, the
address causes an invalid-address condition or page fault, depending on the reason.

2.2 Page-table size for 32-bit and 48-bit address spaces
Assumption: byte-addressable virtual address space, 4 KB pages (2^12 bytes), and one 4-byte page-table entry.
This is a theoretical single-level page table; real 48-bit systems commonly use multi-level tables and may
support fewer virtual-address bits.

 Address width                Virtual pages                Page-table bytes             Approximate size
 32-bit                       2^(32−12) = 2^20             2^20 × 4 = 4,194,304         4 MiB
                                                           2^36 × 4 =
 48-bit                       2^(48−12) = 2^36             274,877,906,944              256 GiB



2.3 Effective memory-access time (EAT) with TLB
Let memory access time be m and TLB lookup time be t. On a TLB hit, time = t + m. On a miss with a one-level
page table, time = t + 2m (one page-table memory access and one data access). Therefore EAT = h(t + m) + (1
– h)(t + 2m), where h is the TLB hit ratio.

Example assumption: m = 100 ns and t = 10 ns. At 80% hit ratio: EAT = 0.8(110) + 0.2(210) = 130 ns. At 95%:
115 ns. At 99%: 111 ns. Without a TLB, one-level paging needs approximately 2m = 200 ns per reference.

2.4 Page-size evaluation
 Page size                              Advantages                            Disadvantages
                                        Less internal waste for small         More pages and larger page
 1 KB
                                        allocations                           tables; more TLB pressure
                                        Common balance between                May still create many page-table
 4 KB
                                        overhead and waste                    entries for large memory
                                                                              Can waste more memory inside a
                                        Fewer page-table entries; useful
 2 MB                                                                         page; allocation and fragmentation
                                        for large contiguous workloads
                                                                              constraints


Paging removes external fragmentation because any free frame can hold a page. Internal fragmentation
remains, especially in the final page of a process. Multi-level page tables allocate lower-level tables only for
used address regions. Hashed page tables use a hash of the virtual page number. Inverted page tables keep
an entry per physical frame rather than one entry per virtual page. Protection bits control read/write/execute
access; shared pages let processes map the same physical page, commonly for shared libraries.
<PARSED TEXT FOR PAGE: 6 / 20>
2.5 Complete the supplied C program
    #include <stdio.h>


    #define PAGE_SIZE 1024
    #define PAGES 8


    /* Frame number, or -1 when the page is not in memory. */ int
    page_table[PAGES] = {5, 2, -1, 7, 0, -1, 3, -1};


    int main(void) {
          unsigned logical[] = {0, 1500, 3100, 6200, 9000, 2049}; int count =
          sizeof(logical) / sizeof(logical[0]);


          for (int i = 0; i < count; i++) { unsigned p =
               logical[i] / PAGE_SIZE; unsigned d =
               logical[i] % PAGE_SIZE;


               if (p >= PAGES || page_table[p] == -1) {
                      printf("%u -> page %u offset %u: invalid address/page fault\n", logical[i], p, d);
               } else {
                      unsigned physical = (unsigned)page_table[p] * PAGE_SIZE + d; printf("%u -> page
                      %u offset %u: physical %u\n",
                              logical[i], p, d, physical);
               }
          }
          return 0;
    }




Compile and run:

    gcc paging.c -o paging
    ./paging



With the page table shown, the valid physical addresses are: 0 → 5120; 1500 → 2524; 3100 → page 3, offset
28, physical 7196; 6200 → page 6, offset 56, physical 3128; 9000 is outside the 8-page logical range; 2049 →
page 2, which is not present. The assignment’s printed expected output labels 2049 as page 2 and reports a
physical address 1, but its displayed page table marks page 2 as −1. The correct program must therefore report
page 2 as not present/page fault rather than inventing a physical frame.

Change PAGE_SIZE to 2048 and recompute p = A/2048 and d = A%2048. The page table still has eight entries,
so the logical range becomes 0–16383. Re-run the program and include the actual output screenshot.

2.6 Experimental investigation and conclusion
       For each page size (1 KB, 4 KB and 2 MB), generate 100 random process sizes and compute internal waste
        as allocated page capacity minus requested bytes.
       Measure EAT for TLB hit ratios 80%, 95% and 99% using the stated formula and your measured
        memory/TLB timings.
       On Linux, obtain the system page size with getconf PAGESIZE. Inspect a process with /usr/bin/time -v and
        record its major/minor page faults.
       Test the first byte of a valid page, the last byte of that page and the first byte beyond the process limit. The
        last case should be rejected or fault according to the mapping.

Conclusion: 4 KB is a practical general-purpose choice for a mixed college-server workload because it balances
internal fragmentation, page-table size and TLB use. Large pages can be enabled selectively for large memory-
intensive workloads after measurement.
<PARSED TEXT FOR PAGE: 7 / 20>
Alternative concept: inverted page table
An inverted page table has approximately one entry per physical frame, so its storage is proportional to physical
memory rather than the total virtual address space of every process. Translation may require hashing or
searching by (process ID, virtual page number), which can be slower than a direct multi-level page-table walk. A
hash table reduces the average lookup cost but requires collision handling.
<PARSED TEXT FOR PAGE: 8 / 20>
Q3 – Segmentation (6 Marks)
Problem context: Student programs contain separate code, stack and data regions. Segmentation represents
these logical regions separately.

3.1 Segment-table translation
A logical address is (segment number s, offset d). Each segment-table entry contains base and limit. If d is
greater than or equal to limit, the address is invalid and the CPU raises a protection/segmentation fault.
Otherwise physical address = base + d.

 Segment                   Base                       Limit               Example valid          Physical address
                                                                          offset
 Code                      10000                      4000                120                    10120
 Data                      20000                      2000                500                    20500
 Stack                     30000                      1000                999                    30999


For example, data segment offset 2200 is invalid because 2200 is not less than its limit of 2000.

3.2 Segmentation with paging
In segmented paging, the segment number selects a segment-table entry. That entry points to a page table for
the segment. The offset is split into page number and page offset. The page table maps the segment page to a
physical frame; physical address = frame × page size + page offset. This supports logical segments while
avoiding the need for each entire segment to occupy one contiguous physical region.

3.3 Linux process memory map
  # Start a long-running process, then inspect it sleep 300
  &
  PID=$!
  cat /proc/$PID/maps
  kill $PID



For a program with code, heap and stack, /proc/PID/maps lists mapped regions and permissions. Typical
mappings include executable text (r-x), read-only data (r--), writable data/heap (rw-), shared libraries, and stack.
Exact addresses vary because of ASLR and system configuration.

3.4 Evaluation
 Scheme                                      Strength                             Limitation
                                                                                  Does not directly represent logical
                                             No external fragmentation; simple
 Pure paging                                                                      code/data/stack segments; internal
                                             fixed-size allocation
                                                                                  waste
                                             Matches programmer’s logical
                                                                                  External fragmentation; variable-
 Pure segmentation                           view; segment-level protection and
                                                                                  sized allocation
                                             sharing
                                             Logical segments plus paging’s       More translation structures and
 Segmented paging
                                             non-contiguous allocation            address-translation steps


Segments can be protected independently. Read-only code can be shared by multiple processes, while each
process keeps its own writable data and stack. Pure segmentation may create external fragmentation because
segments have different sizes. Paging is therefore commonly preferred for physical-memory allocation.
<PARSED TEXT FOR PAGE: 9 / 20>
3.5 Experimental investigation
   Choose eight (segment, offset) pairs and manually check each against its base and limit. Verify the same
    results with a small program.
   Trigger an invalid access in a controlled test program, such as reading beyond a deliberately allocated
    region. Linux may terminate the process with SIGSEGV; do not use arbitrary kernel or system memory
    addresses.
   Simulate loading and removing 20 random-sized segments. Track free holes and total free memory to
    demonstrate external fragmentation.
   Compare table storage: a segment table needs one entry per segment; a page table needs entries per
    virtual page; segmented paging needs segment entries plus page tables for the segments.

Conclusion
Modern operating systems rely mainly on paging for physical-memory management because fixed-size frames
eliminate external fragmentation and simplify allocation. Segmentation remains useful as a logical protection
and organization concept, and some architectures combine segmentation with paging.

Alternative concept: use pure paging
With pure paging, code, data and stack are all divided into pages. External fragmentation is eliminated, but
internal fragmentation can occur in the last page of each region. Sharing and protection are implemented
through page-table permissions and shared physical frames. The page tables may be larger than a small
segment table, but multi-level paging avoids allocating tables for unused address ranges.
<PARSED TEXT FOR PAGE: 10 / 20>
Q4 – Virtual Memory and Demand Paging (8 Marks)
Problem context: A medical-imaging program needs 24 GB of virtual memory on a laptop with 16 GB RAM.
Demand paging loads a page into RAM only when it is accessed.

4.1 Page-fault handling steps
1. CPU references a virtual page whose present bit is not set, causing a page-fault trap.
2. The operating system checks whether the address is valid and whether the process has permission.
3. If invalid, the OS terminates or signals the process. If valid, it locates the page in the executable, mapped
   file or swap area.
4. The OS obtains a free frame. If none is free, it selects a victim page and writes it to storage if it is dirty.
5. The required page is read into the selected frame.
6. The OS updates the page table and TLB, then restarts the faulting instruction.

4.2 Effective access time with page faults
Assume memory access time = 100 ns and average page-fault service time = 100 ms = 100,000,000 ns.
Approximate EAT = (1 − p) × 100 ns + p × 100,000,000 ns, where p is the page-fault probability. This simplified
model ignores extra page-table/TLB costs and assumes every fault has the same service time.

    Page-fault rate                          Calculation                       Approximate EAT
    1 in 1,000,000 (p=0.000001)              99.9999 + 100                     200.0 ns
    1 in 100,000 (p=0.00001)                 99.999 + 1,000                    1,100.0 ns
    1 in 1,000 (p=0.001)                     99.9 + 100,000                    100,099.9 ns


Even a small page-fault rate can greatly increase average access time because storage access is much slower
than RAM.

4.3 Copy-on-write, thrashing and working set
     Copy-on-write (COW): after fork(), parent and child initially share read-only physical pages. When either
      process writes to a shared page, the OS creates a private copy. This avoids copying every page
      immediately and makes fork() faster.
     Thrashing: the system spends most of its time moving pages between RAM and storage instead of
      executing useful work. It occurs when active working sets exceed available frames.
     Working set: the set of pages a process has referenced during a recent time window. Giving a process
      enough frames for its working set reduces repeated faults.

4.4 Evaluation and design decisions
A 24 GB virtual address-space requirement does not mean all 24 GB must be resident in RAM simultaneously.
Demand paging can keep only the active pages in the 16 GB physical memory, while inactive pages remain
backed by files or swap. Performance depends on locality and the resident working set. If the application
actively touches more memory than RAM can hold, page faults and storage traffic may become severe.

     The OS can allocate frames using equal allocation or proportional allocation based on process size/priority.
      Working-set or page-fault-frequency feedback is more adaptive.
     To detect thrashing, the OS can monitor page-fault frequency, reclaim pressure, swap activity and CPU
      utilization. It can reduce the degree of multiprogramming, reclaim memory, or terminate a process under
      severe pressure.
     For a real-time or latency-sensitive workload, demand paging may be unsuitable for critical paths. Pre-
      faulting/locking required pages can avoid unpredictable page faults.

4.5 Experimental investigation
    # Inspect system page size and page-fault counters
<PARSED TEXT FOR PAGE: 11 / 20>
  getconf PAGESIZE
  /usr/bin/time -v ./memory_test


  # Inspect a running process
  grep -E 'VmRSS|VmSize|VmSwap' /proc/PID/status
  cat /proc/PID/stat



Create a memory test that touches one byte per page first in sequential order and then in a pseudo-random
order. Count first-touch faults or use getrusage(RUSAGE_SELF) to collect ru_minflt and ru_majflt. Run with
increasing memory limits in a virtual machine or controlled container. Do not deliberately exhaust the host
computer’s memory.

For COW, record memory before and after fork(), then write to a subset of pages in the child and compare
resident memory/page-fault counts. Plot the number of faults against the number of frames or memory limit.

Conclusion
For the radiologist, improving locality and ensuring the active working set fits in RAM is usually better than
simply relying on swap. If the program repeatedly accesses a large 24 GB working set, adding RAM may be
necessary. If it accesses data in smaller regions, demand paging and a well-designed streaming workflow can
allow it to run with 16 GB.

Alternative concept: machine with 32 GB RAM
With 32 GB RAM, the full 24 GB working set may fit in memory, reducing page faults and storage traffic. The
trade-off is hardware cost and power. Compare the measured page-fault rate on the 16 GB and 32 GB systems
using the same workload; calculate EAT with the same formula and measured fault service time.
<PARSED TEXT FOR PAGE: 12 / 20>
Q5 – Page-Replacement Techniques (8 Marks)
Problem context: A web server caches frequently used pages. When all frames are full, the OS chooses a page
to remove.

5.1 Algorithms
       FIFO: replace the page that has been in memory the longest, regardless of how often it is used.
       LRU: replace the page whose most recent use was farthest in the past.
       Optimal: replace the page whose next use is farthest in the future. It is a theoretical lower bound because
        the future reference string is not known in advance.
       Clock/second chance: pages are arranged in a circular list. A reference bit of 1 is cleared and the hand
        moves on; a page with bit 0 is selected. This approximates LRU with low overhead.

5.2 Complete the supplied C program
    #include <stdio.h>
    #define MAXF 8


    int find(const int f[], int n, int page) { for (int i = 0; i <
          n; i++)
                 if (f[i] == page) return i; return
          -1;
    }


    int fifo(const int ref[], int len, int frames) { int f[MAXF],
          used = 0, next = 0, faults = 0; for (int i = 0; i < len; i++) {
                 if (find(f, used, ref[i]) >= 0) continue; faults++;
                 if (used < frames) f[used++] = ref[i];
                 else { f[next] = ref[i]; next = (next + 1) % frames; }
          }
          return faults;
    }


    int lru(const int ref[], int len, int frames) { int f[MAXF],
          last[MAXF], used = 0, faults = 0; for (int i = 0; i < len; i+
          +) {
                 int k = find(f, used, ref[i]);
                 if (k >= 0) { last[k] = i; continue; }


                 faults++;
                 if (used < frames) { f[used] =
                      ref[i]; last[used] = i;
                      used++;
                 } else {
                      int victim = 0;
                      for (int j = 1; j < frames; j++)
                             if (last[j] < last[victim]) victim = j; f[victim] = ref[i];
                      last[victim] = i;
                 }
          }
          return faults;
    }


    int optimal(const int ref[], int len, int frames) { int f[MAXF],
          used = 0, faults = 0;
          for (int i = 0; i < len; i++) {
                 if (find(f, used, ref[i]) >= 0) continue; faults++;
<PARSED TEXT FOR PAGE: 13 / 20>
           if (used < frames) { f[used++] = ref[i]; continue; }


           int farthest = -1, victim = 0;
           for (int j = 0; j < frames; j++) { int next = len
                  + 1;
                  for (int t = i + 1; t < len; t++)
                        if (ref[t] == f[j]) { next = t; break; }
                  if (next > farthest) { farthest = next; victim = j; }
           }
           f[victim] = ref[i];
      }
      return faults;
  }


  int main(void) {
                          int ref[] = {7, 0, 1, 2, 0, 3, 0, 4, 2, 3,
                                        0, 3, 2, 1, 2, 0, 1, 7, 0, 1};
      int len = sizeof(ref) / sizeof(ref[0]);


      for (int fr = 3; fr <= 4; fr++)
           printf("%d frames: FIFO %d, LRU %d, Optimal %d\n", fr,
                      fifo(ref, len, fr), lru(ref, len, fr), optimal(ref, len, fr));


      int belady[] = {1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5};
      printf("Belady string: FIFO: 3 frames %d faults, 4 frames %d faults\n", fifo(belady, 12, 3),
                fifo(belady, 12, 4));
      return 0;
  }




Compile and run:

  gcc replacement.c -o replacement
  ./replacement



The assignment provides expected results: reference string with 3 frames – FIFO 15, LRU 12, Optimal 9; with 4
frames – FIFO 10, LRU 10, Optimal 8. Belady string – FIFO 3 frames 9 faults and 4 frames 10 faults. Compare
your program output with these values and investigate any difference before submission.

5.3 Belady’s anomaly and evaluation
Belady’s anomaly is the surprising situation in which FIFO produces more page faults after the number of
frames is increased. FIFO does not preserve the inclusion property: the set of pages in memory with fewer
frames is not guaranteed to be a subset of the set with more frames. LRU and Optimal are stack algorithms and
do not show this anomaly.

Optimal is best in fault count for a known reference string, but it cannot be implemented exactly online because
future references are unknown. LRU uses past behaviour as a prediction of future behaviour. Exact LRU can
require timestamps or a stack update on every reference; hardware reference bits and the Clock algorithm
reduce this overhead.
<PARSED TEXT FOR PAGE: 14 / 20>
5.4 Strong locality and random access
 Workload                                                Expected behaviour
                                                         LRU and Clock usually perform well because recently
 Strong locality
                                                         used pages are likely to be used again.
                                                         Locality is weak; all algorithms may have high fault
 Random access
                                                         counts. Optimal remains the theoretical benchmark.
                                                         Simple and low overhead, but can evict frequently
 FIFO
                                                         reused pages and can show Belady’s anomaly.


Generate a locality-heavy reference string by repeatedly accessing a small working set with occasional new
pages. Generate a random string from a larger page range for the random workload. Test 3–10 frames and plot
faults versus frames for each algorithm. Measure 100,000 references using
clock_gettime(CLOCK_MONOTONIC). Record your own timings.

Conclusion / engineering decision
For a web server, LRU or a practical approximation such as Clock is a reasonable choice because recent
access is a useful signal of future reuse and the policy avoids the high per-reference overhead of exact LRU.
The final choice should be supported by measured fault counts and run time for the server’s real workload.

Alternative concept: Clock instead of exact LRU
Clock keeps a reference bit per frame and advances a circular pointer. It generally needs constant, small work
per replacement scan and only one bit per frame, while exact LRU needs more metadata and frequent updates.
Clock may evict a page that is not the mathematically least-recently-used page, so it can have slightly more
faults than exact LRU. It is often a good engineering trade-off.
<PARSED TEXT FOR PAGE: 15 / 20>
Q6 – Disk Management (4 Marks)
Problem context: A hospital records server must start reliably, survive disk failure and have enough swap space
for peak load.

6.1 Disk preparation and boot process
     Low-level formatting: prepares physical sectors/tracks and is normally performed by the drive manufacturer.
     Partitioning: divides a disk into logical regions using a partition table such as GPT.
     Logical formatting: creates a file system (for example ext4 or XFS) inside a partition so files and directories
      can be stored.
     Boot block: contains or locates the code needed to continue the boot process. Firmware starts the
      bootloader, which loads the Linux kernel and initramfs; the kernel initializes devices and mounts the root file
      system.

6.2 Bad blocks
Modern drives maintain spare sectors and use error-correction and remapping to handle defective sectors. The
OS and file system can also detect I/O errors and avoid using damaged blocks. Administrators should monitor
SMART/drive health, keep backups, replace failing drives promptly and never treat RAID as a substitute for
backup.

6.3 RAID comparison
    RAID                        Usable capacity for N        Failure tolerance            Notes
                                equal disks
                                                                                          High performance, no
    RAID 0                      N × disk size                None
                                                                                          redundancy
                                Approximately one disk                                    Good read availability;
    RAID 1                                                   One disk in a mirror pair
                                size for a two-way mirror                                 capacity is reduced
                                                                                          Parity overhead; write
    RAID 5                      (N−1) × disk size            One disk
                                                                                          penalty
                                                             At least one; depends on     Mirroring plus striping;
    RAID 10                     (N/2) × disk size
                                                             which disks fail             strong performance


For six 4 TB disks, nominal usable capacities are: RAID 0 = 24 TB; RAID 5 = 20 TB; RAID 10 = 12 TB (three
mirrored pairs). RAID 1 across six disks as a single six-way mirror provides 4 TB usable, although practical
RAID 1 layouts vary by controller.

Recommendation: RAID 10 is a strong choice for a hospital records server when write performance and
predictable recovery are important. RAID 6 is also worth considering when surviving two disk failures and
maximizing capacity are priorities. Use tested backups and off-site copies in either case.

6.4 Swap space
Swap can be a dedicated partition or a swap file. A dedicated partition is simple and separate from the file
system; a swap file is easier to resize and manage. Place swap on reliable storage and monitor actual memory
pressure. Swap sizing depends on RAM, workload, hibernation needs and policy; do not assume swap
automatically improves performance.

6.5 View partitions and swap on Linux
    lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS
    sudo      fdisk   -l
    swapon --show
    free -h
    cat /proc/swaps
<PARSED TEXT FOR PAGE: 16 / 20>
6.6 RAID capacity and reliability calculations
For six 4 TB disks: RAID 0 = 24 TB; RAID 1 (six-way mirror) = 4 TB; RAID 5 = 20 TB; RAID 10 = 12 TB; RAID 6
= (6−2)×4 = 16 TB. These are decimal manufacturer capacities before file-system and metadata overhead.

If each disk has independent probability q of failing during a chosen interval, a two-disk mirror loses data only if
both members fail before repair. Under a simplified independent model, probability = q². RAID 5 can lose data if
a second disk fails while rebuilding after the first failure; RAID 6 can survive any two disk failures. Real risk also
depends on correlated failures, rebuild time, latent sector errors and controller faults.

Measure read speed using a safe test file on a non-production test disk. Use tools such as fio only with a clearly
specified test file; never run destructive raw-device tests on a live hospital server. Compare SSD and HDD with
the same block size, queue depth and workload.

Conclusion
For a hospital records server, use redundant storage such as RAID 10 or RAID 6, a monitored swap
configuration appropriate to workload, a reliable boot arrangement and regular tested backups. RAID protects
availability against some disk failures but does not protect against accidental deletion, malware or site-wide
disaster.

Alternative concept: RAID 6 instead of RAID 5
With six 4 TB disks, RAID 6 provides 16 TB usable capacity and can survive any two disk failures. RAID 5
provides 20 TB but survives only one disk failure. RAID 6 has additional parity calculation and write overhead,
but the extra fault tolerance can be valuable for large disks and long rebuild times.
<PARSED TEXT FOR PAGE: 17 / 20>
Q7 – Design a Memory-Management Plan from First Principles (10 Marks)
Problem context: A smart-factory edge device has 2 GB RAM and no swap. It runs a real-time control task, a
machine-learning task requiring 1.5 GB, and a logging task. The control task must never be delayed by a page
fault.

Stage 1 – Interpret the problem (2 marks)
 Task                                  Memory/timing requirement             Can tolerate page faults?
                                       Small, bounded memory; strict         No. Critical code/data must be
 Real-time control
                                       deadline                              resident and locked.
                                                                             Potentially, if not on the critical
                                       Up to 1.5 GB; high memory             control path; avoid unpredictable
 Machine-learning
                                       demand                                faults during inference if latency
                                                                             matters.
                                                                             Can tolerate bounded delays and
 Logging                               Buffer-based; variable load           can drop/defer low-priority logs if
                                                                             necessary.


Measurable requirements: control-loop worst-case execution time must remain below its deadline; no major or
minor page fault should occur in the locked control path after initialization; total committed memory must remain
within the 2 GB physical budget; logging must not block control; ML must use a defined memory cap.

Stage 2 – Compare candidate mechanisms (3 marks)
 Mechanism                             How it works                          Suitability
                                                                             Simple for fixed regions but
                                       Each task gets one continuous
 Contiguous allocation                                                       difficult to resize; external
                                       physical region
                                                                             fragmentation can occur.
                                                                             Flexible and avoids external
                                       Fixed-size pages map virtual to
 Paging                                                                      fragmentation, but page faults
                                       physical frames
                                                                             introduce unpredictable delay.
                                                                             Useful for protection/organization,
                                       Separate logical regions such as
 Segmentation                                                                but variable-sized allocation can
                                       code, data and stack                  fragment memory.
                                                                             Good for flexible workloads,
 Demand paging                         Load pages only when accessed         unsuitable for strict real-time
                                                                             control paths.


Recommended design: reserve a fixed physical memory region for the control task and lock its pages using an
appropriate real-time/Linux mechanism (for example mlockall() after checking limits). Pre-fault and initialize the
required memory before enabling the control loop. Keep ML in a separate process with a strict memory limit and
bounded model/input buffers. Use a bounded logging ring buffer and a low scheduling priority.

Stage 3 – Implement and verify (3 marks)
Illustrative C program: lock the current and future process mappings, touch a preallocated buffer before entering
the critical loop, and measure loop duration. Run with appropriate privileges and RLIMIT_MEMLOCK settings.
This is a teaching example, not a complete certified real-time system.

  #define _GNU_SOURCE
  #include <stdio.h>
  #include <stdlib.h>
  #include <string.h>
  #include <sys/mman.h>
  #include <time.h>
  #include <unistd.h>
<PARSED TEXT FOR PAGE: 18 / 20>
    #define BUFFER_SIZE (4 * 1024 * 1024)


    static double elapsed_ms(struct timespec a, struct timespec b) { return (b.tv_sec -
          a.tv_sec) * 1000.0 +
                     (b.tv_nsec - a.tv_nsec) / 1000000.0;
    }


    int main(void) {
          char *buffer = malloc(BUFFER_SIZE);
          if (!buffer) { perror("malloc"); return 1; }


          if (mlockall(MCL_CURRENT | MCL_FUTURE) != 0) {
                perror("mlockall");
                free(buffer); return
                1;
          }


          /* Pre-touch each page before starting the time-critical loop. */ long page =
          sysconf(_SC_PAGESIZE);
          for (size_t i = 0; i < BUFFER_SIZE; i += (size_t)page) buffer[i] = 0;


          struct timespec start, end;
          clock_gettime(CLOCK_MONOTONIC, &start);


          volatile unsigned long sum = 0; for (int i
          = 0; i < 1000000; i++)
                sum += (unsigned char)buffer[(i * 64) % BUFFER_SIZE];


          clock_gettime(CLOCK_MONOTONIC, &end);
          printf("sum=%lu elapsed=%.3f ms\n", sum, elapsed_ms(start, end));


          munlockall();
          free(buffer);
          return 0;
    }



    gcc realtime_memory.c -o realtime_memory
    ulimit -l
    ./realtime_memory



For verification, compare repeated worst-case loop timings with and without memory locking under the same
load. Record maximum and percentile latency, not just the average. Check page-fault counters before and after
the critical section using getrusage(). Simulate ML and logging allocations separately, and verify that the control
task retains its reserved memory.

Stage 4 – Defend the design (2 marks)
       If another 500 MB task is added, do not take memory from the control reservation. Reduce the ML
        model/batch size, compress or stream model data, or reject/defer the new task unless a memory budget is
        redesigned.
       One limitation: locking memory reduces the amount available to other tasks and can cause allocation failure
        if the system is overcommitted. The system still needs CPU scheduling, interrupt-latency and device-I/O
        analysis to provide real-time guarantees.
       No swap means the system cannot move inactive pages to disk to relieve pressure. The design must use
        strict memory budgets, bounded queues and predictable failure handling.
<PARSED TEXT FOR PAGE: 19 / 20>
Conclusion
The safest plan is to keep the real-time control task’s working set resident and locked, pre-fault its memory
before operation, isolate and cap the ML task, and use bounded low-priority logging. Paging remains useful for
non-critical tasks, but demand paging must not be allowed to introduce unpredictable faults into the control loop.

Alternative concept: real-time OS with no virtual memory
A real-time operating system with statically allocated or locked physical memory can give the control task more
predictable timing because it avoids demand-paging delays. The ML task would have to fit into the remaining
physical memory or use a smaller/streamed model. Adding tasks becomes harder because memory must be
planned in advance, but the control task’s worst-case delay is easier to bound.
<PARSED TEXT FOR PAGE: 20 / 20>
Final Submission Checklist
   Fill in register number and submission date on the cover page.
   Create the required public/private GitHub repository using the exact naming format stated in the
    assignment: CSA04-<RegisterNumber>-Assignment3.
   Create a separate folder for each task and include source code, scripts, configuration files, input files,
    command outputs and screenshots.
   Compile and execute every C program on your Linux system. Save terminal screenshots showing
    commands and outputs.
   For measurement-based tasks, record actual start-up time, memory use, page faults, page-replacement
    timings and disk speeds from your own machine. Do not submit example assumptions as measured results.
   Include a README.md with your name, register number, compiler/version, Linux distribution/version, exact
    compile/run commands and a short result note for each task.
   Commit work progressively, with at least one meaningful commit per task.
   Paste the working GitHub repository link in the assignment cover/report. The PDF states that an assignment
    without a working GitHub link will not be evaluated.
   Be prepared to explain the design, code, calculations and results during assessment verification.



Important note about evidence
This document provides explanations, sample code and calculation methods. It cannot truthfully provide
measurements from your own laptop or Linux environment. Run the experiments, replace any sample/illustrative
values with your measured results, and attach genuine screenshots before submission.