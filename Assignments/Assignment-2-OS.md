# Assignment 2 – Operating Systems

> Text-extracted version of the original uploaded DOCX. Page breaks are marked where available. Embedded images/formatting may not be represented.

<PARSED TEXT FOR PAGE: 1 / 19>
                                       SIMATS ENGINEERING
            OPERATING SYSTEMS – ASSIGNMENT 2 (CO2)
                             Process Management and Deadlock Handling


 Student Details                                             Information
 Name                                                        KAMALESH K
 Register Number                                             192525232
 Course                                                      B.Tech AIML
 Subject                                                     CSA04 – Operating Systems
 Submission Date                                             5-11-2026
                                                             _

Important: This report is based on the supplied Assignment 2 pages. Replace blank details, run every program on your
Linux system, and insert your own screenshots and measured timings. Timings are not fabricated.
<PARSED TEXT FOR PAGE: 2 / 19>
Q1 – Processes and Process States (6 Marks)
1. Process-state diagram
                  admitted                         dispatch
    NEW                            > READY                         > RUNNING
                                        ^      ^                          |    |
                                        |      | preemption                |       | exit
                             event done |      +                          +    v
                                         |                              TERMINATEDa
                                       WAITING <                         RUNNING
                                              I/O or event wait




A process moves from NEW to READY when it is created and admitted. The scheduler dispatches a READY process to
RUNNING. It may move to WAITING when it requests I/O or waits for an event. When the event completes, it returns to
READY. It moves to TERMINATED when it finishes.

2. Process Control Block (PCB)
    PCB field                                                                   Purpose
    PID / PPID                                                                  Unique process ID and parent process ID
    Process state                                                               New, ready, running, waiting or terminated
    Program counter                                                             Address of the next instruction
    CPU registers                                                               Saved register values during a context switch
    Scheduling information                                                      Priority, queue links and CPU scheduling data
    Memory information                                                          Page tables, address-space and memory limits
    I/O information                                                             Open files, devices and pending I/O
    Accounting/security                                                         CPU time, owner, credentials and permissions

3. Fork program and Linux observation
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>
#include <stdlib.h>


