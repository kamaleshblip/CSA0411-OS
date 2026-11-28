# Assignment 4 – Operating Systems

> Text-extracted version of the original uploaded DOCX. Page breaks are marked where available. Embedded images/formatting may not be represented.

<PARSED TEXT FOR PAGE: 1 / 24>
                            SIMATS ENGINEERING
                             OPERATING SYSTEMS
                             ASSIGNMENT 4 – CO4
         OPTIMISING FILE STORAGE AND DISK ACCESS

Name                    Kamalesh K
Register Number         192525232
Course                  Operating Systems (CSA04)
Course Outcome          CO4 – Optimise various file allocation strategies and disk scheduling
                        algorithms to identify optimal methods for enhancing system
                        performance
Nature of Assignment    Individual (One Week), Total Marks: 50
Bloom’s Level           K5 – Evaluate
Environment             Ubuntu 24.04 LTS (Linux), gcc 13.3.0
Compile command         gcc -std=c11 -Wall -Wextra file.c -o file
GitHub Repository       CSA04-192511406-Assignment4 (link:
                                                        )

Contents: Task 1 File-System Design Review (6) · Task 2 From Workload to File-Allocation
Method (8) · Task 3 Modern File Systems (9) · Task 4 Disk Scheduling Algorithms (7) · Task 5
Distributed and Cloud-Based Storage (7) · Task 6 Design Challenge (13) · Appendix: Repository
structure.
All programs were compiled with gcc -std=c11 -Wall -Wextra with no warnings and executed;
every output shown is real program output. Code listings use a smaller monospaced size so
that lines do not wrap.




                            V.Sangavan | 192511406 | Page 1
<PARSED TEXT FOR PAGE: 2 / 24>
TASK 1 – FILE-SYSTEM DESIGN REVIEW (6 Marks)
Task 1.1 – Evaluate the Proposal (2 Marks)
The proposal is: one flat directory for all 12,000 students, file names chosen freely by students,
contiguous allocation for every file, and no access control. Seven weaknesses:
#     Aspect           Weakness in the proposal                   Consequence
1     Name clashes     A single directory needs globally unique Overwrites or rejected saves;
                       names. Thousands of students will save students must invent odd names.
                       “assignment.docx”, “report.pdf”.
2     Search time      A flat directory is searched linearly:     Open and list operations slow
                       about n/2 = 6,000 comparisons on           down as the college grows.
                       average, 12,000 in the worst case, i.e.
                       O(n).
3     Contiguous       A file needs one run of free blocks.       External fragmentation, copying
      growth           Growing a file means moving it or          on growth, wasted preallocation.
                       reserving extra space in advance.
4     Protection and   No access control: any student can read, Privacy breach, plagiarism,
      privacy          change or delete any other student’s files accidental or malicious deletion.
                       (marks, reports, exam answers).
5     Backup and       One huge directory is a single unit: no Slow full backups; restoring one
      recovery         per-user or incremental backup. Damage student means restoring all.
                       to the directory loses every name.
6     Sharing          No groups or links. Group-project files    Duplicate copies, version
                       can only be shared by copying, or by       conflicts.
                       opening everything to everyone.
7     Administration   No quotas, ownership or attributes, so     Disk-full failures for all 12,000
                       one student can fill the disk and nobody   users.
                       can be held responsible.

Task 1.2 – Improve the Design (3 Marks)
Directory structure (tree, with controlled links forming an acyclic graph). A hierarchical tree
is used by year, department and register number, with a separate area for group projects:
/
├─ home/
─  └── students/
│
│      └── 2025/
│          └──
           CSE/
│             └── 192511406/                   owner=192511406    mode 700
│                  ├── docs/                   mode 700
│                  ├── assignments/            mode 700
│                  └── projects/
│                     └── proj-os-07           -> /groups/proj-os-07      (symbolic link)
├─ groups/
─
│  └── proj-os-07/                             owner=faculty group=proj-os-07        mode
                                               2770
    ├─ staff/                                  mode 750 (staff group)
    ─
    └─ backup/                                 read-only snapshots (daily, weekly)
    ─

Naming rules. The home directory name is the unique register number, so no two students can
                          V.Sangavan | 192511406 | Page 2
<PARSED TEXT FOR PAGE: 3 / 24>
clash. Inside a directory, names must be unique, up to 255 characters, with no “/” or control
characters, and are case-sensitive. Group folders are named course-project-number. Path lookup




                             V.Sangavan | 192511406 | Page 3
<PARSED TEXT FOR PAGE: 4 / 24>
now costs O(d) directory steps (d = depth ≈ 6) and each directory holds only tens of entries.
File attributes. Name, type, owner (uid), group (gid), size, creation/modification/access times,
permission bits, link count, location (inode with index/extent pointers) and quota usage.
Permission bits and ACLs.
Object                      Mode                   Meaning
Student home directory      700 (rwx------)        Only the owner can enter, list or change.
Student files               600 (rw-------)        Owner reads and writes only.
Group project folder        2770 (rwxrws---)       Owner and group members have full access;
                                                   setgid makes new files inherit the project group;
                                                   others have no access.
Faculty read access         ACL: u:faculty:r-x     Added with setfacl, so teachers can mark work
                                                   without owning it.
Shared notices              755 / files 644        Read-only public area for circulars.

Links for shared project folders. Each member gets a symbolic link in projects/ pointing to the
single copy in /groups/. Only one copy exists, so there are no duplicates; links to directories are
created only by administrators, which keeps the graph acyclic. A quota (e.g. 5 GB per student)
and indexed (extent-based) allocation replace contiguous allocation, so files can grow without
moving.

Task 1.3 – Design Defence (1 Mark)
Each student’s home directory is private: permissions 700 and files 600, owned by that student, so
other students cannot list, read or change anything. Sharing is deliberate rather than open: a project
folder owned by a group (mode 2770, setgid) is linked into each member’s home through a
symbolic link, so only listed members can enter it. Staff access is granted through ACL entries,
and every access is logged. Unique register-number paths prevent name clashes, quotas limit abuse,
and per-user backups let the college restore one student without exposing anyone else’s data.
(Word count: 92)

Alternative Concept and Complexity Analysis – Cloud Service
Solution. Give each student an account in a managed service such as Google Drive or OneDrive
for Business. The provider supplies the directory tree, sharing links, versioning and backup; the
college manages accounts and policies in an admin console.
Criterion              College shared server (tree)            Cloud service
Time to find and       Path walk of d ≈ 6 directories on the   Server-side index search is fast, but
open a file            LAN: a few milliseconds (O(d) steps,    every open needs a network round
                       each O(1)–O(log m) with hashed          trip (typically 30–200 ms from home
                       directories).                           or off-campus) and may need a
                                                               download; synced local copies open
                                                               instantly.
