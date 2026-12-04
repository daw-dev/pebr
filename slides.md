---
theme: seriph
background: https://cover.sli.dev
title: 'PEBR: A Marriage of Pointer- and Epoch-Based Reclamation'
info: |
  ## PEBR
  Safe memory reclamation for nonblocking data structures.

  Based on the PLDI 2020 paper by Jeehoon Kang and Jaehwang Jung.
class: text-center
drawings:
  persist: false
transition: slide-left
comark: true
duration: 30min
---

# PEBR

## A Marriage of Pointer- and Epoch-Based Reclamation

Safe memory reclamation for nonblocking data structures

<div class="mt-12 text-sm opacity-80">
Jeehoon Kang · Jaehwang Jung (KAIST)<br>
PLDI 2020
</div>

<div class="abs-br m-6 text-sm opacity-60">
Paper presentation
</div>

<!--
PEBR stands for Pointer- and Epoch-Based Reclamation.
The paper asks whether we can combine the speed of epoch-based reclamation with the robustness of hazard pointers, without Snowflake's dependence on a garbage-collected runtime.
-->

---

# The problem: when can we free a node?

<div class="grid grid-cols-2 gap-8 mt-4">
<div>

Nonblocking data structures coordinate with **CAS**, not locks.

A thread can unlink a node while another thread still holds a **local pointer** to it.

- Free too early → **use-after-free**
- Never free → **unbounded memory**

</div>
<div>

```mermaid {scale: 0.82}
flowchart LR
  H[head] --> A[A]
  A --> B[B]
  B --> C[C]
  T[Thread 2] -. local pointer .-> A
```

</div>
</div>

<div class="mt-6 p-4 rounded border border-primary/20 bg-primary/5 text-sm">
A <b>safe memory reclamation</b> (SMR) scheme decides when no thread can still dereference a block.
</div>

<!--
Unlinking a node from the shared data structure does not mean that other threads are done with it.
They may still be traversing the node through a local pointer.
-->

---

# Use-after-free in Treiber's stack

<div class="grid grid-cols-2 gap-6 mt-2">
<div>

```cpp {*|5|7|*}
optional<T> pop() {
  loop {
    cur = head.load();
    if (cur == nullptr) return {};
    next = cur->next;          // read
    if (head.cas(cur, next)) {
      free(cur);               // unsafe!
      break;
    }
  }
  return std::move(cur->data);
}
```

</div>
<div class="text-sm">

**Interleaving**

1. T1 reads `cur = A`, then `next = A->next`.
2. T2 pops `A` and calls `free(A)`.
3. T1 dereferences `cur->next` → 💥

The block was unlinked, but T1 still had a pointer to it.

<div class="mt-6 p-3 rounded bg-primary/5 border border-primary/20">
<b>Key point:</b> unlinking is not the same as safe reclamation.
</div>

</div>
</div>

<!--
This is the running example used throughout the paper.
Every SMR scheme must prevent exactly this interleaving.
-->

---

# Five properties we want

<div class="grid grid-cols-2 gap-4 mt-4 text-sm">
<div class="p-4 rounded border border-primary/20 bg-primary/5">
<div class="font-bold text-primary">Robust</div>
A non-cooperative thread cannot block reclamation forever.
</div>
<div class="p-4 rounded border border-primary/20 bg-primary/5">
<div class="font-bold text-primary">Fast</div>
No expensive fence or indirection on every dereference.
</div>
<div class="p-4 rounded border border-primary/20 bg-primary/5">
<div class="font-bold text-primary">Compact</div>
No significant per-block space overhead.
</div>
<div class="p-4 rounded border border-primary/20 bg-primary/5">
<div class="font-bold text-primary">Self-contained</div>
No special hardware, OS support, or intrusive runtime hooks.
</div>
<div class="p-4 rounded border border-primary/20 bg-primary/5 col-span-2">
<div class="font-bold text-primary">Widely applicable</div>
Supports real pointer-based data structures, including Harris's and Harris-Herlihy-Shavit's lists.
</div>
</div>

<div class="mt-6 text-center text-lg">
No prior scheme satisfied <b>all five</b> at the same time.
</div>

<!--
These five properties are the evaluation criteria for the rest of the talk.
Keep them in mind when comparing HP, EBR, and Snowflake.
-->

---

# Prior art at a glance