int main(void)
{
      pid_t pid = fork();


      if (pid < 0) { perror("fork");
            return 1;
      }
      if (pid == 0) {
           printf("Child PID: %d, Parent PID: %d\n", getpid(), getppid()); sleep(5);
           _exit(0);
      }


      printf("Parent PID: %d, Child PID: %d\n", getpid(), pid); printf("Run: ps -o
      pid,ppid,state,comm -p %d,%d\n", getpid(), pid); waitpid(pid, NULL, 0);
      printf("Child finished\n"); return 0;
}




Compile and run:

gcc -std=c11 -Wall -Wextra process_demo.c -o process_demo
./process_demo
ps -ef | grep process_demo
ls /proc/<PID>/status
<PARSED TEXT FOR PAGE: 3 / 19>
The child has a separate virtual address space, although Linux initially uses copy-on-write pages. The parent waits with
waitpid(), preventing an unreaped zombie.

4. Evaluation and design decision
 Design                          Advantages                    Disadvantages                 Judgement
                                 Strong address-space
                                                               High process and memory
                                 isolation; one crash does                                   Not preferred for 2,000
 One process per student                                       overhead; more context
                                 not directly corrupt another                                lightweight sessions
                                                               switching
                                 session
                                 Lower creation and            A bug can affect the whole    Suitable when session
 One thread per student          switching overhead; shared process; shared data             work is lightweight and
                                 server resources              needs locks                   carefully isolated
                                 Bounded number of
                                 processes; isolation          Requests wait in a queue;     Recommended for CPU-
 Fixed worker-process pool
                                 between workers;              pool size must be tuned       heavy/untrusted work
                                 controlled concurrency
Recommendation: use an event-driven front end with a bounded pool of worker processes for CPU-heavy or risky tasks.
Each connection/session can be represented by lightweight asynchronous state rather than a dedicated process. This
avoids creating 2,000 full processes while retaining a process boundary around worker failures.

Alternative thread design: a thread usually has its own stack and registers but shares code, heap, global variables and
open files with other threads in the process. A thread context switch is often cheaper than a process switch because the
address space is shared. A few KB to a larger configured stack is normally much less than a separate process address
space, but actual stack size is implementation-dependent. A segmentation fault or memory-corruption bug in one thread
can terminate or corrupt the whole server, so use process isolation for untrusted components.



Q2 – CPU Scheduling (8 Marks)
Given jobs: P1(Arrival 0, Burst 8), P2(1,4), P3(2,9), P4(3,5). For priority scheduling, the assignment does not provide
priorities. To make the comparison reproducible, this answer assumes lower number means higher priority: P1=2, P2=1,
P3=4, P4=3. Priority scheduling below is non-preemptive. SJF is non-preemptive; SRTF is preemptive.

 Process                           Arrival                       Burst                          Assumed priority
 P1                                0                             8                              2
 P2                                1                             4                              1
 P3                                2                             9                              4
 P4                                3                             5                              3

1. FCFS
Gantt: 0 | P1 | 8 | P2 | 12 | P3 | 21 | P4 | 26

 Process                    Completion              TAT = C−A                WT = TAT−B                Response
 P1                         8                       8                        0                         0
 P2                         12                      11                       7                         7
 P3                         21                      19                       10                        10
 P4                         26                      23                       18                        18
 Average                    —                       15.25                    8.75                      8.75

2. SJF (non-preemptive)
At time 0 only P1 is ready, so it runs first. At time 8, P2, P3 and P4 are ready; choose the shortest burst.

Gantt: 0 | P1 | 8 | P2 | 12 | P4 | 17 | P3 | 26

 Process                    Completion              TAT                      WT                        Response
 P1                         8                       8                        0                         0
 P2                         12                      11                       7                         7
 P4                         17                      14                       9                         9
 P3                         26                      24                       15                        15
 Average                    —                       14.25                    7.75                      7.75
<PARSED TEXT FOR PAGE: 4 / 19>
3. SRTF (preemptive SJF)
P1 starts at 0. At time 1, P2 arrives with shorter remaining time and preempts P1. P2 finishes at 5; then P4 runs, followed
by P1 and P3.

Gantt: 0–1 P1 | 1–5 P2 | 5–10 P4 | 10–17 P1 | 17–26 P3

    Process                          Completion                       TAT      WT                        Response
    P1                               17                               17       9                         0
    P2                               5                                4        0                         0
    P4                               10                               7        2                         2
    P3                               26                               24       15                        15
    Average                          —                                13.00    6.50                      4.25

4. Priority (non-preemptive, assumed priorities)
P1 starts first because it is the only job at time 0. At time 8, P2 has the highest priority, then P4, then P3.

Gantt: 0 | P1 | 8 | P2 | 12 | P4 | 17 | P3 | 26

Average TAT = 14.25; Average WT = 7.75; Average response = 7.75 time units.

5. Round Robin (quantum = 3)
Gantt: 0–3 P1 | 3–6 P2 | 6–9 P3 | 9–12 P4 | 12–15 P1 | 15–16 P2 | 16–19 P3 | 19–21 P4 | 21–23 P1 | 23–26 P3

    Process                          Completion                       TAT      WT                        Response
    P1                               23                               23       15                        0
    P2                               16                               15       11                        2
    P3                               26                               24       15                        4
    P4                               21                               18       13                        6
    Average                          —                                20.00    13.50                     3.00

6. Complete the Round Robin code
#include <stdio.h>
#define N 4


int main(void)
{
     const char *name[N] = {"P1", "P2", "P3", "P4"}; int
     arrival[N] = {0, 1, 2, 3};
     int burst[N] = {8, 4, 9, 5}; int
     quantum = 3;
     int left[N], finish[N], queue[100], added[N] = {0}; int head = 0,
     tail = 0, time = 0, done = 0;


     for (int i = 0; i < N; i++) left[i] = burst[i]; queue[tail++] = 0;
     added[0] = 1;


     printf("Gantt:"); while
     (done < N) {
          if (head == tail) { time+
                 +;
                 for (int i = 0; i < N; i++)
                       if (!added[i] && arrival[i] <= time) { queue[tail++]
                            = i;
                            added[i] = 1;
                      }
                  continue;
          }


          int p = queue[head++];
          int run = left[p] < quantum ? left[p] : quantum; int start =
          time;
          time += run;
          left[p] -= run;
<PARSED TEXT FOR PAGE: 5 / 19>
             printf(" %s(%d-%d)", name[p], start, time);


             for (int i = 0; i < N; i++)
                  if (!added[i] && arrival[i] <= time) { queue[tail++]
                         = i;
                         added[i] = 1;
                  }


             if (left[p] > 0) queue[tail++] = p; else {
                  finish[p] = time; done++;
             }
       }


       double tw = 0, tt = 0;
       printf("\nProcess TAT WT\n"); for
       (int i = 0; i < N; i++) {
             int tat = finish[i] - arrival[i]; int wt = tat -
             burst[i];
             tt += tat; tw
             += wt;
             printf("%-7s %3d %3d\n", name[i], tat, wt);
       }
       printf("Average TAT = %.2f, average WT = %.2f\n", tt / N,
               tw / N);
       return 0;
}




Compile/run:

gcc -std=c11 -Wall -Wextra rr.c -o rr
./rr



Expected averages for q=3: Average TAT = 20.00, Average WT = 13.50. The Gantt chart above matches the
assignment’s expected Round Robin sequence.

7. Quantum, starvation and MLFQ evaluation
    Quantum                                                      Expected behaviour
                                                                 Very responsive; many more context switches and higher
  1                                                              scheduling overhead
                                                                 Balanced response for this supplied example; 9 CPU
  3                                                              slices
                                                                 Fewer switches, but short jobs may wait longer behind a
  5
                                                                 running slice
                                                                 Behaves close to FCFS for these bursts; poor interactive
  20
                                                                 response
SJF may starve long jobs if short jobs keep arriving. Priority scheduling may starve low-priority jobs. Ageing gradually
increases the priority of a waiting job. A multilevel feedback queue (MLFQ) begins new/interactive jobs in a high-priority
queue with a short quantum. Jobs that repeatedly use the full quantum move to lower queues with longer quanta.
Periodic priority boosts prevent starvation.

Recommendation: use MLFQ for the mixed video service. Short thumbnail jobs receive quick service, while long encoding
jobs still receive CPU time in lower queues. Validate the policy with actual workload traces; SRTF gives the best average
waiting time for the small sample but requires burst-time estimates and can starve long jobs.



Q3 – Threads (6 Marks)
A thread is a path of execution inside a process. Threads in the same process share code, data/heap, address space and
open file descriptors. Each thread has its own stack, registers, program counter and thread ID.
<PARSED TEXT FOR PAGE: 6 / 19>
    Thread model                                            Description          Evaluation
                                                                                 Low overhead, but one blocking call
                                          Many user threads map to one kernel
 Many-to-one                                                                     can block all threads and no true
                                          thread
                                                                                 multi-core parallelism
                                                                                 Parallelism and independent
                                          Each user thread maps to a kernel
 One-to-one                                                                      blocking; more kernel resources and
                                          thread
                                                                                 creation overhead
                                                                                 Flexible concurrency, but
                                          Many user threads multiplexed over
 Many-to-many                                                                    implementation and scheduling are
                                          several kernel threads
                                                                                 more complex
POSIX pthreads on Linux normally use the one-to-one model. A thread pool limits the number of active worker threads
and avoids creating one thread for every incoming frame.

Working pthread camera-frame benchmark
#define _POSIX_C_SOURCE 200809L
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>


#define CAMERAS 64
#define FRAMES 20000


typedef struct { int start, end; } Job; long
results[CAMERAS];


void *worker(void *arg)
{
      Job *j = (Job *)arg;
      for (int c = j->start; c < j->end; c++) { long sum = 0;
           for (int f = 0; f < FRAMES; f++) sum += (c
               * 31L + f) % 255;
           results[c] = sum;
      }
      return NULL;
}


double run_pool(int workers)
{
      pthread_t th[16]; Job
      jobs[16];
      int chunk = (CAMERAS + workers - 1) / workers; struct
      timespec a, b; clock_gettime(CLOCK_MONOTONIC, &a);


      for (int i = 0; i < workers; i++) { jobs[i].start = i *
           chunk; jobs[i].end = jobs[i].start + chunk;
           if (jobs[i].end > CAMERAS) jobs[i].end = CAMERAS; pthread_create(&th[i],
            NULL, worker, &jobs[i]);
      }
      for (int i = 0; i < workers; i++) pthread_join(th[i], NULL);


      clock_gettime(CLOCK_MONOTONIC, &b);
      return (b.tv_sec-a.tv_sec) + (b.tv_nsec-a.tv_nsec)/1e9;
}


int main(void)
{
      int counts[] = {1, 4, 8, 16}; double
      base = 0;
      for (int i = 0; i < 4; i++) { double t =
           run_pool(counts[i]); if (i == 0) base =
           t;
           printf("%d threads: %.6f sec, speedup %.2fx\n", counts[i], t, base /
<PARSED TEXT FOR PAGE: 7 / 19>
t);
<PARSED TEXT FOR PAGE: 8 / 19>
    }
    return 0;
}




Compile/run:

gcc -std=c11 -O2 -Wall -Wextra -pthread thread_pool.c -o thread_pool
./thread_pool




Record your output for 1, 4, 8 and 16 threads. Do not copy invented times. Speed-up = serial time / parallel time. Speed-
up stops increasing because of limited CPU cores, thread scheduling, memory bandwidth, synchronization and work that
cannot be parallelized. For a fair experiment, run each configuration several times and compare the median.

Alternative using processes: each process has its own address space, so it usually costs more memory and process-
creation/context-switch overhead. Results must be combined using pipes, shared memory or message queues. Threads
can share result arrays directly, but shared counters must be protected using a mutex or atomic operation. A data race
makes the result undefined.



Q4 – Inter-Process Communication (6 Marks)
IPC allows separate processes to exchange data. A pipe is a byte stream maintained by the kernel. Shared memory
maps the same memory region into multiple processes and avoids copying every item through the kernel, but needs
explicit synchronization.

1. Pipe implementation – sensor reader and analyser
#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>
#include <stdlib.h>


int main(void)
{
    int fd[2];
    if (pipe(fd) == -1) { perror("pipe"); return 1; }


    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return 1; }


    if (pid == 0) { close(fd[1]);
         int x, count = 0, sum = 0, max = 0; ssize_t
         n;
         while ((n = read(fd[0], &x, sizeof x)) > 0) { if (n != sizeof
                 x) continue;
                 if (count == 0 || x > max) max = x; sum +=
                 x;
                 count++;
         }
         printf("analyser: %d readings, average %.1f, max %d\n", count,
                    count ? (double)sum / count : 0.0, max);
         close(fd[0]);
         fflush(stdout);
         _exit(0);
    }


    close(fd[0]);
    int readings[] = {31, 33, 36, 34, 41, 38}; for (int i = 0; i
    < 6; i++)
         if (write(fd[1], &readings[i], sizeof readings[i]) < 0) perror("write");
<PARSED TEXT FOR PAGE: 9 / 19>
close(fd[1]); waitpid(pid,
NULL, 0);
<PARSED TEXT FOR PAGE: 10 / 19>
    printf("reader: done\n"); return 0;
}