Criterion              College shared server (tree)            Cloud service




                                V.Sangavan | 192511406 | Page 4
<PARSED TEXT FOR PAGE: 5 / 24>
Storage used         One copy of each file plus the       Provider keeps several internal
(including copies)   college’s own backups (about 2× with replicas (not charged), plus version
                     one backup).                         history and a synced copy on every
                                                          student device: total copies are
                                                          higher, though the college pays only
                                                          for the quota.
Control over         Full: the college owns hardware,        Shared: the college sets sharing
privacy              keys, logs and physical access.         policy, but the provider holds the data
                                                             and keys, and legal jurisdiction and
                                                             data residency depend on the
                                                             provider’s terms.

Complexity. Time to find a file: flat directory O(n); tree O(d·m) with unsorted directories or O(d)
with hashed/B-tree directories; cloud O(log n) index search plus network latency. Space: O(n) in
all designs; the cloud multiplies it by the number of replicas and synced devices.
Recommendation: keep the college server for sensitive records and use the cloud for
collaboration, because only the server gives the college complete control over privacy.




                              V.Sangavan | 192511406 | Page 5
<PARSED TEXT FOR PAGE: 6 / 24>
TASK 2 – FROM WORKLOAD TO FILE-ALLOCATION
METHOD (8 Marks)
Task 2.1 – Identify the Operations (2 Marks)
Assumptions: 32 cameras, each recording about 4 Mbps (0.5 MB/s), one file per camera per hour.
Total write rate = 32 × 0.5 MB/s = 16 MB/s ≈ 1.38 TB per day, so 30 days of retention needs about
41.5 TB. With 4 KB blocks this is about 4,000 block writes per second.
Operation                          Frequency                              Access pattern
Record (append to the current      Continuous: 32 streams, ≈125 block Sequential, file keeps
file)                              writes/s per camera                growing
Create a new file                  32 × 24 = 768 per day (one per         Metadata only
                                   camera per hour)
Playback (read from start to       Common during investigations           Sequential
end)
Search by time (jump to a          Occasional, but must be fast           Direct (random) access
minute)
Delete files older than 30 days 768 per day, as a batch                   Metadata plus freeing
                                                                          blocks
Read metadata (size, time)         Very frequent (index of recordings)    Direct, small

Conclusion: the workload is write-mostly, sequential and append-heavy, with large files (about
1.8 GB per camera-hour), occasional direct access and bulk deletion.

Task 2.2 – Compare the Allocation Methods (2 Marks)
Criterion           Contiguous                 Linked (incl. FAT)           Indexed
Sequential          Excellent: minimal seeks Good if blocks are close;    Good (index read, then
access                                       plain linked is poor, FAT is data)
                                             good
Direct access       Excellent: start + k, 1    Poor: O(k) pointer follows Excellent: index gives
                    read                       (FAT does them in          block in O(1) to a few
                                               memory)                    reads
File growth         Poor: needs a bigger free Excellent: any free block     Excellent: add a pointer
                    run, may need to move
                    the file
Fragmentation       External fragmentation     No external; scattered       No external; internal
                    (free space split into     blocks cause seeks           waste in the last block
                    small runs)                                             and index overhead
Reliability         Simple; one lost directory A damaged pointer or FAT A damaged index block
                    entry loses the file       entry breaks the chain;  loses one file; keep
                                               FAT damage affects every copies of the index
                                               file

For the recorder, sequential speed and growth matter most. Contiguous allocation is fast but the
files grow continuously, so extent-based indexed allocation is the best fit: large extents give nearly
contiguous layout, and the index gives direct access for time search.


                                 V.Sangavan | 192511406 | Page 6
<PARSED TEXT FOR PAGE: 7 / 24>
Task 2.3 – Calculate the Cost (3 Marks)
                   32                         12                                  32        12    20
File = 4 GB = 2 bytes; block = 4 KB = 2 bytes. Number of blocks = 2                    /2        =2    = 1,048,576.
The last block is block number 1,048,575.
Method                    Disk reads to reach the           Explanation
                          last block
Contiguous                1                                 Address = start + 1,048,575 is computed; one
                                                            data read.
Linked (no FAT)           1,048,576                         Each block holds the pointer to the next, so all
                                                            blocks from the first to the last must be read.
FAT (table in memory) 1 disk read (+1,048,575               The chain is followed in RAM; only the final
                      memory look-ups)                      data block is read. If the FAT is on disk, up to
                                                            1,048,575 reads (1,024 if the chain is
                                                            sequential).
Indexed (inode with 12 4 (3 if the inode is                 Inode, double-indirect block, single-indirect
direct, single, double, cached)                             block, data block.
triple)

Indexed lookup in detail. Pointers per block = 4096 / 4 = 1,024. Direct pointers cover blocks
0–11; the single-indirect covers the next 1,024 (12–1,035); the double-indirect covers the next
     2
1,024 = 1,048,576 (1,036–1,049,611). Block 1,048,575 lies in the double-indirect range. Offset
= 1,048,575 − 12 − 1,024 = 1,047,539; first-level index = 1,047,539 / 1,024 = 1,022;
second-level index = 1,047,539 mod 1,024 = 1,011.
Maximum file size (12 direct, 1 single, 1 double, 1 triple, 4-byte addresses, 4 KB blocks):
 blocks = 12 + 1,024 + 1,024^2 + 1,024^3
        = 12 + 1,024 + 1,048,576 + 1,073,741,824 = 1,074,791,436 blocks
 size   = 1,074,791,436 x 4,096 bytes = 4,402,345,721,856 bytes
        = about 4.004 TiB (about 4.40 TB)

Task 2.4 – Free-Space Management (1 Mark)
                                           40       12       30
A 4 TB disk with 4 KB blocks has 4 × 2          /2       =2       = 1,073,741,824 blocks (if 4 TB means 4 ×
  12
10 bytes: 976,562,500 blocks).
Method              Space needed                        Finding n contiguous       Comment
                                                        free blocks
                                      30
Bit vector          1 bit per block: 2 bits = Fast: scan bits,                     Simple; best for
                     27
                    2 bytes = 128 MiB (≈122 word-at-a-time, O(B)                   contiguous runs; kept in
                    MB for decimal TB)        worst case                           RAM or cached.
Linked free list    No extra space (pointer             Slow: O(n) disk reads to Poor for contiguous
                    stored inside each free             walk the list            allocation; list is on disk.
                    block)
