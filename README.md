<h1 align="center">OS Laboratory Activity 4</h1>

<h2 align="center">Implementing Threads and Multithreading Using Python and GitHub</h2>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white">
  <img alt="Environment" src="https://img.shields.io/badge/Environment-GitHub%20Codespaces-181717?logo=github&logoColor=white">
  <img alt="Course" src="https://img.shields.io/badge/Course-BCA151%20Operating%20Systems%20Lab-8B0000">
  <img alt="Tasks" src="https://img.shields.io/badge/Tasks-4-0077B6">
  <img alt="Topic" src="https://img.shields.io/badge/Topic-Multithreading-E07B39">
  <img alt="Synchronization" src="https://img.shields.io/badge/Synchronization-join%20%26%20Lock-6F42C1">
  <img alt="Dependencies" src="https://img.shields.io/badge/Dependencies-None-lightgrey">
  <img alt="Status" src="https://img.shields.io/badge/Status-Completed-4c1">
</p>

<p align="center">
  <b>Mindanao State University - Iligan Institute of Technology</b>
  College of Computer Studies, Department of Computer Applications
</p>

---

## Student Information

- **Name:** Miche Louie B. Acompañado
- **Course and Section:** BCA151 - B186.1
- **Instructor:** Maria Fe Bahinting
- **Date Submitted:** November 21, 2026

---

## Table of Contents