| Scheme | Robust | Fast | Compact | Self-contained | Widely applicable |
| --- | :---: | :---: | :---: | :---: | :---: |
| Hazard pointers (PBR) | ✅ | ❌ | ✅ | ✅ | ❌ |
| Epoch-based (EBR) | ❌ | ✅ | ✅ | ✅ | ✅ |
| Snowflake | ⚠️ | ✅ | ✅ | ❌ | ❌ |
| **PEBR** | ✅ | ✅ | ✅ | ✅ | ✅ |

<div class="mt-4 text-sm opacity-75">
Tracing GC is the other baseline: neither fast nor compact, and it needs a managed, type-safe runtime. HP pays a fence per dereference; EBR stalls on a non-cooperative thread; Snowflake depends on .NET's GC and restricts pointer use.
</div>

<!--
Snowflake is marked as only partially robust because its ejection algorithm uses locks.
The paper's main claim is the bottom row: all five properties together.
-->

---

# Hazard pointers (HP)

<div class="grid grid-cols-2 gap-8 mt-2">
<div>

**API**

- `protect(l)` — publish `l` in a hazard list
- `unprotect(l)` — release it
- `retire(l)` — defer reclamation
- `collect()` — free retired, unprotected blocks

</div>
<div>

**Why it works**

- `protect` publishes the pointer.
- `retire` happens only after unlinking.
- `collect` scans all hazard lists.

Either the protection is visible to `collect`, or the block is already unlinked and validation fails.

</div>
</div>

<div class="mt-5 p-4 rounded border border-red-300/50 bg-red-50/60 text-sm">
<b>But:</b> a read-after-write (RAW) synchronizing fence is needed for every protection → <b>slow</b>. A single protected pointer is also insufficient for Harris/HHS list traversals → <b>not widely applicable</b>.
</div>

<!--
The safety argument is a case split: P1 before C2, or C1 before P2.
That split is why the fence is needed for every protect/dereference pair.
-->

---

# Epoch-based reclamation (EBR)

<div class="grid grid-cols-2 gap-8 mt-2">
<div>

**API**

- `set_active()` / `set_quiescent()`
- `retire(l)`
- `collect()`

**Epoch consensus**

- Each active thread pins a local epoch.
- `G(e)` happens before `B(e)`.
- `E(e)` happens before `G(e + 2)`.
- Reclaim blocks retired at `e - 3` or earlier.

</div>
<div class="text-xs font-mono leading-8">

<div class="p-3 rounded border border-primary/20 bg-primary/5">
<div><span class="inline-block w-8 opacity-60">G:</span> G(0) ─▶ G(1) ─▶ G(2) ─▶ G(3) ─▶ ...</div>
<div><span class="inline-block w-8 opacity-60">T1:</span> B(0) ─▶ R(b) ─▶ E(0)</div>
<div><span class="inline-block w-8 opacity-60">T2:</span> &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; B(1) ─▶ D(b) ─▶ E(1) ─▶ B(3)</div>
</div>

<div class="mt-3 text-xs font-sans opacity-70">
<code>R(b)</code>: retire b &nbsp;·&nbsp; <code>D(b)</code>: dereference b &nbsp;·&nbsp; <code>B/E</code>: begin/end active state
</div>

</div>
</div>

<div class="mt-4 text-sm">
<b>Fast:</b> one fence per active state, not per dereference. &nbsp; <b>Not robust:</b> a thread that never leaves its active state blocks epoch advancement.
</div>

<!--
The timeline shows why b cannot be reclaimed while a thread might still dereference it.
The weakness is the stalled active state: the global epoch cannot advance past it.
-->

---

# Snowflake: the closest prior hybrid

<div class="grid grid-cols-2 gap-6 mt-2">
<div>

**The good idea**

- Run like EBR on the fast path.
- **Eject** non-cooperative threads.
- Protect their local pointers HP-style.
- No per-block metadata.

</div>
<div>

**Why it is not enough**

- Coupled to .NET Core's GC.
- **Unique owner** condition → no pointer aliasing.
- No pointer tagging or integer casting.
- Local pointers must stay on the owner's stack.
- Ejection uses locks + page faults → not strictly robust or self-contained.

</div>
</div>

<div class="mt-6 p-4 rounded border border-primary/20 bg-primary/5 text-sm">
PEBR keeps the hybrid design but removes the host-runtime assumptions.
</div>

<!--
Snowflake is the direct inspiration for PEBR.
The contribution is not the idea of a hybrid, but making the hybrid self-contained and widely applicable.
-->

---