Compile/run:

gcc -std=c11 -Wall -Wextra pipe_demo.c -o pipe_demo
./pipe_demo




Expected output:

analyser: 6 readings, average 35.5, max 41 reader:
done




The child receives end-of-file (read returns 0) only after every file descriptor referring to the pipe write end is closed. If the
parent does not close fd[1], the child waits forever because it cannot know that no more data will arrive.

2. Shared-memory alternative with process-shared semaphore
#define _GNU_SOURCE
#include <stdio.h>
#include <unistd.h>
#include <sys/wait.h>
#include <sys/mman.h>
#include <semaphore.h>
#include <stdlib.h>


typedef struct
    { sem_t ready;
    int value[6]; int
     count;
} Shared;


int main(void)
{
    Shared *s = mmap(NULL, sizeof(Shared), PROT_READ | PROT_WRITE,
                        MAP_SHARED | MAP_ANONYMOUS, -1, 0);
    if (s == MAP_FAILED) { perror("mmap"); return 1; }


    sem_init(&s->ready, 1, 0); pid_t pid
    = fork();
    if (pid == 0) { sem_wait(&s-
         >ready); int sum = 0,
         max = 0;
         for (int i = 0; i < s->count; i++) { sum += s-
                 >value[i];
                 if (i == 0 || s->value[i] > max) max = s->value[i];
         }
         printf("shared analyser: %d readings, average %.1f, max %d\n", s-
                     >count, (double)sum / s->count, max);
         _exit(0);
    }


    int a[] = {31, 33, 36, 34, 41, 38};
    s->count = 6;
    for (int i = 0; i < 6; i++) s->value[i] = a[i]; sem_post(&s-
    >ready);
    waitpid(pid, NULL, 0);
    sem_destroy(&s->ready);
    munmap(s, sizeof(Shared));
    return 0;
}
<PARSED TEXT FOR PAGE: 11 / 19>
Compile/run:
<PARSED TEXT FOR PAGE: 12 / 19>
gcc -std=c11 -Wall -Wextra shared_demo.c -o shared_demo -pthread
./shared_demo




