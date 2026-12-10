## Hazard Pointer scheme
### API rules

<v-clicks depth="2">

* `protect(l)`: protects local pointer `l` to the shared memory.
Only protected local pointer should be dereferenced.
It adds `l` to the calling thread’s *hazard pointer* list. After protection, the
user is required to validate that the shared location from which the user reads `l`, still contains `l`.
* `unprotect(l)`: releases the protection of `l` by removing `l` from the HP list.
* `retire(l)`: requests the reclamation of the referent of `l`.
The user is required to make sure a pointer is unlinked (no longer present in shared memory before retiring it).
It adds `l` to the calling thread’s thread-local reclamation list.
* `collect()`: reclaiming the retired blocks that are no longer protected by any threads, i.e., those pointers in the reclamation list but not in any thread’s protected pointer lists.
It may be called by the user or by the runtime itself to guarantee robustness.

</v-clicks>


<!-- No longer present in shared memory for treiber's stack means that cas has been performed and the node is not reachable-->

---
hideInToc: true
---

## Hazard Pointer scheme

````md magic-move
```rust {*} {lines:true}
    pub fn pop(&self) -> Option<T> {
        loop {
            let cur = self.head.load();
            if cur.is_null() { return None; }

            let next = (*cur).next;
            if self.head.cas(cur, next)
            {
                drop(cur); // unsafe reclamation
                return Some((*cur).data);
            }
        }
    }
```
```rust {*} {lines:true}
    pub fn pop(&self) -> Option<T> {
        loop {
            let cur = self.head.load();
            if cur.is_null() { return None; }

            protect(cur);
            if self.head.load() != cur {continue};

            let next = (*cur).next;
            let data = (*cur).data;
            unprotect(cur);

            if self.head.cas(cur, next)
            {
                // drop(cur); 
                retire(cur);
                return Some(data);
            }
        }
    }
```
````
---
hideInToc: true
---

## Hazard Pointer scheme
### Safety
<v-clicks>

Is it safe?

Yes. Let's look at the use-after-free on our example.

</v-clicks>

---
hideInToc: true
---

## Hazard Pointer scheme
### Safety

Different operations happen during `protect` and `collect`:

<div class="grid grid-cols-2 gap-8 mt-4">
  <div>

  - P1. `cur` is added to the thread’s HP list.
  - P2. It is checked whether `head` still contains `cur`, as required by the API.

  </div>
  <div>

  - C1. Assume `cur` is no longer present in shared memory, as required by `retire(cur)`.
  - C2. Read the protected pointer lists of all the threads.
  - C3. Reclaim `cur` if it is not protected by any threads.

  </div>
</div>

<div class="text-center mt-8">

P1 **happens before** C2

C1 **happens before** P2

</div>

<!--
1. cur is published as protected and thus not reclaimed

2. cur is no longer present in shared memory and thus P2 validation fails
-->

---
hideInToc: true
---

## Hazard Pointer scheme
### Drawbacks

It is not **fast**. 

For the previous case to be sound we have to issue RAW-synchronizing fences between P1 (or C1)'s write and P2 (or C2)'s read.

A fence should be issued for each pointer protection and thus for each **pointer dereference**.

It's also not widely applicable but 

# review this

<!-- We need the cpus to flush their store buffers to ensure the correct ordering of these operations-->