1. [Laboratory Description](#laboratory-description)
2. [Completed Tasks](#completed-tasks)
3. [Learning Outcomes](#learning-outcomes)
4. [Repository Structure](#repository-structure)
5. [How to Run](#how-to-run)
6. [Screenshots](#screenshots)
7. [Answers to Guide Questions](#answers-to-guide-questions)
8. [Section VII Questions](#section-vii-questions)
9. [Submission](#submission)

---

## Laboratory Description

This laboratory demonstrates thread creation, multithreading, thread coordination, and shared-resource management using Python. The programs use Python's built-in `threading` module and were written, run, and managed through GitHub Codespaces.

---

## Completed Tasks

| Task | Description | File | Status |
|:----:|-------------|------|:------:|
| 1 | Single Thread | `task1_single_thread.py` | Completed |
| 2 | Multiple Threads | `task2_multiple_threads.py` | Completed |
| 3 | Thread Synchronization using `join()` | `task3_thread_synchronization.py` | Completed |
| 4 | Shared Resource Management using `Lock()` | `task4_thread_lock.py` | Completed |

---

## Learning Outcomes

- Create and execute threads.
- Demonstrate concurrent execution.
- Explain thread coordination.
- Apply locks to protect shared resources.

---

## Repository Structure

```
Threads-and-Multithreading-Lab/
│
├── README.md
├── task1_single_thread.py
├── task2_multiple_threads.py
├── task3_thread_synchronization.py
├── task4_thread_lock.py
└── screenshots-lab4/
    ├── task1.PNG
    ├── task1-deletedJSON.PNG
    ├── task2.PNG
    ├── task3.PNG
    ├── task3-deletedJSON.PNG
    ├── task4.PNG
    └── task4-deletedWithLock.PNG
```

---

## How to Run

Open a terminal in the project folder and run each program with Python:

```bash
python task1_single_thread.py
python task2_multiple_threads.py
python task3_thread_synchronization.py
python task4_thread_lock.py
```

If `python` doesn't work on your machine, use `python3` instead. No external libraries are needed.

---

## Screenshots

All programs were run in GitHub Codespaces. For Tasks 1, 3, and 4, I also ran an experiment where I removed `join()` or the lock to see what changes. I restored the original code afterward, so the `.py` files in this repository are the final working versions.

### Task 1: Single Thread

| Normal Run (with `join()`) | Experiment (`join()` removed) |
|:--------------------------:|:-----------------------------:|
| <img src="screenshots-lab4/task1.PNG" alt="Task 1 normal run"> | <img src="screenshots-lab4/task1-deletedJSON.PNG" alt="Task 1 without join"> |

**Observation:** With `join()`, "Program completed." prints last. Without it, the message printed right after "Number: 1", before the thread was done.

### Task 2: Multiple Threads

<p align="center">
  <img src="screenshots-lab4/task2.PNG" alt="Task 2 run" width="75%">
</p>

**Observation:** Both threads run at the same time and print alternately, and "Both threads completed." appears only after both have finished.

### Task 3: Thread Synchronization using `join()`

| Normal Run (with `join()`) | Experiment (`join()` removed) |
|:--------------------------:|:-----------------------------:|
| <img src="screenshots-lab4/task3.PNG" alt="Task 3 normal run"> | <img src="screenshots-lab4/task3-deletedJSON.PNG" alt="Task 3 without join"> |

**Observation:** With `join()`, the main program waits for "Download completed." Without it, "Main program continues." printed first.

### Task 4: Shared Resources using `Lock()`

| Normal Run (with lock) | Experiment (lock removed) |
|:----------------------:|:-------------------------:|
| <img src="screenshots-lab4/task4.PNG" alt="Task 4 normal run"> | <img src="screenshots-lab4/task4-deletedWithLock.PNG" alt="Task 4 without lock"> |

**Observation:** The counter reached 200000 with the lock. It also reached 200000 in all three runs without the lock, which is explained in the Task 4 answers below.

---

## Answers to Guide Questions

### Task 1: Creating and Executing a Single Thread

**1. What is the purpose of `threading.Thread()`?**
It creates a new thread object. I pass the function I want the thread to run through the `target` argument. Creating it doesn't run anything yet. It just sets the thread up so it's ready to start.

**2. What happens when `start()` is executed?**
`start()` actually launches the thread. The function in `target` begins running on its own thread while the main program keeps going at the same time.

**3. What is the purpose of `join()`?**
`join()` makes the calling thread, which here is the main program, wait until the other thread has finished. It's how I made sure "Program completed." only prints after all five numbers are done.

**4. What happens if `join()` is removed?**
The main program doesn't wait. In my run, "Program completed." printed right after "Number: 1", and the other numbers came out afterward. Python still waits for the thread to finish before the whole program exits, but the output is no longer in the order I wanted.

### Task 2: Implementing Multiple Threads

**1. How many threads are created in the program?**
I created two threads, `t1` and `t2`. Counting the main thread that runs the script, there are three threads in total.

**2. Do the two threads execute independently?**
Yes. Each thread runs its own function and has its own loop and its own `sleep()`, so neither one waits for the other.

**3. Why might the output order change when the program is executed again?**
The operating system scheduler decides which thread gets CPU time and when. Both threads wake up from `sleep(1)` at almost the same moment, so which one prints first can change from run to run. My run happened to alternate neatly between Thread 1 and Thread 2, but that isn't guaranteed.

**4. What is the difference between sequential and concurrent execution?**
In sequential execution, tasks run one after another, so Thread 2 would only start after Thread 1 finished, taking about 10 seconds in total. In concurrent execution, the tasks overlap in time, so both finish in about 5 seconds.

### Task 3: Thread Synchronization Using `join()`

**1. Why does the main program wait when `join()` is used?**
`join()` blocks the main thread until `t1` finishes. That's why "Download completed." always appears before "Main program continues." when `join()` is there.

**2. What happens when `join()` is removed?**
The main program doesn't wait for the download. In my run, "Main program continues." printed before "Download completed.", which is the wrong order if the program actually needs the downloaded file.

**3. In what situations is thread synchronization necessary?**
It's needed whenever one task depends on another one finishing first. Examples are waiting for a file to finish downloading before opening it, collecting results from several threads before using them, or making sure threads are done before the program closes files or connections. It's also needed when threads share data.

### Task 4: Managing Shared Resources Using Thread Locks

**1. What is a shared resource?**
It's any data or resource that more than one thread can access, like a variable, a file, a list, or a database connection. In this lab, the shared resource is the `counter` variable.

**2. What is a race condition?**
A race condition happens when the result depends on the timing of the threads. `counter += 1` looks like one step, but it's really read, add, then write back. If two threads read the same value before either one writes, one update gets lost and the final number is wrong.

**3. What is the purpose of `threading.Lock()`?**
A lock lets only one thread at a time run the protected code. A thread has to acquire the lock first, and any other thread has to wait until it's released.

**4. What is a critical section?**
It's the part of the code that touches the shared resource and must only be run by one thread at a time. In my program, it's the `counter += 1` line inside the `with lock:` block.

**5. Why is synchronization important when multiple threads access shared data?**
Without it, threads can overwrite each other's changes, which leads to lost updates, corrupted data, and results that change from run to run. Synchronization keeps the data correct and the program predictable.

> **Note on my experiment:** After removing `with lock:`, I ran the program three times and the final counter was still 200000 every time. That doesn't mean the code is safe. The manual says results can vary by Python version and environment, and with a short loop like this the threads may rarely get interrupted in the middle of an update. The race condition is still possible, it just didn't show up in my runs, which is why I kept the lock in the final version.

---

## Section VII Questions

**1. What is the difference between a process and a thread?**
A process is a program that's running, with its own memory space and resources. A thread is a smaller unit of execution inside a process. Threads in the same process share its memory and resources, while separate processes are isolated from each other.

**2. What are the advantages of using multithreading?**
- The program stays responsive while doing long tasks.
- Threads share memory, so they can share data easily.
- Creating a thread costs less than creating a whole new process.
- Waiting tasks like downloads or file reading can overlap instead of running one by one.
- It can make better use of multi-core processors.

**3. How does multithreading improve application responsiveness?**
Slow work such as downloading a file or loading data can run in a separate thread, so the main thread can keep handling the user. That way the app doesn't freeze while it waits.

**4. What is the difference between concurrency and parallelism?**
Concurrency means handling multiple tasks that overlap in time, by switching between them. Parallelism means tasks are literally running at the same moment on different CPU cores. Concurrency is about how the work is structured, and parallelism is about how it's executed.

**5. Why is a lock necessary when multiple threads access shared data?**
A lock makes sure only one thread changes the data at a time. Without it, two threads can read and write the same value together and cause lost updates, like what could happen to the counter in Task 4.

**6. What might happen if a thread is not properly synchronized?**
There could be race conditions, lost updates, corrupted or inconsistent data, and output that changes between runs. These bugs are hard to find because the program may work fine most of the time and only fail occasionally.

**7. Can multiple threads execute simultaneously on a single-core processor? Explain.**
Not truly at the same time. A single core can only run one instruction stream at a time. The operating system switches quickly between threads (time slicing and context switching), so they look like they run together, but this is concurrency and not parallelism.

**8. How does the operating system manage kernel-level threads?**
The kernel knows about kernel-level threads and handles them directly. It creates them, keeps track of each one's state (running, ready, or blocked), and schedules them onto CPU cores. It does the context switching between them, and if one thread blocks, for example on I/O, the kernel can run another thread from the same process. Python's `threading` module uses these native OS threads.

---

## Submission

- **Repository:** `Threads-and-Multithreading-Lab`
- **Submitted to:** Google Classroom
- **Submitted by:** Miche Louie B. Acompañado, BCA151 - B186.1