# PEBR = pointer- + epoch-based reclamation

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">
<div class="p-5 rounded border border-primary/20 bg-primary/5">
<div class="text-lg font-bold text-primary">EBR fast path</div>
Epoch consensus amortizes synchronization across many operations.
</div>
<div class="p-5 rounded border border-primary/20 bg-primary/5">
<div class="text-lg font-bold text-primary">HP-style protection</div>
Shields publish local pointers; Bloom filters summarize them.
</div>
<div class="p-5 rounded border border-primary/20 bg-primary/5">
<div class="text-lg font-bold text-primary">Nonblocking ejection</div>
One status word and CAS eject stalled threads without locks.
</div>
</div>

<div class="mt-10 text-center">
<div class="text-2xl font-bold text-primary">Fast like EBR + robust like HP</div>
<div class="opacity-70">and no per-block metadata</div>
</div>

<!--
This is the whole design in one slide.
The rest of the talk fills in the API, the correctness requirements, and the algorithm.
-->

---

# PEBR API

<div class="grid grid-cols-2 gap-8 mt-2">
<div>

**Low-level**

| Function | Purpose |
| --- | --- |
| `set_active()` | enter an active state |
| `set_quiescent()` | leave it voluntarily |
| `protect(l)` | publish a local pointer |
| `unprotect(l)` | release it |
| `retire(l)` | defer reclamation |
| `collect()` | reclaim safe blocks |

</div>
<div>

**High-level (Rust)**

| Type | Role |
| --- | --- |
| `Guard` | RAII active state |
| `Shared<'g, T>` | pointer valid for `'g` |
| `Shield<T>` | RAII protected-pointer slot |

`retire(ptr, &g)` and `collect(&g)` require a live `Guard`.

</div>
</div>

<div class="mt-4 text-sm opacity-75">
<code>set_quiescent()</code> is PEBR's addition: threads can voluntarily opt out, keeping active states short. Protection slots form a linked list of arrays, so the number can grow dynamically.
</div>

<!--
set_quiescent is important for performance: it lets a thread stop hindering epoch advancement even when it is not stalled.
The dynamic slot list is needed for data structures such as Bonsai.
-->

---

# Requirements 3.1 & 3.2: local pointers

<div class="grid grid-cols-2 gap-5 mt-3 text-sm">
<div class="p-5 rounded border border-primary/20 bg-primary/5">
<div class="text-base font-bold text-primary">Req. 3.1 — protection</div>
If a thread creates <code>l</code> by reading shared memory, then:
<ol class="mt-2">
<li>only that thread may later call <code>protect(l)</code>;</li>
<li><code>set_active()</code> is not called in between.</li>
</ol>
</div>
<div class="p-5 rounded border border-primary/20 bg-primary/5">
<div class="text-base font-bold text-primary">Req. 3.2 — dereference</div>
A thread may dereference <code>l</code> only if:
<ul class="mt-2">
<li><code>protect(l)</code> was called earlier and returned <code>true</code>;</li>
<li><code>unprotect(l)</code> has not been called since.</li>
</ul>
</div>
</div>

<div class="mt-5 text-sm">
<b>In plain English:</b> create and protect a pointer in the same active state; dereference it only while it is protected.
</div>

<div class="mt-4 text-sm opacity-75">
Unlike Snowflake, PEBR still allows pointer aliasing, tagging, integer casts, heap-stored local pointers, and sharing pointers across threads.
</div>

<!--
These are the requirements on users of the low-level API.
The high-level Rust API will enforce both of them statically.
-->

---

# Requirement 3.3: retirement

A block `b` may be retired only if:

<div class="grid grid-cols-2 gap-5 mt-3 text-sm">
<div class="p-4 rounded border border-primary/20 bg-primary/5">
<b>(a) Retire once</b><br>
<code>b</code> is retired at most once.
</div>
<div class="p-4 rounded border border-primary/20 bg-primary/5">
<b>(b) Unlink first</b><br>
<code>b</code> is unlinked from shared memory before retirement.
</div>
</div>

For every write `w` that writes a pointer to `b` into location `l` (where `blk(l)` is the block containing `l`):

1. `w` happens-before `R(b)`.
2. If `w` is visible to `R(b)`, then `R(blk(l))` happens-before `R(b)`.

<div class="mt-4 p-4 rounded bg-primary/5 border border-primary/20 text-sm">
<b>Intuition:</b> never publish a pointer to a retired block. If another block still points to it, that block must be retired first, so the whole reachable chain is unlinked together.
</div>