Grouping /          Grouping: one block lists    Counting: O(runs), very           Compact when free
counting            1,023 free block numbers + fast for large runs                 space is in long runs, as
                    next pointer. Counting: 8                                      in video storage.
                    bytes (start, count) per run
                                                   30
Bit vector size = number of blocks ÷ 8 = 2              / 8 = 134,217,728 bytes = 128 MiB.

Complete the Code – first-fit contiguous allocation (TODO 1)

                                V.Sangavan | 192511406 | Page 7
<PARSED TEXT FOR PAGE: 8 / 24>
File: Task02/alloc.c. Only the TODO body was written; the rest of the given program is
unchanged.
 int alloc_contiguous(char file, int size)
 {
     int run = 0;                              /* length of the current free run
     */ for (int b = 0; b < BLOCKS; b++) {
          if (disk[b] == '.') run++; else run = 0;
          if (run == size) {                   /* first run that is long enough
               */ int start = b - size + 1;
               for (int i = start; i <= b; i++) disk[i] = file;
               return start;
          }
     }
     return -1;                                /* no run is long enough */
 }

Output of the executed program (identical to the expected output):
 AAAAAA........CCCCC.............
 E (10 blocks) contiguous: start 19
 E (10 blocks) indexed: index block 6, data blocks 7 8 9 10 11 12 13 29 30 31
 AAAAAAeEEEEEEECCCCCEEEEEEEEEEEEE

Explanation. After A, B, C and D are allocated and B and D are released, the free blocks are
6–13 (8 blocks) and 19–31 (13 blocks): 21 free blocks in total. The first request for E (10 blocks)
can be satisfied only because the second run still has 13 blocks, so first fit places E at block 19
(blocks 19–28). That leaves free blocks 6–13 and 29–31: 11 free blocks but the longest run is only
8. A second 10-block file now cannot be stored contiguously although 11 blocks are free: this is
external fragmentation, because contiguous allocation needs one unbroken run, and the free space
is split into pieces that are each too small. Indexed allocation solves it because data blocks need
not be adjacent: the index block (block 6) records the addresses of any free blocks, so E takes data
blocks 7–13 and 29–31 (10 blocks) plus one index block, using all 11 free blocks. The cost is one
extra block for the index and one extra read per access.

Alternative Concept and Complexity Analysis – Linked Allocation with an
In-Memory FAT
Solution. Store the chain of each file in a File Allocation Table with one 4-byte entry per disk
block, held in RAM; the directory stores the first block. Block k is reached by following k entries.
Criterion            Indexed (inode)                   Linked with FAT in memory
Time to reach block O(1) with up to 3 index reads      O(k) look-ups in the FAT; measured:
k                   (O(log n), p = 1,024)              1,048,575 look-ups took 55.7 ms (random
                            p
                                                       chain, cache misses); an index look-up took
                                                       about 1 ns
                                                        30
Memory used for a Only the inodes of open files (a 2 entries × 4 bytes = 4 GiB of RAM for
4 TB disk         few KB)                          the whole disk, even if mostly empty
Reliability if       A bad index block loses one       A damaged FAT loses the chains of all files;
damaged              file                              FAT keeps a second copy and must write it
                                                       on every change
Space complexity     O(file blocks) per file           O(total disk blocks) in RAM

Measurements come from Task02/fat_vs_index.c (output: FAT: 1048575 look-ups to reach block
1048575: 55.702 ms (last block 738663) Index: one look-up: 0.000001 ms (average of 1,000,000
repeats) ). Conclusion: FAT is acceptable for small disks and sequential access, but for random


                                V.Sangavan | 192511406 | Page 8
<PARSED TEXT FOR PAGE: 9 / 24>
time-search on a 4 TB recorder the O(k) walk and 4 GiB table make indexed (extent) allocation
the better choice.




                             V.Sangavan | 192511406 | Page 9
<PARSED TEXT FOR PAGE: 10 / 24>
TASK 3 – MODERN FILE SYSTEMS (9 Marks)
Task 3.1 – Compare Modern File Systems (3 Marks)
File     Max file size     Max volume       Journal         Snapshots     Checksums       CoW
system
FAT32    4 GiB − 1 B       2 TiB (16 TiB    No              No            No              No
                           with 4 KB
                           sectors)
NTFS     ≈16 TiB–256   ≈256 TiB (64         Yes             Via VSS       No              No
         TiB (implemen KB clusters)         (metadata)
         tation)
ext4     16 TiB            1 EiB            Yes             No (use       Metadata and    No
                                                            LVM)          journal only
XFS      8 EiB             8 EiB            Yes             No (reflink   Metadata (v5)   Reflink
                                            (metadata)      copies)                       only
Btrfs    16 EiB            16 EiB           No (CoW)        Yes           Data and        Yes
                                                                          metadata
ZFS      16 EiB            256 ZiB          No (CoW,        Yes           Data and        Yes
                                            ZIL for                       metadata
                                            sync)
APFS     ≈8 EiB            ≈8 EiB           No (CoW         Yes           Metadata only Yes
                                            metadata)

Limits are the commonly documented theoretical or implementation limits; they depend on block
size and operating-system version.

Task 3.2 – Journaling and Consistency (2 Marks)
What happens on power failure. A single write (for example appending to a file) updates several
structures: the data block, the inode (size, pointers), the free-space bitmap and the directory. If
power fails after some updates but not others, the file system is inconsistent: blocks marked free
but in use, an inode pointing to unallocated blocks, or lost (orphan) blocks. Without protection the
whole disk must be checked by fsck at boot, which takes time proportional to disk size, O(disk).
Journaling. The intended metadata changes are first written to a log (journal) as a transaction and
a commit record is written. Only then are they applied to their real locations (checkpoint). After a
crash, committed transactions are replayed and incomplete ones discarded, so recovery takes
seconds, O(journal size).
Copy-on-write. Blocks are never overwritten in place. New data and new metadata are written to
free blocks, and then one atomic update switches the root pointer to the new tree. After a crash the
file system sees either the old consistent tree or the new one, never a mixture.
ext4 mode           What is journaled              Safety                            Speed
journal             Data and metadata, both        Highest: data and metadata        Slowest
(data=journal)      written twice                  consistent
ext4 mode           What is journaled              Safety                            Speed




                              V.Sangavan | 192511406 | Page 10
<PARSED TEXT FOR PAGE: 11 / 24>
ordered (default)   Metadata only; data is          Good: no stale data exposed,   Medium
                    written to its place before the file contents match metadata
                    metadata commit