The semaphore is process-shared because pshared is 1. It ensures the child reads only after the parent has filled the
shared buffer. This example transfers a fixed batch. A continuous pipeline needs a circular buffer with empty/full
semaphores and a mutex.

3. Comparison and growth investigation
    Method                                Copying / synchronization                Strength and limitation
                                          Kernel-managed byte stream; data is      Simple and safe for producer-
  Pipe                                    copied between user and kernel           consumer streams; good for modest
                                          buffers; close signals EOF               data
                                          Processes access the same mapped
                                                                                   High throughput for large data;
                                          pages; no per-message kernel copy
  Shared memory                                                                    synchronization and lifecycle are
                                          after setup; needs
                                          semaphores/mutexes                       programmer responsibility
                                          Kernel copies messages into and out
                                                                                   Convenient structured messages;
  Message queue                           of queue; message boundaries
                                                                                   queue limits and copying overhead
                                          retained
Measure 1 MB, 10 MB and 100 MB for each implementation using clock_gettime(CLOCK_MONOTONIC). Use the same
data size, same machine and multiple runs. Report median transfer time and throughput = bytes / seconds. The expected
trend is that shared memory may perform better for large transfers because it avoids repeated data copies, while a pipe is
simpler and may be preferable for small streams.



Q5 – Synchronisation: Critical Sections, Semaphores and Monitors (11 Marks)
1. Critical-section requirements
     Mutual exclusion: only one process/thread at a time executes the protected critical section.
     Progress: if no thread is in the critical section and some want to enter, selection of the next thread cannot be
      postponed indefinitely.
     Bounded waiting: after a thread requests entry, there is a finite bound on how many other entries may occur before it
      gets a turn.