<!--
This is the precise definition of unlinking that HP and EBR also rely on.
Requirement 3.3 alone is not enough for Harris's list, which motivates 3.4.
-->

---

# Requirement 3.4: the Harris's list trap

<div class="grid grid-cols-2 gap-8 mt-2">
<div>

**The counterexample**

```mermaid {scale: 0.75}
flowchart LR
  H[head] --> F[first]
  F --> S[second]
  S --> T[more]
```

Thread A removes **two consecutive** logically deleted nodes with one CAS and retires both.

Thread B protects `first`, then reads `first->next` → `second`.

`second` is retired and unprotected → it may be freed → **use-after-free**.

</div>
<div>

**Req. 3.4**

If `b` is retired and protected before an active state `a`, and `a` dereferences `b` to create a new local pointer `l`, then `l` must not be protected afterwards.

**In plain English:** do not traverse a retired block to create and protect a new pointer in a later active state.

</div>
</div>

<div class="mt-4 text-sm opacity-75">
Harris's list satisfies this because deleted nodes are marked and never traversed. This is exactly why HP is "inherently incompatible" with Harris/HHS lists.
</div>

<!--
This is the most subtle requirement and a key contribution of the paper.
It captures the traversal-from-a-retired-node problem that a simple "unlink before retire" rule misses.
-->

---

# A high-level API that enforces 3.1 and 3.2

```rust
class Guard { ... }              // active state
class Shared<'g, T> { ... }      // pointer valid for 'g

class Atomic<T> {
  Shared<'g, T> load(Guard &'g g);
  bool cas(Shared<'g, T> cur, Shared<'g, T> next);
}

class Shield<T> {                // protected-pointer slot
  bool protect(Shared<'g, T> ptr, Guard &'g g);
  void unprotect();
  T& deref();
}
```

<div class="mt-3 text-sm">

- `Shared<'g,T>` cannot outlive its `Guard` → **Req. 3.1**
- `Shield` is the only way to dereference → **Req. 3.2**
- `retire(ptr, &g)` and `collect(&g)` also require a `Guard`

</div>

<!--
The API follows Crossbeam's Guard and Snowflake's Shield.
The lifetime parameter 'g is the static glue between a Guard and every pointer created inside it.
-->

---

# Treiber's stack with PEBR

<div class="grid grid-cols-2 gap-6 mt-2">
<div>

```cpp {*|4|7|8|10|*}
optional<T> pop() {
  Shield shield;
  loop {
    Guard g;
    cur = head.load(&g);
    if (!cur) return {};
    if (!shield.protect(cur, &g)) continue;
    auto next = shield.deref().next;
    if (head.cas(cur, next, &g)) {
      retire(cur, &g);
      break;
    }
  }
  return std::move(shield.deref().data);
}
```

</div>
<div class="text-sm">

**What is happening**

- `Guard g` opens an active state.
- `shield.protect(cur, &g)` publishes `cur`; it may fail if the thread was ejected.
- `shield.deref().next` is the only dereference — and it is protected.
- `retire(cur, &g)` runs only after the CAS detaches `cur`.
- The `Shield` outlives the `Guard`, so `shield.deref()` is still safe after the active state ends.

</div>
</div>

<!--
This is the complete code from Figure 5 of the paper, with push omitted.
The important detail is that protection happens inside an active state, but dereference may happen outside it while the shield is alive.
-->

---

# Hazard-epoch consensus

<div class="grid grid-cols-2 gap-6 mt-1 text-sm">
<div>

Generalizes EBR's epoch consensus with HP-style protection.

**Invariants:** `G(e)` before `B(e)`; `E(e)` before `G(e + 2)`.

</div>
<div>

**Reclaim `b` in an active state pinned at `e` if:**

- `b` was retired at `e - 3` or earlier, **and**
- `b` is not published as protected by any thread.

</div>
</div>

<img src="./images/hazard-epoch.png" alt="Hazard-epoch consensus event graph" class="w-full mt-2 rounded shadow" />

<div class="text-xs opacity-60 mt-1">
Figure 4: b is protected in A(1), the protection blocks reclamation at G(3), and reclamation can happen after the protection is released at E(8).
</div>

<!--
The figure shows the two conditions together: an old enough epoch and no live protection.
Notice that P(b) happens outside an active state; its effect is only published at E(8).
-->

---

# Publishing protections cheaply

