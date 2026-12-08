## Snowflake
### High level overview

<v-clicks>

Hybrid between HP and EBR. 

To be **fast** it works as if it is EBR at the beginning;

To be **robust** and reduce memory usage, it *ejects* non-cooperative threads, if they exist, from active to quiescent state and individually protects each of their local pointers from reclamation (like HP).

Then the global epoch can be advanced and retired blocks be reclaimed, thereby guaranteeing robustness.

</v-clicks>

---
hideInToc: true
---

## So, how does it ACTUALLY works

It has a very similar **API** to HP, it requires the user to protect a local pointer before dereferencing it even though it's protected by global consensus. That's because epoch consensus may eject a thread and revoke its protection of the local pointer.


---
transition: view-transition
hideInToc: true
---

## Snowflake paths

- **Normal execution (EBR-like)**
- **Ejection path (Transition to HP)**
- **Recovery path**

---
transition: view-transition
hideInToc: true
---

## Snowflake paths

- **Normal execution (EBR-like)**

    1. Thread enters active state
    2. Read shared pointer (no dereference yet)
    3. Calls `protect(l)`, which:
        * Writes `l` into a **private** protected pointer list
        * It returns `true`, thus it's safe to dereference
    4. Calls `unprotect(l)` to remove it from its private list. If `l` is also unlinked from the data structure, it calls `retire(l)` to defer reclamation until the epoch advances.

- **Ejection path (Transition to HP)**
- **Recovery path**

---
transition: view-transition
hideInToc: true
---

## Snowflake paths

- **Normal execution (EBR-like)**
- **Ejection path (Transition to HP)**

If a thread (say, Thread B) stalls in an active state and prevents the global epoch from advancing, another thread (Thread A) intervenes to unblock reclamation:

1. A acquires B's ejection lock, enumerates B's private protected pointer list, and publishes those pointers globally so other threads treat them as Hazard Pointers.
2. A marks B as ejected (transitioning it out of its active state into a quiescent state).
3. A changes the OS memory page permissions of B's protected pointer list to read-only !!!
4. With B no longer blocking epoch consensus, A releases the ejection lock, advances the global epoch, and reclaims unreferenced retired memory blocks.

- **Recovery path**

---
transition: view-transition
hideInToc: true
---

## Snowflake paths

- **Normal execution (EBR-like)**
- **Ejection path (Transition to HP)**
- **Recovery path**

When B resumes execution, two things can happen:

1. If it already passed `protect(l)` before ejection: B can **still** safely dereference `l` because A published it globally during ejection before advancing the epoch.
2. If it calls `protect(l)` after ejection:
    * B attempts to write `l` into its private protected pointer list.
    * Because A marked that list read-only, the write triggers an OS page fault exception.
    * Snowflake's custom page fault handler catches the exception, acquires B's ejection lock, restores write permissions, cleans up the ejection state, and notifies B that it was ejected (`protect(l)` returns false).

Seeing false, B aborts dereferencing `l`, calls `set_active()` to rejoin a fresh epoch, and retries its operation from the start.

---
transition: view-transition
hideInToc: true
---

## Safety in paths

- **Normal execution (EBR-like)**
- **Ejection path (Transition to HP)**
- **Recovery path**
---
transition: view-transition
hideInToc: true
---

## Safety in paths

- **Normal execution (EBR-like)**

Use-after-free is prevented the same way as with EBR: a local pointer created iniside an active state is safe to protect and dereference inside the same active state thanks to epoch consensus.

- **Ejection path (Transition to HP)**
- **Recovery path**
---
transition: view-transition
hideInToc: true
---

## Safety in paths

- **Normal execution (EBR-like)**
- **Ejection path (Transition to HP)**

Already explained, review this part

- **Recovery path**

---
hideInToc: true
---

## Drawbacks

Since it was built around the .NET Core and GC, it has many constraints that make it: 

* **Not widely applicable**: 
    * **Unique owner condition**: Can't even make Triber's stack work
    * No pointer tagging, no pointer integer casting, no heap storing of local pointers, no passing of local pointer between threads
* **Not self-contained**: relies on custom OS-level *page fault*
* **Not strictly robust**: because the ejection algorithm uses an "ejection lock" to coordinate.