writeback           Metadata only; no ordering    Lowest: file may contain old     Fastest
                    with data                     or garbage data after a crash

Task 3.3 – Choose for Each Device (3 Marks)
Device                Choice                      Justification
Pen drive on      exFAT (FAT32 if every       Readable by both systems without extra
Windows and Linux file is under 4 GiB and old software; supports files over 4 GiB; no
                  devices are used)           permissions or journal are needed on removable
                                              media.
Linux database        ext4 (data=ordered); XFS    Mature, journaled, in-place updates with
server                for very large parallel     predictable latency for random writes; extents
                      workloads                   and delayed allocation give good performance.
Laptop                ext4 (Linux), NTFS          Native, journaled or CoW, with encryption
                      (Windows) or APFS           support and good power-failure behaviour. On
                      (macOS)                     Linux, Btrfs may be used if rollbacks are
                                                  wanted.
Backup server         ZFS (or Btrfs)              Cheap snapshots, end-to-end checksums with
needing snapshots                                 scrubbing to detect silent corruption,
                                                  compression, and send/receive for incremental
                                                  backups.

Task 3.4 – Inspect a Real File System (1 Mark)
Commands run on the Linux system (Ubuntu 24.04):
 $ stat /etc/hostname
    File: /etc/hostname
    Size: 3         ❑Blocks: 8          IO Block: 4096 regular file
 Device: 254,0❑Inode: 162830       Links: 1
 Access: (0644/-rw-r--r--) Uid: (      0/    root)  Gid: (   0/    root)
 Access: 2026-10-24    14:11:46.000000000
                              +0000
 Modify: 2026-11-23    15:30:11.361735288
                              +0000
 Change: 2026-11-23    15:30:11.361735288
                              +0000
  Birth: 2026-11-17    21:01:58.000000000
                              +0000
 $ df -i /
 Filesystem        Inodes IUsed     IFree IUse% Mounted on
 /dev/vda        16777216 165025 16612191    1% /

 $ ls -i /etc/hostname
 162830 /etc/hostname

 $ df -T /
 Filesystem     Type 1K-blocks   Used Available Use% Mounted on
 /dev/vda       ext4 264212084 6852048 10469152 40% /
 $ stat -f /
    File: "/"
      ID: da691b5f52465b7c Namelen: 255 Type:




                               V.Sangavan | 192511406 | Page 11
<PARSED TEXT FOR PAGE: 12 / 24>
ext2/ext3 Block size: 4096            Fundamental
block size: 4096
Blocks: Total: 66053021 Free: 64340009 Available: 2617288
Inodes: Total: 16777216 Free: 16612191




                       V.Sangavan | 192511406 | Page 12
<PARSED TEXT FOR PAGE: 13 / 24>
Reading the output. The file /etc/hostname has inode number 162830 and its I/O block size is
4096 bytes, so the block size is 4 KB. df -i shows 16,777,216 inodes, of which 165,025 are used
(1%). df -T shows the type ext4 and the free space (Available column); stat -f shows block size
4096 and the block counts. The command for the superblock is:
 sudo tune2fs -l /dev/vda              (or: sudo dumpe2fs -h /dev/vda)

This shows the inode count, block size, free blocks, features (has_journal, extent) and journal
mode. It needs root access to the block device; in the sandbox used for these runs access was
refused (“Operation not permitted”), so the screenshot of this command must be taken on the
machine used for submission.

Alternative Concept and Complexity Analysis – Copy-on-Write for the
Database
Solution. Use Btrfs or ZFS instead of ext4 with journaling: every update writes a new block and
then updates the parent blocks up to the root, with checksums and snapshots built in.
Criterion              ext4 + journal (ordered)        Btrfs / ZFS (CoW)
Write time for small   In-place: 1 data write plus a   New data block plus new parent blocks to
random updates         small journal record, O(1)      the root: O(h) metadata writes (h = tree
                                                       height), batched in transaction groups;
                                                       random updates also scatter the file,
                                                       slowing later scans
Extra space for        None built in                   Snapshots cost only the changed blocks
snapshots and                                          (grow with update rate). Checksums: 4 B
checksums                                              per 4 KB block for crc32c = 0.1%; 32 B
                                                       for SHA-256 = 0.8%
Recovery after power Replay the journal: seconds,      Mount at the last valid root: O(1), no
failure              O(journal size)                   replay
Data integrity         Metadata checksums only         Detects and, with redundancy, repairs
                                                       silent corruption

Recommendation: for a write-heavy database keep ext4 (or tune the CoW system: ZFS recordsize
equal to the database page size, Btrfs nodatacow for database files); choose CoW where snapshots
and integrity matter more than raw random-write speed.




                              V.Sangavan | 192511406 | Page 13
<PARSED TEXT FOR PAGE: 14 / 24>
TASK 4 – DISK SCHEDULING ALGORITHMS (7 Marks)
Task 4.1 – Calculate (2 Marks)
Cylinders 0–199, head at 53, queue 98, 183, 37, 122, 14, 124, 65, 67. SCAN and LOOK move
towards cylinder 0 first (as in the given program); C-SCAN and C-LOOK move upwards.
Algorithm     Order of service                                Total head movement
FCFS          53 → 98 → 183 → 37 → 122 → 14 → 124 →           45+85+146+85+108+110+59+2 =
              65 → 67                                         640
SSTF          53 → 65 → 67 → 37 → 14 → 98 → 122 → 124 12+2+30+23+84+24+2+59 = 236
              → 183
SCAN          53 → 37 → 14 → 0 → 65 → 67 → 98 → 122           16+23+14+65+2+31+24+2+59 =
              → 124 → 183                                     236
C-SCAN        53 → 65 → 67 → 98 → 122 → 124 → 183 →           146 + 37 = 183 (+199 for the jump
              199, jump to 0 → 14 → 37                        = 382)
LOOK          53 → 37 → 14 → 65 → 67 → 98 → 122 → 124 16+23+51+2+31+24+2+59 = 208
              → 183
C-LOOK        53 → 65 → 67 → 98 → 122 → 124 → 183,            130 + 23 = 153 (+169 for the jump
              jump to 14 → 37                                 = 322)

Best by total movement: SSTF, SCAN and LOOK are lowest overall; LOOK (208) beats SCAN
(236) because it does not travel to cylinder 0. FCFS is the worst at 640.