<div class="grid grid-cols-2 gap-8 mt-2">
<div>

**When?**

- Publish the protected-pointer list at the **end** of an active state.
- If a protection is created and released inside one active state, it never needs to be published.
- `unprotect` may take effect only at the end of a later active state.

</div>
<div>

**How compactly?**

- Approximate the list with a **Bloom filter**.
- 128 bytes, 8 hashes, ~2.55% false positives.
- False positives only delay reclamation.
- One **status word** holds: filter pointer + epoch + pin bit + eject bit.
- A single CAS publishes the epoch and filter atomically.

</div>
</div>

```text
status = [ pointer to Bloom filter | epoch | pin | eject ]
```

<div class="mt-3 text-sm opacity-75">
The status word is also the synchronization point for ejection.
</div>

<!--
Bloom filters make publication compact and cheap.
The false-positive rate is a deliberate trade-off: over-approximation is safe because it only delays reclamation.
-->

---

# Nonblocking ejection

<div class="grid grid-cols-2 gap-8 mt-2">
<div>

**Ejecting thread A**

1. CAS B's status to set `Eject`.
2. Read B's protected list; build a Bloom filter.
3. CAS B's status to publish the filter, clear `Pin`, keep `Eject`.

If another thread races, it **helps** — the protocol is lock-free.

</div>
<div>

**Ejected thread B (in `protect`)**

1. Write the local pointer to its list.
2. Read its status word.
3. If `Eject` is set, fail.

Two cases:

- A's CAS before B's read → B sees `Eject`, fails.
- B's write before A's scan → A sees the pointer and publishes it.

</div>
</div>

<div class="mt-4 p-4 rounded bg-primary/5 border border-primary/20 text-sm">
<b>Result:</b> every successfully protected pointer is published, even if the protecting thread is ejected.<br>
<b>Cost:</b> compiler fence on the hot path (<code>protect</code>), process-wide fence only on the cold path (<code>eject</code>).<br>
<b>Fallback:</b> <code>retire</code> and <code>collect</code> read the status word and use the global epoch if the thread is ejected.
</div>

<!--
This is PEBR's main algorithmic contribution over Snowflake.
Snowflake's ejection uses locks and page faults; PEBR's uses CAS on a single status word.
-->

---

# Why PEBR is safe

**Theorem 6.1.** If Reqs. 3.1–3.4 hold, PEBR has no use-after-free.

<div class="mt-4 text-sm">

**Proof sketch.** Let `b` be retired at epoch `e` and reclaimed at `f`.

1. `b`'s protection is no longer published at `G(f)`.
2. Any dereference `D(b)` is protected in an active state pinned at `e + 1` or earlier.
   - Otherwise Req. 3.3(ii) and Req. 3.4 force an infinite chain `b', b'', ...` of protected pointers — impossible.
3. The protection of `b` is released before the end of an active state pinned at `f - 2` or earlier.
4. Therefore `D(b)` happens-before the unprotect, `G(f)`, and `F(b)` — no use-after-free.

</div>

<div class="mt-6 text-sm opacity-75">
Tested with LLVM AddressSanitizer and harsh ejection (every 8 active states).
</div>

<!--
The infinite-chain argument is the key step: each pointer to b must itself point from a block that was retired earlier, and so on.
Finiteness of execution rules that out, so every dereference must be in an early enough epoch.
-->

---

# PEBR's properties

<div class="grid grid-cols-2 gap-4 mt-3 text-sm">
<div class="p-4 rounded border border-primary/20 bg-primary/5">
<b>Fast</b><br>
No RAW fence per dereference; 85–90% of EBR throughput.
</div>
<div class="p-4 rounded border border-primary/20 bg-primary/5">
<b>Robust</b><br>
Nonblocking ejection keeps memory bounded with stalled threads.
</div>
<div class="p-4 rounded border border-primary/20 bg-primary/5">
<b>Compact</b><br>
Only global and per-thread metadata; no per-block metadata.
</div>
<div class="p-4 rounded border border-primary/20 bg-primary/5">
<b>Self-contained</b><br>
Standard C/C++ atomics + process-wide memory fence; Linux and Windows.
</div>
<div class="p-4 rounded border border-primary/20 bg-primary/5 col-span-2">
<b>Widely applicable</b><br>
Aliasing, pointer tagging, integer casts, RMW, heap-stored local pointers; Harris and HHS lists.
</div>
</div>