2. Peterson’s solution
For two processes, Peterson’s algorithm uses flag[2] to show intention to enter and turn to give the other process priority.
A process sets its flag, sets turn to the other process, and waits while the other flag is true and turn belongs to the other
process. This satisfies mutual exclusion, progress and bounded waiting under the classical sequentially consistent
memory model. On modern CPUs and compilers, reordering and caching can break the assumptions unless suitable
atomic variables and memory-order rules are used. Use tested mutexes rather than hand-written Peterson locking in
production.

3. Binary and counting semaphores
A binary semaphore has values 0 or 1 and can provide mutual exclusion. A counting semaphore tracks multiple identical
resources. wait() decrements the semaphore or blocks; signal()/post() increments it and may wake a waiting thread. For
seat booking, protect the seat availability check and update together. A single global lock is safe but creates contention.

wait(train_lock);
if (seat_is_free(seat)) {
     mark_seat_booked(seat);
    success = 1;
}
signal(train_lock);




4. Classic synchronization problems
    Problem                                                        Semaphore approach
<PARSED TEXT FOR PAGE: 13 / 19>
                                                             empty counts free buffer slots; full counts filled slots;
    Producer-consumer
                                                             mutex protects buffer indexes and data
                                                             mutex protects read_count; first reader locks writer
  Readers-writers                                            semaphore; last reader releases it; writers take exclusive
                                                             semaphore
                                                             Use a waiter semaphore or resource ordering to prevent
  Dining philosophers                                        circular wait; acquire forks in a consistent order
A monitor encapsulates shared data and procedures with automatic mutual exclusion. Condition variables allow threads
to wait and be signalled when a condition becomes true. Always test the condition in a while loop because a thread may
wake when the condition is no longer true.

5. Complete bounded-buffer code
#include <stdio.h>
#include <pthread.h>
#include <semaphore.h>


#define SIZE 5
#define ITEMS 20


int buffer[SIZE], in = 0, out = 0; sem_t
empty, full;
pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
long consumed_sum = 0;
int consumed_count = 0;


void *producer(void *arg)
{
      (void)arg;
      for (int item = 1; item <= ITEMS; item++) {
           sem_wait(&empty); pthread_mutex_lock(&lock);
           buffer[in] = item; in =
           (in + 1) % SIZE;
           pthread_mutex_unlock(&lock);
           sem_post(&full);
      }
      return NULL;
}