Task 4.2 – Simulate (2 Marks)
File Task04/sim.c. Model: 200 cylinders, 10,000 random requests per run, fixed random seed. The
load is the number of pending requests kept in the queue (light = 5, medium = 20, heavy = 100);
each time a request is served a new random one arrives. Service time = 1 ms + 0.1 ms per cylinder
moved; waiting time = completion time − arrival time. SCAN runs to the disk end before reversing;
C-SCAN’s return jump is counted as movement.
Load              Algorithm      Avg head movement             Avg wait (ms)     Max wait (ms)
                                 (cyl/request)
Light (5)         FCFS           66.44                         38.21             87.20
Light (5)         SSTF           23.37                         16.68             140.70
Light (5)         SCAN           26.52                         18.25             57.20
Light (5)         C-SCAN         39.64                         24.81             55.70
Light (5)         LOOK           23.34                         16.66             54.40
Light (5)         C-LOOK         32.53                         21.26             52.70
Medium (20)       FCFS           66.44                         152.71            233.50
Medium (20)       SSTF           6.86                          33.66             189.30
Medium (20)       SCAN           6.57                          33.10             102.10
Medium (20)       C-SCAN         9.83                          39.62             90.10
Medium (20)       LOOK           6.39                          32.74             101.50
Medium (20)       C-LOOK         9.39                          38.74             89.10



                              V.Sangavan | 192511406 | Page 14
<PARSED TEXT FOR PAGE: 15 / 24>
Load               Algorithm       Avg head movement               Avg wait (ms)      Max wait (ms)
                                   (cyl/request)
Heavy (100)        FCFS            66.44                           760.69             938.30
Heavy (100)        SSTF            1.39                            113.26             673.00
Heavy (100)        SCAN            1.32                            112.48             355.20
Heavy (100)        C-SCAN          1.99                            119.12             262.70
Heavy (100)        LOOK            1.32                            112.43             355.20
Heavy (100)        C-LOOK          1.98                            119.01             262.70

 • Movement: FCFS stays at about 66 cylinders per request at every load. All elevator-type
   algorithms improve as the queue grows (heavy load: about 1.3–2.0 cylinders), because more
   requests are close to the head.
 • Maximum waiting time: SSTF has the worst maximum among the elevator algorithms (673
   ms at heavy load, 141 ms at light load) because far requests are postponed.
   C-SCAN/C-LOOK have the smallest maximum at medium and heavy load (about 263 ms
   against 355 ms for SCAN at heavy load).
 • Average waiting: SCAN, LOOK and SSTF give the lowest averages; C-SCAN is a little higher
   (about 6% at heavy load) in return for uniform service. FCFS has by far the highest average
   wait at heavy load (761 ms).

Task 4.3 – Evaluate Fairness (2 Marks)
Algorithms that can starve requests. SSTF can starve: a distant request is never chosen while
closer requests keep arriving. FCFS cannot starve (strict order) and SCAN, C-SCAN, LOOK and
C-LOOK cannot starve, because the head sweeps the whole range and every request is served
within at most two sweeps.
SSTF experiment. A stream of new requests near cylinder 60 (cylinders 55–65), one per
millisecond, was added to the queue with the request at 183 and the head at 53. The simulator
printed: “SSTF: request at 183 still waiting after 5000 services (6183 ms)”. The new request is
always 0–10 cylinders from the head while 183 is more than 118 cylinders away, so 183 is never
selected: starvation. Remedies are aging (priority grows with waiting time), a deadline, or using
SCAN/C-SCAN.
Why C-SCAN is more uniform than SCAN. In SCAN the head passes the middle cylinders twice
per round trip but the edge cylinders only once, and a request that arrives just behind the head at the
end of a sweep waits for almost a whole round trip, while one in front waits very little. The waiting
time therefore depends strongly on the cylinder position. C-SCAN serves in one direction only and
returns quickly, so every cylinder is visited exactly once per cycle and waits are almost the same
for all positions. The simulation agrees: at heavy load the maximum wait is 355 ms for SCAN and
263 ms for C-SCAN, and at medium load 102 ms against 90 ms.

Task 4.4 – Solid-State Drives (1 Mark)
A hard disk spends most of its time on seek and rotation, so ordering requests by cylinder saves
time. An SSD has no moving parts: access time (about 0.1 ms) is almost the same for every address,
and its controller and flash translation layer spread requests over many parallel chips and (for
NVMe) many hardware queues. Reordering by position therefore gains nothing and costs CPU
time and lock contention. Linux uses “none” (simple FIFO with request merging) for fast



                               V.Sangavan | 192511406 | Page 15
<PARSED TEXT FOR PAGE: 16 / 24>
NVMe drives, and “mq-deadline” (reads must be served within a deadline, default 500 ms for reads
and 5 s for writes) where a starvation guarantee is wanted, for example a SATA SSD with mixed
loads.
Check on this system:
$ cat
/sys/block/vda/queue/scheduler
none [mq-deadline] kyber bfq
$ cat
/sys/block/vda/queue/rotational 1

The scheduler in square brackets is the active one: mq-deadline on this (virtual) disk. On a physical
NVMe drive the file is /sys/block/nvme0n1/queue/scheduler and normally shows [none].

Complete the Code – SSTF (TODO 1)
File: Task04/sched.c. The SSTF loop body is the only part written for the TODO; LOOK and
C-LOOK were added at the end of the file for Task 4.1.
     int done[N] = {0}, pos = head;
     for (int k = 0; k < N; k++) {
          int best = -1, bestd = 1 << 30;
          for (int i = 0; i < N; i++) {
              if (done[i]) continue;                           /* pending requests only
              */ int d = abs(req[i] - pos);
              if (d < bestd) { bestd = d; best = i; }          /* nearest so far */
          }
          done[best] = 1;                                      /* mark it done */
          order[k] = req[best];                                /* store in order[k] */
          pos = req[best];                                     /* move pos to it */
     }
     show("SSTF", order, N, head, 0);

Output of the executed program (the first four lines are identical to the expected output):
FCFS   53 98 183 37 122 14 124 65 67 -> 640 cylinders
SSTF   53 65 67 37 14 98 122 124 183 -> 236 cylinders
SCAN   53 37 14 0 65 67 98 122 124 183 -> 236 cylinders
C-SCAN 53 ... 199, jump to 0 ... 37       -> 183 cylinders (+199 for
          the jump)
LOOK   53 37 14 65 67 98 122 124 183 -> 208 cylinders
C-LOOK 53 65 67 98 122 124 183 14 37 -> 322 cylinders
C-LOOK return jump 169 -> 322 cylinders counting the jump