<!--
This slide maps back to the five properties from the beginning.
The paper argues that PEBR is the first scheme to satisfy all five.
-->

---

# Experimental setup

| | |
| --- | --- |
| **Machines** | 24T Ryzen, 56T Xeon, 96T AWS c5.metal, 128T EPYC; results shown for 96T |
| **Implementation** | Rust on Crossbeam; jemalloc; Rust 1.40 nightly |
| **Threads** | 1, 8, 16, ..., 120 |
| **Workloads** | write, read-write, read-most; 3 seconds |
| **Data structures** | HList, HMList, HHSList, HashMap, NMTree, Bonsai |
| **Baselines** | NR (no reclamation), EBR |

<div class="mt-4 text-sm opacity-75">
Microbenchmarks isolate the overhead of safe memory reclamation.
</div>

<!--
The 96T machine is the main configuration discussed in the paper.
The full version has results for all four machines.
-->

---

# Throughput: close to EBR

<div class="text-sm mb-2">
PEBR stays around <b>85–90%</b> of EBR's throughput; the gap comes mainly from shield protection. NR is the no-reclamation upper bound.
</div>

<img src="./images/throughput.png" alt="Throughput of PEBR, EBR, and NR across six data structures" class="w-[92%] mx-auto rounded shadow" />

<div class="text-xs opacity-60 mt-1 text-center">
Figure 6 from the paper: read-write workloads, 96T machine. Future work: batch protection with drop-the-anchor / POIBR ideas.
</div>

<!--
The six panels are HList, HMList, HHSList, HashMap, NMTree, and Bonsai.
The point is not that PEBR is faster than EBR, but that robustness costs only about 10-15% throughput.
-->

---

# Peak memory: robust under interference

<div class="text-sm mb-2">
Compare <b>no interference</b>, <b>10 ms critical sections</b>, and a <b>stalled thread</b>.
</div>

<img src="./images/memory.png" alt="Peak memory usage of PEBR and EBR under interference" class="w-[92%] mx-auto rounded shadow" />

<div class="text-xs opacity-60 mt-1 text-center">
Figure 7 from the paper. EBR's memory grows with stalls and fails to reclaim with a stalled thread; PEBR stays bounded.
</div>

<!--
This is the payoff of nonblocking ejection.
EBR's memory can grow without bound when a thread stalls inside a critical region; PEBR ejects the thread and keeps reclaiming.
For lists, both are similar because throughput and memory use are low. Bonsai is the case where EBR is noticeably unstable.
-->

---

# Related work

| Scheme family | Gap |
| --- | --- |
| Hazard Eras, IBR, Hyaline | Hybrid HP/EBR, but per-block metadata or limited applicability; no Harris lists |
| DEBRA+, ThreadScan | Use signals → not self-contained |
| Hardware TM, QSense | Special hardware / OS scheduling control |
| Drop-the-anchor | Lists only |
| **PEBR** | Satisfies all five properties; lock-free ejection |

<div class="mt-4 text-sm opacity-75">
PEBR also gives the first requirement characterization (Reqs. 3.1–3.4) validated for Harris's and Harris-Herlihy-Shavit's lists.
</div>

<!--
The paper's related work section is a useful map of the SMR design space.
PEBR is not just a new implementation; it also makes the correctness conditions precise enough to cover Harris lists.
-->

---

# Takeaways

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

**The design**

- EBR fast path + HP-style protection
- Hazard-epoch consensus
- Nonblocking ejection via one status word
- Bloom-filter publication

</div>
<div>

**The result**

- Fast: 85–90% of EBR
- Robust: bounded memory under interference
- Compact: no per-block metadata
- Self-contained and widely applicable

</div>
</div>

<div class="mt-8 p-4 rounded border border-primary/20 bg-primary/5 text-center">
PEBR shows that pointer- and epoch-based reclamation can be married without inheriting Snowflake's runtime assumptions.
</div>

<!--
If the audience remembers one thing: PEBR makes the Snowflake-style hybrid portable and broadly applicable.
-->

---
layout: center
class: text-center
---

# Questions?

**PEBR: A Marriage of Pointer- and Epoch-Based Reclamation**  
Jeehoon Kang and Jaehwang Jung, PLDI 2020

<div class="mt-8 text-sm opacity-70">
Paper: https://doi.org/10.1145/3385412.3385978  
Implementation: https://github.com/kaist-cp/pebr-benchmark
</div>

<!--
Thanks for listening.
-->