void *consumer(void *arg)
{
      (void)arg;
      for (int k = 0; k < ITEMS; k++) {
           sem_wait(&full);
           pthread_mutex_lock(&lock); int
           item = buffer[out];
           out = (out + 1) % SIZE; consumed_sum
           += item; consumed_count++;
           pthread_mutex_unlock(&lock);
           sem_post(&empty);
      }
      return NULL;
}


int main(void)
{
      pthread_t p, c; sem_init(&empty, 0,
      SIZE);
      sem_init(&full, 0, 0);


      pthread_create(&p,       NULL,      producer,   NULL);
      pthread_create(&c, NULL, consumer, NULL);
      pthread_join(p, NULL);
      pthread_join(c, NULL);
<PARSED TEXT FOR PAGE: 14 / 19>
printf("items consumed: %d, sum = %ld (expected %d)\n",
<PARSED TEXT FOR PAGE: 15 / 19>
               consumed_count, consumed_sum, ITEMS * (ITEMS + 1) / 2);


       sem_destroy(&empty);
       sem_destroy(&full);
       pthread_mutex_destroy(&lock);
       return 0;
}




Compile/run:

gcc -std=c11 -Wall -Wextra -pthread producer_consumer.c -o pc
./pc




Expected output: items consumed: 20, sum = 210 (expected 210). Run 100 times with: for i in $(seq 1 100); do ./pc; done.
Every run should show 210.

For four producers and four consumers, change the code to create arrays of four producer and four consumer threads,
and distribute unique item IDs across producers. Use a single shared next-item counter protected by the mutex or an
atomic counter. Ensure total produced equals total consumed. The simple code above has one producer and one
consumer as the supplied starter expects.

6. Lock granularity for railway booking
    Lock design                                               Throughput / correctness evaluation
                                                              Simplest and safe, but all trains block one another; lowest
  One global lock
                                                              concurrency
                                                              Different trains can be booked concurrently while seats on
  One lock per train
                                                              the same train are protected; good balance
                                                              More concurrency, but requires careful protection of
  One lock per coach                                          coach-level and train-level totals and avoids lock-order
                                                              deadlocks
Recommendation: one lock per train is a good default. It prevents double booking for a train while allowing unrelated
trains to proceed concurrently. If measurements show contention within a very busy train, use per-coach locks with a
documented lock order and atomic train-level counters. Benchmark throughput using concurrent booking threads; do not
claim a numeric throughput without running it.

7. Atomic operations and spin locks
C11 atomic_fetch_add can update a simple counter without a mutex and is appropriate for short independent counter
updates. It does not by itself protect a multi-step seat check-and-book operation. A spin lock repeatedly checks the lock
and wastes CPU while waiting; it may be useful only for extremely short critical sections on suitable multiprocessor
systems. A semaphore/mutex is better for long critical sections because waiting threads can sleep rather than consume
CPU. Test 1, 4 and 16 threads and compare elapsed time and CPU time.



Q6 – Deadlock Handling and Banker’s Algorithm (13 Marks)
A. Four necessary conditions for deadlock (2 Marks)
      Mutual exclusion: at least one resource is non-shareable, such as an exclusive GPU reservation or licence token.
      Hold and wait: a job holds one resource while waiting for another.
      No preemption: resources cannot be forcibly taken away; the job releases them voluntarily.
      Circular wait: a cycle exists, such as Job A waits for a licence held by B, B waits for storage held by C, and C waits
       for a GPU held by A.

Resource-allocation graph: represent processes/jobs as circles and resources as rectangles. A request edge is Job →
Resource; an assignment edge is Resource → Job. A cycle is necessary for deadlock in a single-instance resource
system. With multiple instances, a cycle indicates possible deadlock, not always certain deadlock.

GPU → Job A → Licence → Job B → Storage → Job C → GPU
<PARSED TEXT FOR PAGE: 16 / 19>
B. Prevention, avoidance, detection/recovery and ignoring (3 Marks)
     Strategy                                               How it works                            Evaluation for research centre
                                                            Break at least one necessary
                                                                                                    Strong guarantee but can reduce
     Prevention                                             condition, e.g. impose a global
                                                            resource order                          flexibility and utilization
                                                                                                    Prevents unsafe allocations but
                                                            Grant a request only if the resulting
                                                                                                    needs maximum demands in
     Avoidance                                              state remains safe; Banker’s
                                                                                                    advance and adds request-time
                                                            algorithm
                                                                                                    computation
                                                            Allow allocation; periodically detect   Flexible; detection costs CPU and
     Detection and recovery                                 cycles/unsafe waits and abort or roll   recovery may lose long GPU
                                                            back jobs                               computations
                                                                                                    Low overhead but unacceptable for
     Ignore (ostrich)                                       Do not handle deadlock explicitly       critical shared laboratory resources if
                                                                                                    jobs can block the whole cluster