Alternative Concept and Complexity Analysis – LOOK and C-LOOK
Solution. LOOK and C-LOOK turn at the last request in each direction instead of the disk end.
ALGORITHM LOOK(head, direction, queue)
INPUT: head position, direction (up or down), set of pending
requests OUTPUT: service order and total head movement
BEGIN
    SORT queue in ascending order
    total <- 0
    REPEAT twice (once per direction)
        FOR EACH request r in queue in the current direction, starting nearest to
             head total <- total + |r - head|
             head <- r
             REMOVE r from queue
        END FOR
        REVERSE direction
    END REPEAT
    RETURN order, total
END




                               V.Sangavan | 192511406 | Page 16
<PARSED TEXT FOR PAGE: 17 / 24>
Measure                     SCAN / C-SCAN                        LOOK / C-LOOK
Total head movement for     SCAN 236; C-SCAN 183 + 199           LOOK 208; C-LOOK 153 + 169
the given queue             jump = 382                           jump = 322
Average wait (ms), medium SCAN 32.74*; C-SCAN 39.62              LOOK 32.74; C-LOOK 38.74
load
Maximum wait (ms), heavy SCAN 355.20; C-SCAN 262.70              LOOK 355.20; C-LOOK 262.70
load
Extra work                  None: ends are known (0 and          Must find the last request: O(n)
                            199)                                 scan of the queue per decision, or
                                                                 O(1) if the queue is kept sorted
                                                                 (insertion O(log n) in a balanced
                                                                 tree)

*SCAN’s medium-load average from the table above is 33.10 ms; LOOK is 32.74 ms. The saving
is small at heavy load because requests are dense and the head rarely travels to the ends.
Algorithm                                Time to choose all n requests      Space
FCFS                                     O(n)                               O(n)
SSTF (unsorted queue / sorted            O(nZ) / O(n log n)                 O(n)
structure)
SCAN, C-SCAN, LOOK, C-LOOK               O(n log n) to sort, then O(n)      O(n)
                                         sweep

Conclusion: LOOK and C-LOOK always move the head no more than SCAN and C-SCAN, at
the cost of knowing the last request. For a records server with mixed load, C-LOOK gives the best
balance of low movement and uniform waiting.




                                V.Sangavan | 192511406 | Page 17
<PARSED TEXT FOR PAGE: 18 / 24>
TASK 5 – DISTRIBUTED AND CLOUD-BASED STORAGE (7
Marks)
Task 5.1 – Compare the Options (3 Marks)
Criterion     NFS                       HDFS / Ceph                    Cloud object storage (S3,
                                                                       GCS)
Consistency Close-to-open: clients      Strong: HDFS write-once        Strong read-after-write for
            cache data and              with a single writer and a     new and overwritten objects
            attributes, so another      NameNode that holds            in S3 and GCS; whole-object
            client may see old data     metadata; Ceph uses a          updates only
            for a short time;           primary copy that
            POSIX-like semantics        acknowledges writes after
                                        replicas
Availability One server is a single     High: data on 3 nodes,         Highest: S3 Standard is
             point of failure unless an automatic re-replication;      designed for 99.99%
             HA pair or cluster is      HA NameNode or Ceph            availability and
             added                      monitors remove the single     99.999999999% durability
                                        point                          across zones
Performance Low latency on the          High aggregate throughput      High throughput, but each
            LAN; limited by one         that grows with the number     request has tens of ms
            server’s disk and           of nodes; HDFS is slow for     latency over HTTP; not
            network                     many small files               POSIX
Cost          Cheapest to start (one    Commodity hardware but         No hardware; pay per
              server, one copy plus     3× raw storage (or ≈1.5×       GB-month, per request and
              RAID); staff time to      with erasure coding) and       for data transferred out,
              manage                    skilled operations             which can dominate

Choice for the university: NFS for departmental home directories on the campus network, HDFS
or Ceph for research data, and object storage for archives and for access from home, because it
needs no campus hardware.

Task 5.2 – Replication and Consistency (2 Marks)
Replication in HDFS. Each file is split into blocks (128 MB by default) and each block is stored
on three DataNodes: the first on the writer’s node, the second on a node in another rack, and the
third on a different node in that second rack. DataNodes send heartbeats to the NameNode; if a
node or disk fails, the NameNode finds blocks with fewer than three replicas and copies them to
other nodes. The system survives the loss of any two nodes, or a whole rack, without losing data,
and reads can be served by the nearest replica. The price is that usable capacity is one third of raw
capacity.
Strong versus eventual consistency. With N = 3 replicas, a write acknowledged by W replicas
and a read from R replicas see the latest write if R + W > N. Strong consistency (for example W = 2,R
= 2) always returns the newest value but costs higher write latency and loses availability during
network partitions. Eventual consistency (W = 1, R = 1) is faster and stays available, but a read can
return stale data until replicas synchronise. Bank records or file metadata need strong consistency;
photo counters or caches can tolerate eventual consistency.

Task 5.3 – Device Management (2 Marks)


                               V.Sangavan | 192511406 | Page 18
<PARSED TEXT FOR PAGE: 19 / 24>
 •   Device drivers: kernel modules that hide hardware details behind a standard interface (open,
     read, write, ioctl). The driver programs the controller, starts transfers, and handles interrupts
     when they finish, so the rest of the OS does not depend on a particular disk.
 •   Buffering: a memory area that holds data while it moves between devices of different speeds
     or sizes (for example disk and application); double buffering lets the device fill one buffer
     while the program uses the other.
 •   Caching: the page/buffer cache keeps copies of recently used disk blocks in RAM, adds read-
     ahead for sequential access and delays writes (write-back). A cache hit takes about 0.1 µs
     against 10 ms for a disk access.
 •   Spooling: jobs for a device that cannot share (such as a printer) are first stored in a queue on
     disk and sent one at a time by a daemon, so applications do not wait.
 •   Block-device interface: disks are presented as arrays of fixed-size blocks that can be read or
     written at any block number (random access), for example /dev/sda. The file system sits above
     the block layer, which holds the I/O scheduler and request queues, and below it is the driver.
 application -> VFS -> file system -> page cache -> block layer + I/O scheduler -> device driver
 ->

Alternative Concept and Complexity Analysis – One Large NFS Server
Solution. Put all storage behind one NFS server (with RAID and an HA standby). Simple to build
and administer, with one copy of data.
Criterion              One NFS server                         Replicated distributed file system (3
                                                              replicas, N nodes)
Read and write time All traffic shares one server’s     Reads spread over N nodes: aggregate
as users U grow     bandwidth B: about B/U per user.    bandwidth about N·B, so per-user time
                    With 10 Gb/s (1.25 GB/s) and 1,000 about O(U/N); writes cost 3 transfers
                    active users, about 1.25 MB/s each; (pipelined) so each write is slightly
                    queueing time grows O(U)            slower
Storage used           1× the data (plus RAID/backups),       3× the data: 300 TB raw for 100 TB
                       for example 100 TB for 100 TB of       (1.5× with erasure coding)
                       data
Availability when      Total outage until repair or failover. Service continues. If each node is 99%
one server fails       If one server is 99.5% available,      available and 3 independent replicas
                       downtime is about 44 h per year        exist, availability of a block ≈ 1 −
                                                                   3
                                                              0.01 = 99.9999%

Recommendation: an NFS server is acceptable for a department, but for a whole university with
access from any campus and home, a replicated system (or cloud object storage) is better for
scalability and availability; the cost is 3× storage and more complex operation.




                                V.Sangavan | 192511406 | Page 19
<PARSED TEXT FOR PAGE: 20 / 24>
TASK 6 – DESIGN CHALLENGE: STORAGE FOR A
VIDEO-STREAMING START-UP (13 Marks)
Stage 1 – Interpret the Workload (2 Marks)
Operations and access patterns.
Operation                    Frequency                            Pattern
Upload a video               Once per video; small total          Large sequential write,
                                                                  write-once
Play (stream)                Thousands of times per video,        Sequential read from an offset,
                             mostly in week 1                     steady rate
Seek to any minute           Several per viewing session          Direct (random) access, then
                                                                  sequential
Look up metadata / locate    Once per play                        Small random read
file
Delete or replace            Rare                                 Metadata plus freeing space

Assumptions (stated so that the numbers can be checked): catalogue of 10,000 videos with
average size 1 GB (10 TB); popularity is Zipf-like (a few videos get most views); at peak 5% of
the 200,000 students watch at once = 10,000 streams at an average of 2.5 Mbps (0.3125 MB/s), so
peak demand is 25 Gbps ≈ 3.1 GB/s.
Testable requirements.
 •   R1: playback starts within 2 s for 95% of requests (p95 start-up latency ≤ 2 s).
 •   R2: a seek to any minute resumes playback within 1 s.
 •   R3: the system sustains 10,000 concurrent streams (25 Gbps) with rebuffering in under 0.5%
     of playback time.
 •   R4: no video is lost when any two servers or disks fail (replication factor 3).
 •   R5: at least 60% of start-up reads for popular videos are served from RAM or SSD, not from
     hard disk.
 •   R6: monthly availability of at least 99.9%.

Stage 2 – Propose the Storage Architecture (2 Marks)
Item                  Decision
Cluster               4 storage servers, each with 128 GB RAM, one 2 TB NVMe SSD and 4 × 8
                      TB hard disks (HDD) = 128 TB raw HDD in total, 4 × 10 GbE network = 40
                      Gbps
Where videos live     All videos on HDD (3 replicas = 30 TB, well within capacity). Hottest 10%
                      of videos (1,000 videos ≈ 1 TB) cached on SSD; hottest 1% (100 videos) in
                      RAM page cache. Cloud object storage holds the master copy as a
                      disaster-recovery backup.
File system           XFS on HDD (extent-based, allocation groups for parallel streams, delayed
                      allocation); ext4 would also work




                              V.Sangavan | 192511406 | Page 20
<PARSED TEXT FOR PAGE: 21 / 24>
Item                  Decision
Allocation method     Extent-based indexed allocation: each video is written once with large
                      preallocated extents (fallocate), so it is almost contiguous, and the extent
                      tree gives direct access to any minute
Free-space            XFS free-space B+trees (counting by extent length): fast search for long
management            runs

Stage 3 – Identify the Critical Design Decisions (2 Marks)
Decision            Choice                         Reason
Block size          4 KB file-system block, but    4 KB mounts on every kernel and wastes little
                    allocation in extents of 64    on the last block (under 4 KB per 1 GB file);
                    MB and application reads of    large extents give sequential layout; 1 MB reads
                    1 MB                           amortise the 12 ms seek (transfer 1 MB ≈ 6.7
                                                   ms at 150 MB/s).
Disk scheduler      HDD: mq-deadline (elevator Task 4 simulation: at 100 pending requests
                    with read deadline); SSD:  FCFS averages 761 ms wait against about
                    none                       112–119 ms for SCAN/C-SCAN; the deadline
                                               prevents starvation. SSDs gain nothing from
                                               reordering.
Caching of          LRU: 1% in RAM, 10% on         Zipf popularity: the simulation below shows
popular videos      SSD                            these small tiers absorb about 68% of start-up
                                                   reads.
Replication factor 3 (two racks/servers)           Survives two failures (R4), gives three sources
                                                   to read from; cost is 30 TB raw for 10 TB of
                                                   data.

Stage 4 – Design and Calculate (4 Marks)
Capacity. 10,000 videos × 1 GB = 10 TB; with 3 replicas = 30 TB; add 20% headroom for extra
renditions and growth = 36 TB. Installed: 4 × 4 × 8 TB = 128 TB raw, so utilisation is 28%. SSD
tier: 1 TB of the 4 × 2 TB = 8 TB installed; RAM cache: 100 GB of 4 × 128 GB.
Throughput. A stream needs 2.5 Mbps = 0.3125 MB/s. One HDD sustains about 80 MB/s when
serving many interleaved streams (150 MB/s purely sequential), so one HDD serves 80 / 0.3125 =
256 streams. 16 HDDs serve 16 × 256 = 4,096 streams. One NVMe SSD (3 GB/s) serves about
9,600 streams. The network limit is 40 Gbps against a 25 Gbps peak (62% utilisation).
Load on each tier at peak (10,000 streams) using the simulated hit ratios of Stage 5: Design B
sends 32.5% of streams to HDD = 3,250 streams, needing 3,250 / 256 ≈ 12.7 HDDs (16 installed:
passes); 28.4% to SSD = 2,840 streams (0.89 GB/s, far below one SSD’s 3 GB/s); 39.1% from
RAM. Design A (no SSD) sends 60.9% to HDD = 6,090 streams, needing about 23.8 HDDs: fails
with 16 disks.
Disk reads to start playing at any minute. At 2.5 Mbps one minute is 18.75 MB. Take the 30th
minute of a 1 GB video: the byte offset is 29 × 18,750,000 = 543,750,000, which is file block
543,750,000 / 4,096 = 132,751 (the video has 262,144 blocks).




                              V.Sangavan | 192511406 | Page 21