C. Banker’s algorithm – data and safety check (4 Marks)
The assignment gives 5 processes and 3 resource types, with Available = (3,3,2). The standard matrices shown are:

  Process                          Allocation A B C               Maximum A B C                   Need = Max−Allocation
  P0                               010                            753                             743
  P1                               200                            322                             122
  P2                               302                            902                             600
  P3                               211                            222                             011
  P4                               002                            433                             431
Safety algorithm: Work starts as Available. Find an unfinished process whose Need is less than or equal to Work. Pretend
it finishes, add its Allocation to Work, mark it finished and append it to the safe sequence. If no unfinished process can
proceed, the state is unsafe.

#include <stdio.h>

#define P 5
#define R 3

int avail[R] = {3, 3, 2};
int maxm[P][R] = {
       {7, 5, 3}, {3, 2, 2}, {9, 0, 2},
       {2, 2, 2}, {4, 3, 3}
};
int alloc[P][R] = {
       {0, 1, 0}, {2, 0, 0}, {3, 0, 2},
       {2, 1, 1}, {0, 0, 2}
};


int is_safe(int seq[P])
{
       int work[R], finish[P] = {0}, count = 0;
       for (int r = 0; r < R; r++) work[r] = avail[r];


       while (count < P) { int
            found = 0;
            for (int p = 0; p < P; p++) { if
                  (finish[p]) continue; int
                  possible = 1;
                  for (int r = 0; r < R; r++)
                        if (maxm[p][r] - alloc[p][r] > work[r]) possible = 0;


                  if (possible) {
                        for (int r = 0; r < R; r++) work[r] += alloc[p][r]; finish[p] = 1;
                        seq[count++] = p;
                        found = 1;
<PARSED TEXT FOR PAGE: 17 / 19>
                 }
           }
           if (!found) return 0;
     }
     return 1;
}


void request(int p, int req[R])
{
     int seq[P];
     for (int r = 0; r < R; r++) {
           if (req[r] > maxm[p][r] - alloc[p][r]) {
                 printf("P%d request: exceeds maximum claim\n", p); return;
           }
           if (req[r] > avail[r]) {
                 printf("P%d request: must wait (not available)\n", p); return;
           }
     }


     for (int r = 0; r < R; r++) { avail[r] -=
           req[r];
           alloc[p][r] += req[r];
     }


     if (is_safe(seq)) {
           printf("P%d request: granted, safe sequence", p); for (int i =
          0; i < P; i++) printf(" P%d", seq[i]); printf("\n");
     } else {
          for (int r = 0; r < R; r++) { avail[r] +=
                req[r]; alloc[p][r] -= req[r];
           }
           printf("P%d request: denied (unsafe)\n", p);
     }
}