<PARSED TEXT FOR PAGE: 22 / 24>
Method                       Disk reads to reach block 132,751         Time at 12 ms per read
Contiguous                   1                                         12 ms
Method                       Disk reads to reach block 132,751         Time at 12 ms per read
Extent tree (XFS, chosen) 2–3 (extent B+tree block, then data; 1       ≈ 24–36 ms plus 6.7 ms
                          MB read-ahead brings the first 256           transfer ≈ 31–43 ms
                          blocks in one I/O)
Indexed inode (12 direct, 4: inode, double-indirect, single-indirect, 48 ms
single, double)           data (block 132,751 is in the
                          double-indirect range)
FAT in memory                1 disk read + 132,751 memory look-ups ≈ 13–17 ms
                             (≈ 1–5 ms)
Linked (no FAT)              132,752                                   ≈ 1,593 s (unusable)

Index and extent blocks are normally cached in RAM, so the real number of disk reads is lower.
All options except plain linked allocation meet R2 (seek within 1 s); the extent method does so
with the smallest metadata (a contiguously allocated 1 GB file needs one extent, against 262,144
× 4 bytes = 1 MB of block pointers in a classic index) and O(log e) lookup, where e is the number
of extents.

Stage 5 – Implement and Demonstrate (3 Marks)
Simulation. File Task06/stream_sim.c simulates 300,000 play requests over 10,000 videos with
Zipf(1.0) popularity and LRU caches at each tier. Latency model for the first chunk: RAM 0.05
ms, SSD 0.15 ms, HDD 12 ms (8 ms seek + 4 ms rotation). Two alternative designs are compared
(a third line shows a larger SSD):
 A: RAM(1%) + HDD                         RAM 39.1%      SSD    0.0%  HDD 60.9%
                                        avg start-up read 7.33 ms B: RAM(1%)+SSD(10%) + HDD
                                        RAM 39.1% SSD 28.4% HDD 32.5% avg start-up read 3.96 ms
                                        HD B2: RAM(1%)+SSD(20%) + HDD RAM 39.1%
                                        SSD 37.6% HDD 23.3% avg start-up read 2.88 ms
                                        HD

Measure                          Design A: RAM 1% + HDD          Design B: RAM 1% + SSD 10%
                                                                 + HDD
Served from RAM / SSD /          39.1% / 0% / 60.9%              39.1% / 28.4% / 32.5%
HDD
Average start-up read time       7.33 ms                         3.96 ms (46% faster)
HDD reads per 1,000 plays        609                             325 (47% fewer)
HDDs needed at 10,000            ≈ 23.8 (more than the 16        ≈ 12.7 (fits in 16)
streams                          installed)

Evidence-based choice: Design B. The SSD tier almost halves the average start-up time and the
load on the hard disks, and it is the only design that fits the 16 installed HDDs at peak. The model
is a simulation based on stated latency figures and not a hardware benchmark; fio can be used on
real disks to confirm the figures. Combining this with the Task 4 results, the HDDs use an elevator
scheduler (mq-deadline) and the SSD uses none.




                                 V.Sangavan | 192511406 | Page 22
<PARSED TEXT FOR PAGE: 23 / 24>
Alternative Concept and Complexity Analysis – Content-Delivery Network
(CDN)
Solution. Store all videos in cloud object storage (for example S3) and deliver them through a
CDN, whose edge servers in each city cache the videos near the students.




                             V.Sangavan | 192511406 | Page 23
<PARSED TEXT FOR PAGE: 24 / 24>
Criterion           Own servers (Design B)                     Object storage + CDN
Time to start       Start-up ≈ 3 round trips (TCP, TLS,        Edge hit: round trip about 10 ms, so ≈
playback in         request) + about 31–43 ms storage          30 ms + 0.15 ms (edge cache). Edge
different cities    time. If the round trip to the server is   miss: the first viewer pays an extra
                    40 ms (another city): ≈ 120 + 40 ≈         100–200 ms to fetch from the origin;
                    160 ms; 100 ms (far city): ≈ 340 ms        later viewers hit the edge
Storage and         Fixed cost for 4 servers and               Variable. Illustrative prices
transfer cost per   bandwidth; capacity sized for peak,        (assumptions, check current rates):
month               idle most of the month                     storage 10,000 GB × $0.023 = $230;
                                                               2,000,000 viewing hours × 1.125
                                                               GB/h = 2.25 PB, at $0.04/GB =
                                                               $90,000 per month for transfer
Effort of running   High: install, replicate, monitor,         Low for storage and scaling (managed
the system          patch, replace disks, on-call staff        service); effort moves to cache rules,
                                                               signed URLs, and cost monitoring

Complexity. Own servers: lookup O(log e) per seek, one hash lookup O(1) per cache check,
storage 3 × O(V) for V videos. CDN: O(1) edge lookup, storage O(V) at the origin plus cached
copies in each edge location; transfer cost grows linearly with views. Recommendation: use a
hybrid: own origin servers (Design B) behind a CDN. The CDN serves most of the peak 25 Gbps
from nearby edges (lower latency for distant cities) and the origin sees mostly cache misses;
transfer fees are then compared with the cost of buying more bandwidth.

APPENDIX – REPOSITORY STRUCTURE AND HOW TO RUN
 CSA04-192511406-Assignment4/
 ├── README.md              name, register number, gcc 13.3.0, Ubuntu 24.04, commands, result
 notes
 ├── Task01/                design (tree, permissions), report text
 ├── Task02/                alloc.c, alloc_out.txt, fat_vs_index.c, fat_out.txt
 ├── Task03/                cmds.txt, stat / df -i / ls -i / tune2fs screenshots
 ├── Task04/                sched.c, sched_out.txt, sim.c, sim_out.txt, scheduler screenshot
 ├── Task05/                comparison notes
 └── Task06/                stream_sim.c, stream_out.txt

 gcc -std=c11 -Wall -Wextra Task02/alloc.c -o alloc && ./alloc
 gcc -std=c11 -Wall -Wextra Task02/fat_vs_index.c -o fat &&
 ./fat gcc -std=c11 -Wall -Wextra Task04/sched.c -o sched &&
 ./sched gcc -std=c11 -Wall -Wextra Task04/sim.c -o sim &&
 ./sim
 gcc -std=c11 -Wall -Wextra -O2 Task06/stream_sim.c -lm -o stream_sim && ./stream_sim

Result notes: Task 2 output matches the expected output exactly; Task 4 output matches the
expected FCFS, SSTF, SCAN and C-SCAN lines (640, 236, 236, 183 + 199); Task 6 simulation
chose Design B.




                              V.Sangavan | 192511406 | Page 24