int main(void)
{
     int seq[P];
     if (is_safe(seq)) { printf("initial state
           safe:");
           for (int i = 0; i < P; i++) printf(" P%d", seq[i]); printf("\n");
     }


     int r1[R] = {1, 0, 2};
     int r2[R] = {3, 3, 0};
     int r3[R] = {0, 2, 0};
     request(1,       r1);
     request(4,       r2);
     request(0,       r3);
     return 0;
}




Compile/run:

gcc -std=c11 -Wall -Wextra banker.c -o banker
./banker



Expected result: initial state safe sequence P1 P3 P4 P0 P2; P1 request (1,0,2) granted; P4 request (3,3,0) must wait
because available resources are insufficient; P0 request (0,2,0) denied because the tentative allocation is unsafe.
<PARSED TEXT FOR PAGE: 18 / 19>
Why P0 request (0,2,0) is unsafe
After P1 receives (1,0,2), Available becomes (2,3,0). P1 allocation becomes (3,0,2), so its remaining Need is (0,2,0). P1
can finish and release its allocation, making Work = (5,3,2). P3 can then finish, making Work = (7,4,3). P4 can finish,
making Work = (7,4,5). Now consider granting P0 (0,2,0): the resulting Available before safety testing is (7,1,0), and P0
Need becomes (7,2,3), which cannot be met. P2 Need is (6,0,0), so P2 can finish and release (3,0,2), giving (10,1,2), but
P0 still needs B=2 while only B=1 is available; P1/P3/P4 have already been treated as finished in this possible sequence.
No remaining process can complete, so the tentative state is unsafe and the request is rolled back.

D. Predict running time (1 Mark)
For n processes and m resource types, one safety check may scan up to n processes in each of up to n completion
rounds, checking m resource values per process. Its worst-case time is O(m × n²). Space is O(m + n) for Work, Finish
and the safe sequence, excluding the input matrices.

E. Measure 10, 100 and 1,000 processes (1 Mark)
The supplied fixed-size program has P=5. To measure scaling, generalize the arrays and input generation to n=10, 100
and 1,000, while keeping m=3. Use clock_gettime(CLOCK_MONOTONIC) around repeated calls to is_safe(). Generate
safe cases where processes can finish in sequence. Record the median of at least 20 runs.

    Processes n                     Resource types m              Measured safety-check         Expected trend
                                                                  time (fill in)
    10                              3                                                         Baseline
                                                                                              Approximately grows
 100                            3                                                             toward 100× for worst-case
                                                                                              quadratic work vs n=10
                                                                                              Approximately grows
 1000                           3                                                             toward 100× for worst-case
                                                                                              quadratic work vs n=100
The exact ratio may differ because the test data, early completion order, compiler optimization, CPU caches and OS
scheduling affect observed time. Do not enter fabricated measurements.

F. Final deadlock strategy recommendation (2 Marks)
Use prevention for simple fixed resources where a global resource ordering is practical, and avoidance with Banker’s
algorithm for a small set of jobs that can declare maximum resource needs. For dynamic GPU/licence/storage jobs whose
maximum demand is difficult to know, use timeouts, leases, periodic deadlock detection, checkpointing and
recovery/rollback. Maintain monitoring and an administrator override. Do not rely only on the ostrich approach for shared
critical equipment.

Banker’s algorithm gives a safety guarantee but requires maximum claims in advance and adds O(mn²) worst-case work
per safety check. For a large, changing cluster, running it for every small allocation may be expensive. A hybrid policy is
therefore more practical: reserve known resources safely, enforce lock/resource ordering where possible, and use
detection/recovery for flexible workloads.



Conclusion
The online examination service should use bounded worker processes and lightweight session handling, while CPU
scheduling should favour short interactive jobs without starving long encodes. POSIX thread pools can parallelize camera
work, and IPC pipes or shared memory can connect sensor and analysis processes. Semaphores, mutexes and monitors
prevent race conditions in ticket booking. The research cluster should combine prevention, avoidance where maximum
claims are known, and detection/recovery for dynamic workloads.



GitHub submission and README checklist
        Create repository CSA04-<RegisterNumber>-Assignment2.
        Create Task01 through Task06 folders and place the related source files and evidence in each folder.
        Compile C programs using gcc -std=c11 -Wall -Wextra; add -pthread where required.
        Record Linux distribution, kernel version, gcc version and exact commands in README.md.
<PARSED TEXT FOR PAGE: 19 / 19>
    Run the programs and capture terminal output. Use ps and /proc for Q1; run scheduling tests for Q2; record timings
     for Q3/Q4/Q5/Q6.
    Commit progressively with at least one meaningful commit per task and push the repository.
    Paste the working GitHub URL on the cover page and in the report.
    Be prepared to explain the design, code, Gantt charts, calculations and measured results during viva.



Suggested README.md
# CSA04 Operating Systems – Assignment 2
- Name: M. VENKATESH
- Register Number: <your register number>
- Linux distribution/version: <fill in>
- Kernel: <uname -r>
- GCC: <gcc --version>


## Compile examples
gcc -std=c11 -Wall -Wextra process_demo.c -o process_demo gcc
-std=c11 -Wall -Wextra rr.c -o rr
gcc -std=c11 -Wall -Wextra -pthread thread_pool.c -o thread_pool gcc
-std=c11 -Wall -Wextra pipe_demo.c -o pipe_demo
gcc -std=c11 -Wall -Wextra -pthread producer_consumer.c -o pc gcc
-std=c11 -Wall -Wextra banker.c -o banker


## Results
Add actual program outputs, measured timings and screenshots for Q1–Q6.